

## std::mutex
It has lock() and unlock()

## `std::lock_guard`
只能操作一个mutex, 没有提供lock(), unlock()操作，因此不能配合condition_variable使用（cv.wait()内部需要调用lock()/unlock())。只能以RAII方式使用。


## `std::unique_lock`
只能操作一个mutex，提供了lock(), unlock()操作。第二个参数可以使用
std::adopt_lock: 当前mutex已上锁，获得所有权
std::defer_lock: 当前mutex未上锁，也暂时不上锁

unique_lock is movable，因此可以做函数参数或者返回值

e.g.
std::unique_lock<std::mutex> lock_a(m1, std::defer_lock);
std::unique_lock<std::mutex> lock_b(m2,std::defer_lock);
std::lock(lock_a,lock_b); // unique_lock跟mutex一样，也提供lock()/unlock()


## std::lock()
可以同时对多个mutex加锁。可以使用lock_guard with adopt_lock通过RAII方式解锁

std::mutex m1, m2;
std::lock(m1, m2);
std::lock_guard<std::mutex> lock_a(m1, std::adopt_lock);
std::lock_guard<std::mutex> lock_b(m2, std::adopt_lock);

## `std::scoped_lock`
It's a more convenient way to lock mutiple metuexes at once, introduced in C++17. Can replace std::lock.

std::scoped_lock<std::mutex, std::mutex>(m1, m2);

## std::shared_mutex std::shared_lock
读锁
std::shared_mutex m;
std::shared_lock(m);

写锁
std::lock_guard(m); // or std::unique_lock(m);

## std::condition_variable