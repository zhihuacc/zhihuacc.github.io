---
title:       "Notes on Brpc - Bthread Context Switching"
subtitle:    ""
description: ""
date:        2026-07-26
author:      ""
image:       ""
tags:        ["c++", "brpc", "coroutines"]
categories:  ["Tech" ]
---


# Background
As introduced in previous articles, bthreads in Brpc are essentially user-space threads and are scheduled cooperatively among themselves. Recall some core terms here that `TaskGroup` is basically a system `pthread` and `TaskMeta` represents a user-space bthread with its own stack `meta->stack`. In Brpc, the bthreads' context switching is acheived by the core function `TaskGroup::sched_to`, in which `cur_meta` is the current bthread that will be suspended and `next_meta` is the next bthread that will be resumed.

```cpp
void TaskGroup::sched_to(TaskGroup** pg, TaskMeta* next_meta) {
    ...
    jump_stack(cur_meta->stack, next_meta->stack);
    ...
}
inline void jump_stack(ContextualStack* from, ContextualStack* to) {
    // meta->stack->context keeps the addr of the stack top
    bthread_jump_fcontext(&from->context, to->context, 0/*not skip remained*/);
}

intptr_t bthread_jump_fcontext(bthread_fcontext_t * ofc, bthread_fcontext_t nfc,
                      intptr_t vp, bool preserve_fpu = false);
```

# Context Switch
## Prerequisites
Some prerequisites about `System V AMD64 ABI` are required to understand the core assembly code of context switching. This ABI is the standard calling convention used by Linux, macOS, and BSD operating systems on 64-bit Intel and AMD processors:

* Caller-saved and callee-saved registers
    - Caller-saved: RAX, RCX, RDX, RSI, RDI, R8–R11
    - Callee-saved: RBX, RBP, R12–R15
* Argument Passing: 
    - RDI: 1st argument,
    - RSI: 2nd argument,
    - RDX: 3rd argument, 
    - RCX: 4th argument, 
    - R8: 5th argument, 
    - R9: 6th argument.
    - More arguments are placed in stack in reverse order.
* Return value:
    - 64bit integer or pointer is returned via RAX. If 128bit, RDX holds the upper 64bit.
    - Floating point is returned via XMM0
* Instruction `call` and `ret`
    - `call fn`: push current RIP in stack top and jump to fn.
    - `ret`: pop the stack top to RIP and jump to RIP.
* Others
    - RSP: stack top pointer
    - RBP: stack base pointer or general purpose
    - RIP: instruction pointer
    - leaq i(%r), %r: Load effective address, equvialent to %r = %r+i;


## Comments on `bthread_jump_fcontext`
```cpp
// rdi: 1st arg. Here is 1st arg &from->context, which is the address where the current coroutine's stack top (esp) will be saved.
// rsi: 2nd arg. Here is 2nd arg to->context, which is the next coroutine stack top.
// rdx: 3rd arg. NOTE: what's this ?
// rcx: 4th arg. Here is 4th arg `preserve_fpu` and 0 by default.
// rax: the return value.
// rsp: stack top pointer
// rbp: stack base pointer
// rip: instruction pointer

#if defined(BTHREAD_CONTEXT_PLATFORM_linux_x86_64) && defined(BTHREAD_CONTEXT_COMPILER_gcc)
__asm (
".text\n"
".globl bthread_jump_fcontext\n"
".type bthread_jump_fcontext,@function\n"
".align 16\n"
"bthread_jump_fcontext:\n"
"    pushq  %rbp  \n"             // The 6 pushq is to preserve callee-saved registers
"    pushq  %rbx  \n"
"    pushq  %r15  \n"
"    pushq  %r14  \n"
"    pushq  %r13  \n"
"    pushq  %r12  \n"
"    leaq  -0x8(%rsp), %rsp\n"    // rsp = rsp-8. Allocate 8-byte stack space for 'stmxcsr' and 'fnstcw'
"    cmp  $0, %rcx\n"             // check the 'preserve_fpu' flag
"    je  1f\n"
"    stmxcsr  (%rsp)\n"
"    fnstcw   0x4(%rsp)\n"
"1:\n"                            // if 'preserve_fpu' == 0
"    movq  %rsp, (%rdi)\n"        // Save cur coroutine's stack top to &from->context
"    movq  %rsi, %rsp\n"          // Load next coroutine's stack top to rsp, i.e., switch to new coroutine's stack here.
"    cmp  $0, %rcx\n"
"    je  2f\n"
"    ldmxcsr  (%rsp)\n"
"    fldcw  0x4(%rsp)\n"
"2:\n"
"    leaq  0x8(%rsp), %rsp\n"     // Deallocate the b-byte stack space
"    popq  %r12  \n"              // Now it's in new resumed coroutine's stack, and the 6 popq are restoring context of the resumed coroutine.
"    popq  %r13  \n"
"    popq  %r14  \n"
"    popq  %r15  \n"
"    popq  %rbx  \n"
"    popq  %rbp  \n"
"    popq  %r8\n"                 // Load the addr of continuation inst the resumed coroutine will execute. For a newly added coroutine, it's the begining of entry function task_runner().
"    movq  %rdx, %rax\n"
"    movq  %rdx, %rdi\n"          //
"    jmp  *%r8\n"                 // Jump to and execute the next instruction.
".size bthread_jump_fcontext,.-bthread_jump_fcontext\n"
".section .note.GNU-stack,\"\",%progbits\n"
".previous\n"
);
```

## Remarks

* Basically, `popq  %r8` combinded with `jmp  *%r8` eaquals to a `ret`.
* What do the last `movq  %rdx, %rax` and `movq  %rdx, %rdi` do ?