There is the confusion of whether Golang passes by value or reference. Reality is, there is no such thing as "pass by reference" since Go has no **reference variables**. Everything in Golang is a value. This can be seen clearly with a small example:

[run in the go playground](https://play.golang.org/p/D1kfTfmRi_k)
```golang
package main

func main() {
  a := 42
  b := &a
  fmt.Printf("%v\n", &a) // 0xc00002c008
  fmt.Printf("%v\n", &b) // 0xc00000e028
}
```

The root of the confusion comes from C++:

reference type: a variable contains a reference to another value.
In contrasts, in c++ a reference is: "A reference is a type of C++ variable that acts as an alias to another object or value."

#include <stdio.h>

int main() {
        int a = 10;
        int &b = a;
        int &c = b;

        printf("%p %p %p\n", &a, &b, &c); // 0x7ffe114f0b14 0x7ffe114f0b14 0x7ffe114f0b14
        return 0;
}

It is not possible to create a Go program where two variables share the same storage location in memory.
It is possible to create two variables whose contents point to the same storage location,
but that is not the same thing as two variables who share the same storage location.