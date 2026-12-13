# W02 — Streams and constructors

**Blanks 1–9** 
1.ostream 
2.first 
3.non-member 
4.friend 
5.default 
6.overloading 
7.member initializer list 
8.declared 
9.member initializer list.

### Find the error

- **A.** A Fraction member would put the fraction on the left. Define a free stream operator so the stream goes first.
- **B.** Give that function friendship or use public getters.
- **C.** Initialize the constant before the body with Circle(double radius) : PI(3.14159), r(radius) {}
- **D.** Two overloads accept one integer. Remove the redundant one-argument overload.
- **E.** The parameters hide the fields. Self-assignment leaves the fields uninitialized. Use Point(int x, int y) : x(x), y(y) {}

### Short answers

1. The left operand belongs to the standard library. Use a free function taking a stream reference and a const object reference.
2. Return the same stream by reference so the next insertion has a stream to use. A friend can read private fields directly. The const parameter protects the printed object.
3. Declare the size before the pointer. Members initialize in declaration order even when the constructor lists them differently.
4. Direct initialization avoids creating a value and replacing it. It also supports references, constants and base classes that require arguments.
