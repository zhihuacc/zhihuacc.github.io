

# T&&

template <typename T>
void func1(T&& t);

int i;
func1(i); // T will be deduced to a lvalue reference. This is a c++ standard exception. Then reference collapsing will happen, i.e., T&& is deduced to int& &&, then collapses to int&

template <typename T>
void func2(T i); // T will be deduced to int.

