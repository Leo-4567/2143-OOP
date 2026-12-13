# W04 — Constructor traces

| Question | Answer |
|---|---|
| 1 | Same name as the class, no return type, initializes an object. |
| 2 | Unknown, 100 |
| 3 | Weapon() : name("Fists"), damage(1) {} |
| 4 | a → default, Unknown, 100. b → one argument, Kevin, 100. c → two arguments, Terry, 9000. |
| 5 | Duplicate signature. Changing a parameter’s name leaves its type unchanged. |
| 6 | Both contain Mario and 95. They have separate identities. |
| 7 | b and c use the copy constructor. d uses the default. e uses the string overload. |
| 8 | Shared raw storage allows unexpected edits, dangling pointers and double deletion. |
| 9 | Weapon(string n, int d) : name(n), damage(d) {} |
| 12 | The constant must be initialized before the body. Use Course() : number(2143), name("OOP") {}. |

**Robot trace** — a → Unknown / 100, b → R2D2 / 100, c → Johnny 5 / 75, d → a copy of c.
