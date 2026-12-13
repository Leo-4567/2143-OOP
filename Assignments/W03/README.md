# W03 — Operators and copies

**Blanks 1–8** 
1.  *this
2.  const
3.  *this
4.  one / two
5.  encapsulation
6.  copy constructor
7.  integers
8.  Fraction&.

### Find the error

| Case | Diagnosis and fix |
|---|---|
| A | A free addition function needs getters or friendship to read private fields. |
| B | Add a trailing const to the member addition operator. |
| C | Compare cross-products. For 1/2 and 2/4, both products equal 4. Use a wide enough integer type. |
| D | A member on Fraction handles a fraction on the left. A free overload allows implicit conversions on either side. |
| E | Copying an owning pointer aliases the array. Give each object its own storage or use a vector. |

### Short answers

1. A const reference can call a const-qualified addition method.
2. Fraction controls its own member operators. Stream insertion needs a free overload because the stream is on the left.
3. A shallow copy leaves both buffers pointing to one allocation. Freeing it once invalidates the other pointer. Deleting it again is undefined behavior.
4. Copying two integers already gives independent fractions. A raw resource owner usually needs a destructor, copy constructor and copy assignment operator together.
