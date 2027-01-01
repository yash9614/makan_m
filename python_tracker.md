# Python Basics Tracker

A beginner tracker for **Python fundamentals**, built from Striver's takeUforward basics (the "Beginner Problems" part of the A2Z DSA sheet), HackerRank's Python track, and simple Easy problems from LeetCode and NeetCode. It starts from input/output and builds up through conditionals, loops, patterns, basic maths, strings, lists, tuples, dictionaries, sets, functions, recursion and frequency counting. It ends with a short set of **easy, simple** array and string problems. DSA problems that need real algorithmic logic (Medium or Hard problems, dynamic programming, graphs, trees, backtracking, sliding window, and two-pointer problems beyond the trivial) are left out.

**How to use:** go through the stages in order, starting at Stage 1. Open each problem from its link and solve it in Python. When it's solved, tick its box by changing `- [ ]` to `- [x]`. Each line shows the source (and the LeetCode number where there is one), the linked title, the level, the topic, and the Python concept it practises. On takeUforward you can pick Python in the editor. On NeetCode problems, the NeetCode page is linked next to the LeetCode page. After finishing a stage, try its **Concept check** questions: they test whether you understand the stage's ideas, and each answer is hidden under *Answer*.

## Progress summary

| Stage | Problems | Striver | HackerRank | LeetCode | NeetCode | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1. Input, output and data types | 8 | 0 | 8 | 0 | 0 | 0 / 8 |
| 2. Conditionals and loops | 4 | 0 | 2 | 2 | 0 | 0 / 4 |
| 3. Pattern printing (Striver) | 12 | 12 | 0 | 0 | 0 | 0 / 12 |
| 4. Basic maths | 14 | 10 | 0 | 4 | 0 | 0 / 14 |
| 5. Strings | 11 | 0 | 7 | 3 | 1 | 0 / 11 |
| 6. Lists, tuples, dictionaries and sets | 14 | 0 | 12 | 2 | 0 | 0 / 14 |
| 7. Functions and recursion basics | 6 | 4 | 1 | 1 | 0 | 0 / 6 |
| 8. Basic hashing and frequency counting | 7 | 3 | 2 | 2 | 0 | 0 / 7 |
| 9. Basic arrays and lists | 11 | 8 | 0 | 3 | 0 | 0 / 11 |
| 10. Easy, simple DSA (arrays and strings) | 12 | 0 | 0 | 2 | 10 | 0 / 12 |
| **Total** | **99** | **37** | **32** | **19** | **11** | **0 / 99** |

Levels are the ones shown by each source (checked 24 Dec 2026): Easy for HackerRank, LeetCode and NeetCode, and Basic or Core as marked on the takeUforward A2Z sheet.

## Stage 1: Input, output and data types (8)

**What to learn in this stage:** Learn `print()`, `input()`, type conversion (`int()`, `float()`), variables, arithmetic, floor division and modulo, powers, and f-strings.

- [ ] **HackerRank** · [Say "Hello, World!" With Python](https://www.hackerrank.com/challenges/py-hello-world/problem) · Easy · Output · `print()`
- [ ] **HackerRank** · [Input()](https://www.hackerrank.com/challenges/input/problem) · Easy · Input and evaluation · `input()`, `eval()`
- [ ] **HackerRank** · [Print Function](https://www.hackerrank.com/challenges/python-print/problem) · Easy · Output · `print(..., end='')`, `range()`
- [ ] **HackerRank** · [Arithmetic Operators](https://www.hackerrank.com/challenges/python-arithmetic-operators/problem) · Easy · Arithmetic · `+`, `-`, `*`, reading two integers
- [ ] **HackerRank** · [Python: Division](https://www.hackerrank.com/challenges/python-division/problem) · Easy · Division · integer division `//` vs float division `/`
- [ ] **HackerRank** · [Mod Divmod](https://www.hackerrank.com/challenges/python-mod-divmod/problem) · Easy · Division and modulo · `divmod()`, `%`, tuple unpacking
- [ ] **HackerRank** · [Power - Mod Power](https://www.hackerrank.com/challenges/python-power-mod-power/problem) · Easy · Powers · `pow(a, b)` and `pow(a, b, m)`
- [ ] **HackerRank** · [Integers Come In All Sizes](https://www.hackerrank.com/challenges/python-integers-come-in-all-sizes/problem) · Easy · Data types · arbitrary-precision `int`, `**`

**Concept check** (try each one before opening the answer)

1. The user types `42`. What does `x = input()` store, and what happens if you then run `x + 1`?

   <details><summary>Answer</summary>

   `input()` always returns a `str`, so `x` is `'42'`. `x + 1` raises `TypeError: can only concatenate str (not "int") to str`. Convert first: `x = int(input())`, then `x + 1` gives `43`. Note that `'42' + '1'` does work and gives `'421'`, because `+` joins strings.

   </details>

2. What do `7 / 2`, `7 // 2` and `-7 // 2` evaluate to, and why is the last one not `-3`?

   <details><summary>Answer</summary>

   `3.5`, `3` and `-4`. `/` is true division and always gives a `float`. `//` is floor division: it rounds **down** (towards negative infinity), not towards zero. `-3.5` rounded down is `-4`.

   </details>

3. What is `-7 % 2`? What rule decides the sign of `a % b`?

   <details><summary>Answer</summary>

   `1`. In Python the result of `%` has the sign of the divisor `b`, and `a == (a // b) * b + (a % b)` always holds. So `7 % -2` is `-1`. `divmod(-7, 2)` returns `(-4, 1)`.

   </details>

4. Why can Python compute `2 ** 1000` exactly, while `0.1 + 0.2 == 0.3` is `False`?

   <details><summary>Answer</summary>

   `int` has arbitrary precision, so `2 ** 1000` is the exact 302-digit integer. `float` is binary floating point, and `0.1` and `0.2` cannot be stored exactly, so `0.1 + 0.2` is `0.30000000000000004`. Compare floats with a tolerance, for example `math.isclose(0.1 + 0.2, 0.3)`.

   </details>

5. What is the difference between `pow(a, b)` and `pow(a, b, m)`, and how does `pow(a, b)` relate to `a ** b`?

   <details><summary>Answer</summary>

   `pow(a, b)` is the same as `a ** b`. `pow(a, b, m)` computes $(a^b) \bmod m$ efficiently without building the huge intermediate number, which is what the *Power - Mod Power* problem asks for. For integers, `pow(2, 10)` is `1024` and `pow(2, 10, 1000)` is `24`.

   </details>

6. Which of these are falsy: `0`, `0.0`, `''`, `'0'`, `[]`, `[0]`, `None`?

   <details><summary>Answer</summary>

   Falsy: `0`, `0.0`, `''`, `[]` and `None`. Truthy: `'0'` (a non-empty string) and `[0]` (a non-empty list). Truthiness depends on whether the container is empty, not on what it contains.

   </details>


## Stage 2: Conditionals and loops (4)

**What to learn in this stage:** Practise `if`/`elif`/`else`, comparison and boolean operators, `for` and `while` loops, and `range()`.

- [ ] **HackerRank** · [Python If-Else](https://www.hackerrank.com/challenges/py-if-else/problem) · Easy · Conditionals · `if`/`elif`/`else`, `%`, chained comparisons
- [ ] **HackerRank** · [Loops](https://www.hackerrank.com/challenges/python-loops/problem) · Easy · Loops · `for` loop over `range()`, squares
- [ ] **LeetCode 412** · [Fizz Buzz](https://leetcode.com/problems/fizz-buzz/) · Easy · Loops with conditions · loop, `%`, `str()` conversion, building a list
- [ ] **LeetCode 2011** · [Final Value of Variable After Performing Operations](https://leetcode.com/problems/final-value-of-variable-after-performing-operations/) · Easy · Loops with conditions · loop over strings, `'+' in op`, counter

**Concept check** (try each one before opening the answer)

1. What is the difference between `=` and `==`? What happens if you write `if x = 2:`?

   <details><summary>Answer</summary>

   `=` assigns a value to a name; `==` compares two values and gives `True` or `False`. `if x = 2:` is a `SyntaxError` (`invalid syntax. Maybe you meant '==' or ':=' instead of '='?`).

   </details>

2. Which numbers does `range(1, 5)` produce? How many numbers does `range(n)` produce, and what do `range(5, 0, -1)` and `range(0)` give?

   <details><summary>Answer</summary>

   `range(1, 5)` gives `1, 2, 3, 4`: the stop value is never included. `range(n)` gives `0` to `n - 1`, which is `n` numbers. `range(5, 0, -1)` counts down `5, 4, 3, 2, 1`, and `range(0)` is empty.

   </details>

3. How does Python evaluate the chained comparison `1 < x < 5`?

   <details><summary>Answer</summary>

   As `1 < x and x < 5`, evaluating `x` only once. So for `x = 3` it is `True`. It is not the same as comparing a boolean with `5`.

   </details>

4. What do `5 and 0` and `0 or 'a'` return? Are they always `True` or `False`?

   <details><summary>Answer</summary>

   `0` and `'a'`. `and` and `or` return one of their operands, not necessarily a boolean: `and` returns the first falsy operand (or the last one), and `or` returns the first truthy operand (or the last one). In an `if` this rarely matters, but `print(5 and 0)` prints `0`, not `False`.

   </details>

5. After `for i in range(3): pass`, what is `i`? Does the loop create its own scope?

   <details><summary>Answer</summary>

   `i` is `2`. A `for` loop does not create its own scope, so the loop variable keeps its last value after the loop ends. If the iterable is empty, the variable is never assigned by the loop.

   </details>


## Stage 3: Pattern printing (Striver) (12)

**What to learn in this stage:** Use nested loops to print shapes. The outer loop controls the rows and the inner loops control spaces and symbols. Each pattern page shows the exact shape to print.

- [ ] **Striver** · [Pattern 1](https://takeuforward.org/practice/dsa/pattern-1) · Basic · Pattern printing: solid square of stars · nested loops, string repetition `'*' * n`
- [ ] **Striver** · [Pattern 2](https://takeuforward.org/practice/dsa/pattern-2) · Basic · Pattern printing: left-aligned increasing triangle of stars · nested loops, row index controls count
- [ ] **Striver** · [Pattern 3](https://takeuforward.org/practice/dsa/pattern-3) · Basic · Pattern printing: number triangle (1 / 12 / 123) · nested loops, printing numbers in a row
- [ ] **Striver** · [Pattern 4](https://takeuforward.org/practice/dsa/pattern-4) · Basic · Pattern printing: triangle of repeated row numbers (1 / 22 / 333) · nested loops, repeating the row number
- [ ] **Striver** · [Pattern 5](https://takeuforward.org/practice/dsa/pattern-5) · Basic · Pattern printing: inverted triangle of stars · nested loops, decreasing inner range
- [ ] **Striver** · [Pattern 6](https://takeuforward.org/practice/dsa/pattern-6) · Basic · Pattern printing: inverted number triangle · nested loops, decreasing inner range
- [ ] **Striver** · [Pattern 7](https://takeuforward.org/practice/dsa/pattern-7) · Basic · Pattern printing: centred pyramid of stars · nested loops, leading spaces
- [ ] **Striver** · [Pattern 8](https://takeuforward.org/practice/dsa/pattern-8) · Basic · Pattern printing: inverted centred pyramid of stars · nested loops, leading spaces
- [ ] **Striver** · [Pattern 9](https://takeuforward.org/practice/dsa/pattern-9) · Basic · Pattern printing: diamond of stars · combining a pyramid and an inverted pyramid
- [ ] **Striver** · [Pattern 10](https://takeuforward.org/practice/dsa/pattern-10) · Basic · Pattern printing: half diamond of stars · two loop phases, growing then shrinking
- [ ] **Striver** · [Pattern 11](https://takeuforward.org/practice/dsa/pattern-11) · Basic · Pattern printing: triangle of alternating 0s and 1s · nested loops, toggling a value
- [ ] **Striver** · [Pattern 12](https://takeuforward.org/practice/dsa/pattern-12) · Basic · Pattern printing: number crown (numbers, spaces, reversed numbers) · nested loops, spaces in the middle

**Concept check** (try each one before opening the answer)

1. In a pattern, what does the outer loop control, and what do the inner loops control?

   <details><summary>Answer</summary>

   The outer loop controls which row is being printed (and usually how many rows there are). The inner loops control what goes into that row: leading spaces and the symbols or numbers.

   </details>

2. What does `'*' * 4` produce, and what does `'*' * 0` produce?

   <details><summary>Answer</summary>

   `'****'` and `''` (an empty string). Multiplying a string by an integer repeats it, which lets you build a whole row without an inner loop.

   </details>

3. Why does a centred pyramid use `2 * r - 1` stars on row `r` (counting from 1)?

   <details><summary>Answer</summary>

   Because each row adds one star on each side: the rows have 1, 3, 5, ... stars. For `n = 3`, row `r` also needs `n - r` leading spaces, giving `  *`, ` ***` and `*****`.

   </details>

4. What is the difference between `print(x)` and `print(x, end='')` when printing one row of a pattern?

   <details><summary>Answer</summary>

   `print(x)` ends with a newline, so the next `print` starts a new line. `print(x, end='')` stays on the same line, which is useful when an inner loop prints a row piece by piece. Call `print()` at the end of the row to move to the next line.

   </details>

5. For an inverted triangle of `n` rows, how can the inner loop's count shrink as the row number grows?

   <details><summary>Answer</summary>

   Make the inner count depend on the row, for example `range(n - r)` or `range(n, r, -1)`. The outer loop variable is visible inside the inner loop, so the row index can decide how many symbols that row gets.

   </details>


## Stage 4: Basic maths (14)

**What to learn in this stage:** Practise extracting digits with `% 10` and `// 10`, building numbers, loops over divisors, and simple checks such as palindrome, Armstrong and prime.

- [ ] **Striver** · [Count all Digits of a Number](https://takeuforward.org/practice/dsa/count-all-digits-of-a-number) · Basic · Digits · `while` loop, `// 10`, or `len(str(n))`
- [ ] **Striver** · [Count number of odd digits in a number](https://takeuforward.org/practice/dsa/count-number-of-odd-digits-in-a-number) · Basic · Digits · digit extraction with `% 10`, odd check
- [ ] **Striver** · [Return the Largest Digit in a Number](https://takeuforward.org/practice/dsa/return-the-largest-digit-in-a-number) · Basic · Digits · digit extraction, `max()`
- [ ] **LeetCode 1281** · [Subtract the Product and Sum of Digits of an Integer](https://leetcode.com/problems/subtract-the-product-and-sum-of-digits-of-an-integer/) · Easy · Digits · digit extraction, running product and sum
- [ ] **Striver** · [Reverse a number](https://takeuforward.org/practice/dsa/reverse-a-number) · Core · Reverse number · building a number with `* 10` and `% 10`
- [ ] **LeetCode 9** · [Palindrome Number](https://leetcode.com/problems/palindrome-number/) · Easy · Palindrome number · reversing digits or comparing `str(n)` with its reverse
- [ ] **Striver** · [Check if the Number is Armstrong](https://takeuforward.org/practice/dsa/check-if-the-number-if-armstrong) · Basic · Armstrong number · digit extraction, powers, `len(str(n))`
- [ ] **LeetCode 507** · [Perfect Number](https://leetcode.com/problems/perfect-number/) · Easy · Divisors · loop over divisors, summing
- [ ] **Striver** · [Factorial of a given number](https://takeuforward.org/practice/dsa/factorial-of-a-given-number-i) · Basic · Factorial · loop or `math.factorial()`
- [ ] **Striver** · [Check for Prime Number](https://takeuforward.org/practice/dsa/check-for-prime-number) · Core · Prime numbers · loop up to the square root, `%`
- [ ] **Striver** · [Count of Prime Numbers till N](https://takeuforward.org/practice/dsa/count-of-prime-numbers-till-n) · Basic · Prime numbers · helper function, nested loops or sieve
- [ ] **Striver** · [GCD of Two Numbers](https://takeuforward.org/practice/dsa/gcd-of-two-numbers) · Core · GCD · Euclidean algorithm, or `math.gcd()`
- [ ] **Striver** · [Divisors of a Number](https://takeuforward.org/practice/dsa/divisors-of-a-number) · Core · Divisors · loop, `%`, `sorted()`
- [ ] **LeetCode 231** · [Power of Two](https://leetcode.com/problems/power-of-two/) · Easy · Powers of two · repeated division by 2, or bits with `n & (n - 1)`

**Concept check** (try each one before opening the answer)

1. For `n = 1234`, what do `n % 10` and `n // 10` give, and how do you use them to visit every digit?

   <details><summary>Answer</summary>

   `4` (the last digit) and `123` (the number without its last digit). Repeat both in a `while n > 0:` loop to visit every digit from right to left. To build a reversed number, use `rev = rev * 10 + n % 10`.

   </details>

2. What are `(-12) % 10` and `(-12) // 10`? Why does this matter when extracting digits of a negative number?

   <details><summary>Answer</summary>

   `8` and `-2`, because floor division rounds down and `%` takes the sign of the divisor. So the usual `n % 10` / `n // 10` loop does not give the decimal digits of a negative number directly. Work with `abs(n)` (and handle the sign separately) if negatives are possible.

   </details>

3. Why is it enough to test divisors up to $\sqrt{n}$ when checking whether `n` is prime?

   <details><summary>Answer</summary>

   Divisors come in pairs. If $n = a \times b$ and both $a$ and $b$ were larger than $\sqrt{n}$, their product would be larger than $n$. So every composite number has a divisor $d$ with $2 \le d \le \sqrt{n}$, and if there is none, `n` is prime (for `n > 1`).

   </details>

4. Why does `n > 0 and n & (n - 1) == 0` tell you that `n` is a power of two?

   <details><summary>Answer</summary>

   A power of two has exactly one bit set in binary: `16` is `0b10000` and `15` is `0b01111`. `n & (n - 1)` clears the lowest set bit, so it is `0` exactly when only one bit was set. The `n > 0` check matters because `0 & -1` is also `0`, but `0` is not a power of two. (`16 & 15` is `0`; `18 & 17` is `16`.)

   </details>

5. Is 1 a prime number? Why should a prime check reject numbers below 2 first?

   <details><summary>Answer</summary>

   No. A prime has exactly two distinct positive divisors, 1 and itself, and 1 has only one. 0 and negative numbers are not prime either, so handle `n < 2` before testing divisors.

   </details>


## Stage 5: Strings (11)

**What to learn in this stage:** Practise indexing, slicing, immutability, and string methods such as `split()`, `join()`, `swapcase()`, `capitalize()`, `isalpha()` and `find()`.

- [ ] **HackerRank** · [sWAP cASE](https://www.hackerrank.com/challenges/swap-case/problem) · Easy · String methods · `swapcase()`
- [ ] **HackerRank** · [String Split and Join](https://www.hackerrank.com/challenges/python-string-split-and-join/problem) · Easy · String methods · `split()`, `join()`
- [ ] **HackerRank** · [Capitalize!](https://www.hackerrank.com/challenges/capitalize/problem) · Easy · String methods · `capitalize()`, `split(' ')`
- [ ] **HackerRank** · [Mutations](https://www.hackerrank.com/challenges/python-mutations/problem) · Easy · String immutability · strings are immutable, rebuilding with slicing or converting to a list
- [ ] **HackerRank** · [String Validators](https://www.hackerrank.com/challenges/string-validators/problem) · Easy · String methods · `isalnum()`, `isalpha()`, `isdigit()`, `islower()`, `isupper()`, `any()`
- [ ] **HackerRank** · [Text Wrap](https://www.hackerrank.com/challenges/text-wrap/problem) · Easy · String slicing · slicing, `textwrap.wrap()`
- [ ] **HackerRank** · [Find a string](https://www.hackerrank.com/challenges/find-a-string/problem) · Easy · Substrings · slicing, loop over positions, counting overlaps
- [ ] **LeetCode 1108** · [Defanging an IP Address](https://leetcode.com/problems/defanging-an-ip-address/) · Easy · String methods · `replace()`
- [ ] **LeetCode 58** · [Length of Last Word](https://leetcode.com/problems/length-of-last-word/) · Easy · String methods · `split()`, `strip()`, `len()`
- [ ] **NeetCode 344** · [Reverse String](https://leetcode.com/problems/reverse-string/) ([NeetCode](https://neetcode.io/problems/reverse-string/question)) · Easy · Strings, lists · in-place swaps, or `list.reverse()`
- [ ] **LeetCode 709** · [To Lower Case](https://leetcode.com/problems/to-lower-case/) · Easy · String methods · `lower()`, strings are immutable so keep the returned string

**Concept check** (try each one before opening the answer)

1. Why does `s[0] = 'x'` fail for a string `s`, and how do you "change" a character anyway?

   <details><summary>Answer</summary>

   Strings are immutable, so the assignment raises `TypeError: 'str' object does not support item assignment`. Build a new string instead, for example `s = s[:i] + 'x' + s[i+1:]`, or convert to a list, change it, and join it back with `''.join(...)`.

   </details>

2. `s = 'abc'; t = s; s += 'd'`. What are `s` and `t` afterwards? Would the same code with lists behave differently?

   <details><summary>Answer</summary>

   `s` is `'abcd'` and `t` is still `'abc'`. Because strings are immutable, `s += 'd'` creates a new string and rebinds `s`; `t` still refers to the old one. With lists, `a += [2]` changes the list in place, so another name for the same list sees the change.

   </details>

3. For `s = 'python'`, what are `s[1:4]`, `s[::-1]` and `s[1:100]`? What about `s[len(s)]`?

   <details><summary>Answer</summary>

   `'yth'`, `'nohtyp'` and `'ython'`. The slice end is excluded, and a slice that goes past the end is silently clipped. Indexing is strict: `s[len(s)]` raises `IndexError: string index out of range`.

   </details>

4. What is the difference between `'a  b'.split()` and `'a  b'.split(' ')`?

   <details><summary>Answer</summary>

   `split()` with no argument splits on runs of whitespace and drops empty pieces: `['a', 'b']`. `split(' ')` splits on each single space, so it keeps empty strings: `['a', '', 'b']`. Likewise, `'a b '.split(' ')` gives `['a', 'b', '']`.

   </details>

5. What is the difference between `str.find()` and `str.index()` when the substring is missing? Do string methods change the string?

   <details><summary>Answer</summary>

   `find()` returns `-1`; `index()` raises `ValueError: substring not found`. String methods never change the string; they return a new one. So `s.upper()` on its own leaves `s` unchanged unless you keep the result: `s = s.upper()`.

   </details>


## Stage 6: Lists, tuples, dictionaries and sets (14)

**What to learn in this stage:** Practise creating and changing lists, list comprehensions, nested lists, tuples and `hash()`, dictionaries for lookups and averages, and set operations.

- [ ] **HackerRank** · [Lists](https://www.hackerrank.com/challenges/python-lists/problem) · Easy · Lists · `append()`, `insert()`, `remove()`, `pop()`, `sort()`, `reverse()`
- [ ] **HackerRank** · [List Comprehensions](https://www.hackerrank.com/challenges/list-comprehensions/problem) · Easy · Lists · list comprehensions with conditions, nested loops
- [ ] **HackerRank** · [Find the Runner-Up Score!](https://www.hackerrank.com/challenges/find-second-maximum-number-in-a-list/problem) · Easy · Lists · `set()`, `sorted()`, `max()`
- [ ] **HackerRank** · [Nested Lists](https://www.hackerrank.com/challenges/nested-list/problem) · Easy · Nested lists · lists of lists, sorting by a key, filtering
- [ ] **HackerRank** · [Tuples](https://www.hackerrank.com/challenges/python-tuples/problem) · Easy · Tuples · tuples, `hash()`
- [ ] **HackerRank** · [Finding the percentage](https://www.hackerrank.com/challenges/finding-the-percentage/problem) · Easy · Dictionaries · dict lookup, averages, formatted output
- [ ] **HackerRank** · [Introduction to Sets](https://www.hackerrank.com/challenges/py-introduction-to-sets/problem) · Easy · Sets · `set()`, removing duplicates, `sum()`, `len()`
- [ ] **HackerRank** · [Set .union() Operation](https://www.hackerrank.com/challenges/py-set-union/problem) · Easy · Sets · `union()`, `|`
- [ ] **HackerRank** · [Set .intersection() Operation](https://www.hackerrank.com/challenges/py-set-intersection-operation/problem) · Easy · Sets · `intersection()`, `&`
- [ ] **HackerRank** · [Set .difference() Operation](https://www.hackerrank.com/challenges/py-set-difference-operation/problem) · Easy · Sets · `difference()`, `-`
- [ ] **HackerRank** · [Symmetric Difference](https://www.hackerrank.com/challenges/symmetric-difference/problem) · Easy · Sets · `symmetric_difference()`, sorting output
- [ ] **HackerRank** · [Check Subset](https://www.hackerrank.com/challenges/py-check-subset/problem) · Easy · Sets · `issubset()`, `<=`
- [ ] **LeetCode 349** · [Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/) · Easy · Arrays, sets · `set()`, intersection with `&`, `list()`
- [ ] **LeetCode 1929** · [Concatenation of Array](https://leetcode.com/problems/concatenation-of-array/) · Easy · Lists · list concatenation `nums + nums`, or `extend()`

**Concept check** (try each one before opening the answer)

1. What is the difference between `==` and `is`? What do `[1, 2] == [1, 2]` and `[1, 2] is [1, 2]` give?

   <details><summary>Answer</summary>

   `==` checks whether two objects have the same value; `is` checks whether they are the same object. `[1, 2] == [1, 2]` is `True`, but `[1, 2] is [1, 2]` is `False`, because they are two separate lists. Use `is` mainly for singletons such as `x is None`.

   </details>

2. `a = [1, 2]; b = a; c = a[:]`. After `b.append(3)`, what are `a`, `b` and `c`, and what are `a is b` and `a is c`?

   <details><summary>Answer</summary>

   `a` and `b` are both `[1, 2, 3]`, and `c` is `[1, 2]`. `b = a` does not copy: both names refer to the same list, so `a is b` is `True`. `a[:]` makes a (shallow) copy, so `a is c` is `False`.

   </details>

3. Why does `g = [[0] * 3] * 2; g[0][0] = 7` change both rows, and how do you build a real 2 × 3 grid?

   <details><summary>Answer</summary>

   `[[0] * 3] * 2` repeats the reference to one inner list, so both rows are the same list: `g` becomes `[[7, 0, 0], [7, 0, 0]]`. Use a comprehension, `g = [[0] * 3 for _ in range(2)]`, which builds a new inner list for each row; then `g` becomes `[[7, 0, 0], [0, 0, 0]]`.

   </details>

4. What is the difference between a shallow copy and a deep copy of a nested list such as `[[1], [2]]`?

   <details><summary>Answer</summary>

   A shallow copy (`copy.copy(m)`, `m[:]`, `m.copy()`) makes a new outer list, but the inner lists are shared, so changing `m[0]` also changes the shallow copy. `copy.deepcopy(m)` copies the inner lists too, so later changes to `m` do not affect it.

   </details>

5. Why can a tuple be a dictionary key or set element while a list cannot? Can a tuple ever be unhashable?

   <details><summary>Answer</summary>

   Dict keys and set elements must be hashable, which for built-in types means immutable. `hash((1, 2))` works, but `hash([1, 2])` raises `TypeError: unhashable type: 'list'`. A tuple is unhashable if it contains something unhashable, for example `([1], 2)`. A tuple also only fixes which objects it holds: `t = ([1], 2); t[0].append(3)` gives `([1, 3], 2)`.

   </details>

6. What does `xs.sort()` return, and how is it different from `sorted(xs)`? Why is `x in my_set` usually faster than `x in my_list`?

   <details><summary>Answer</summary>

   `xs.sort()` sorts the list in place and returns `None`, so `ys = xs.sort()` makes `ys` equal to `None`. `sorted(xs)` returns a new sorted list and leaves `xs` unchanged. Sets (and dicts) use hashing, so membership takes about constant time on average, while a list has to scan its elements one by one.

   </details>


## Stage 7: Functions and recursion basics (6)

**What to learn in this stage:** Write your own functions with parameters and return values, then practise recursion: a base case plus a call on a smaller input.

- [ ] **HackerRank** · [Map and Lambda Function](https://www.hackerrank.com/challenges/map-and-lambda-expression/problem) · Easy · Functions · functions, `lambda`, `map()`, `list()`
- [ ] **Striver** · [Sum of First N Numbers](https://takeuforward.org/practice/dsa/sum-of-first-n-numbers) · Basic · Recursion · base case, recursive call
- [ ] **Striver** · [Factorial of a Given Number](https://takeuforward.org/practice/dsa/factorial-of-a-given-number-ii) · Basic · Recursion · recursive factorial
- [ ] **LeetCode 509** · [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) · Easy · Recursion · recursive Fibonacci, or a simple loop
- [ ] **Striver** · [Sum of Digits in a Given Number](https://takeuforward.org/practice/dsa/sum-of-digits-in-a-given-number) · Basic · Recursion (digital root) · repeating digit sums until one digit remains
- [ ] **Striver** · [Reverse an array 2](https://takeuforward.org/practice/dsa/reverse-an-array-ii) · Core · Recursion on arrays · recursion with two indices, or slicing `[::-1]`

**Concept check** (try each one before opening the answer)

1. What does a function return if it computes a value but never uses `return`? What is the difference between `print()` and `return` inside a function?

   <details><summary>Answer</summary>

   It returns `None`. `print()` only displays text; `return` hands a value back to the caller so it can be stored or used. A function that prints the answer but does not return it gives `None` to whoever calls it.

   </details>

2. Why does calling `add(1)` and then `add(2)` on `def add(item, box=[]): box.append(item); return box` give `[1, 2]` the second time?

   <details><summary>Answer</summary>

   Default argument values are evaluated once, when the function is defined, not on each call. So every call that omits `box` shares the same list. Use `box=None` and create a new list inside: `if box is None: box = []`.

   </details>

3. What must every recursive function have, and what happens if it is missing or never reached?

   <details><summary>Answer</summary>

   A base case that returns without recursing, and a recursive step that moves towards it. Without a reachable base case, the calls keep piling up until Python raises `RecursionError` (the default limit is 1000 calls).

   </details>

4. `x = 10`. A function assigns `x = 5` inside and returns it. What are the function's result and the outer `x`? What if the function reads `x` before assigning to it?

   <details><summary>Answer</summary>

   The result is `5` and the outer `x` is still `10`: assigning to `x` inside the function makes `x` a local variable. If the function reads `x` before assigning to it, Python raises `UnboundLocalError: cannot access local variable 'x' where it is not associated with a value`, because `x` is treated as local throughout the function.

   </details>

5. What does `list(map(lambda x: x * x, [1, 2, 3]))` produce, and why is `list()` needed?

   <details><summary>Answer</summary>

   `[1, 4, 9]`. `map()` returns a lazy iterator, not a list, so you wrap it in `list()` to see or reuse all the results. A `lambda` is just a small anonymous function consisting of one expression.

   </details>


## Stage 8: Basic hashing and frequency counting (7)

**What to learn in this stage:** Use dictionaries, `collections.Counter` and `collections.defaultdict` to count occurrences and look values up quickly.

- [ ] **HackerRank** · [collections.Counter()](https://www.hackerrank.com/challenges/collections-counter/problem) · Easy · Frequency counting · `Counter`, iterating counts
- [ ] **HackerRank** · [DefaultDict Tutorial](https://www.hackerrank.com/challenges/defaultdict-tutorial/problem) · Easy · Dictionaries · `defaultdict(list)`, grouping indices
- [ ] **Striver** · [Highest Occurring Element in an Array](https://takeuforward.org/practice/dsa/highest-occurring-element-in-an-array) · Core · Frequency counting · frequency dict or `Counter`, tie-breaking
- [ ] **Striver** · [Second Highest Occurring Element](https://takeuforward.org/practice/dsa/second-highest-occurring-element) · Core · Frequency counting · frequency dict, sorting by frequency
- [ ] **Striver** · [Sum of Highest and Lowest Frequency](https://takeuforward.org/practice/dsa/sum-of-highest-and-lowest-frequency) · Core · Frequency counting · frequency dict, `max()` and `min()` of counts
- [ ] **LeetCode 387** · [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) · Easy · Strings, frequency counting · `Counter`, second pass for the first count of 1
- [ ] **LeetCode 1512** · [Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/) · Easy · Frequency counting · `Counter`, `c * (c - 1) // 2` pairs per value

**Concept check** (try each one before opening the answer)

1. What happens with `d['missing']` compared with `d.get('missing')` and `d.get('missing', 0)`?

   <details><summary>Answer</summary>

   `d['missing']` raises `KeyError`. `d.get('missing')` returns `None`, and `d.get('missing', 0)` returns the default `0`. For counting, `counts[k] = counts.get(k, 0) + 1` is a common pattern.

   </details>

2. What does `Counter('banana')['z']` return, and how is that different from a normal dict?

   <details><summary>Answer</summary>

   `0`. A `Counter` returns `0` for a missing key instead of raising `KeyError`. Reading it does not add the key.

   </details>

3. In what order does a `dict` iterate over its keys? Do sets keep an order?

   <details><summary>Answer</summary>

   In insertion order (guaranteed since Python 3.7). `d = {'b': 1, 'a': 2}; d['c'] = 3` iterates as `b`, `a`, `c`. Sets do **not** guarantee any order.

   </details>

4. Why can `1`, `1.0` and `True` not be three different keys in the same dict?

   <details><summary>Answer</summary>

   They compare equal (`1 == 1.0 == True`) and have the same hash, so they count as the same key. `{1: 'int', 1.0: 'float', True: 'bool'}` has one entry, `{1: 'bool'}`: the first key is kept, and the last value wins.

   </details>

5. What does reading a missing key from a `defaultdict(list)` do, and why can that surprise you?

   <details><summary>Answer</summary>

   It creates the key with an empty list and returns that list. So even `d['missing']` adds `'missing': []` to the dict. Use `key in d` if you only want to test membership.

   </details>


## Stage 9: Basic arrays and lists (11)

**What to learn in this stage:** Practise looping over lists, keeping running totals, maximums and counters, and simple in-place changes.

- [ ] **Striver** · [Sum of Array Elements](https://takeuforward.org/practice/dsa/sum-of-array-elements) · Basic · Arrays · loop accumulator, `sum()`
- [ ] **Striver** · [Count of odd numbers in Array](https://takeuforward.org/practice/dsa/count-of-odd-numbers-in-array) · Basic · Arrays · loop with a counter, `%`
- [ ] **Striver** · [Check if the Array is Sorted I](https://takeuforward.org/practice/dsa/check-if-the-array-is-sorted-i) · Basic · Arrays · comparing neighbours
- [ ] **Striver** · [Reverse an array](https://takeuforward.org/practice/dsa/reverse-an-array) · Basic · Arrays · in-place swap, or slicing
- [ ] **Striver** · [Largest Element](https://takeuforward.org/practice/dsa/largest-element) · Basic · Arrays · running maximum, `max()`
- [ ] **Striver** · [Second Largest Element](https://takeuforward.org/practice/dsa/second-largest-element) · Basic · Arrays · tracking largest and second largest
- [ ] **Striver** · [Linear Search](https://takeuforward.org/practice/dsa/linear-search) · Basic · Arrays · loop with index, early return
- [ ] **Striver** · [Left Rotate Array by One](https://takeuforward.org/practice/dsa/left-rotate-array-by-one) · Basic · Arrays · shifting elements, slicing
- [ ] **LeetCode 1480** · [Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) · Easy · Arrays · running total
- [ ] **LeetCode 1672** · [Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth/) · Easy · 2D lists · `sum()` on each row, `max()`
- [ ] **LeetCode 1920** · [Build Array from Permutation](https://leetcode.com/problems/build-array-from-permutation/) · Easy · Arrays · indexing with `nums[nums[i]]`, list comprehension

**Concept check** (try each one before opening the answer)

1. Why is removing items from a list while looping over it, as in `for x in xs: ... xs.remove(x)`, unreliable?

   <details><summary>Answer</summary>

   The loop walks the list by position, and removing an item shifts the later items left, so the next item can be skipped. For `xs = [1, 2, 2, 3]`, removing each `2` inside the loop leaves `[1, 2, 3]`, not `[1, 3]`. Build a new list instead: `xs = [x for x in xs if x != 2]`.

   </details>

2. What is the difference between `xs.reverse()` and `xs[::-1]`? If `ys = xs` and then `ys = ys[::-1]`, does `xs` change?

   <details><summary>Answer</summary>

   `xs.reverse()` reverses the list in place and returns `None`. `xs[::-1]` returns a new reversed list and leaves `xs` unchanged. After `ys = ys[::-1]`, `ys` is rebound to the new list, so `xs` is unchanged.

   </details>

3. How do you left-rotate `[1, 2, 3]` by one position using slicing, and what is the result?

   <details><summary>Answer</summary>

   `a[1:] + a[:1]` gives `[2, 3, 1]`: everything after the first element, followed by the first element.

   </details>

4. What does `enumerate(['a', 'b'], start=1)` produce, and why use it instead of `range(len(xs))`?

   <details><summary>Answer</summary>

   `[(1, 'a'), (2, 'b')]`. It gives each index together with its item, so you do not need `xs[i]` lookups. `start=1` only changes the index numbers; it does not skip items.

   </details>

5. What happens if you call `max()` on an empty list, and how can you avoid the error?

   <details><summary>Answer</summary>

   It raises `ValueError: max() iterable argument is empty`. Check that the list is non-empty first, or pass a default: `max(xs, default=0)`.

   </details>


## Stage 10: Easy, simple DSA (arrays and strings) (12)

**What to learn in this stage:** Simple LeetCode and NeetCode Easy problems. Each one needs only a loop, a set or dictionary, or a built-in, with no non-obvious algorithm.

- [ ] **NeetCode 217** · [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) ([NeetCode](https://neetcode.io/problems/duplicate-integer/question)) · Easy · Arrays, sets · `set()`, comparing lengths
- [ ] **NeetCode 242** · [Valid Anagram](https://leetcode.com/problems/valid-anagram/) ([NeetCode](https://neetcode.io/problems/is-anagram/question)) · Easy · Strings, hashing · `Counter` or `sorted()` on both strings
- [ ] **NeetCode 1** · [Two Sum](https://leetcode.com/problems/two-sum/) ([NeetCode](https://neetcode.io/problems/two-integer-sum/question)) · Easy · Arrays, hashing · dict of seen values to indices
- [ ] **NeetCode 121** · [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) ([NeetCode](https://neetcode.io/problems/buy-and-sell-crypto/question)) · Easy · Arrays · one pass keeping the minimum price so far
- [ ] **NeetCode 125** · [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) ([NeetCode](https://neetcode.io/problems/is-palindrome/question)) · Easy · Strings · `isalnum()`, `lower()`, comparing with the reverse
- [ ] **NeetCode 283** · [Move Zeroes](https://leetcode.com/problems/move-zeroes/) ([NeetCode](https://neetcode.io/problems/move-zeroes/question)) · Easy · Arrays · building the non-zero part, then filling zeroes
- [ ] **NeetCode 26** · [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) ([NeetCode](https://neetcode.io/problems/remove-duplicates-from-sorted-array/question)) · Easy · Arrays · write index, comparing neighbours
- [ ] **NeetCode 268** · [Missing Number](https://leetcode.com/problems/missing-number/) ([NeetCode](https://neetcode.io/problems/missing-number/question)) · Easy · Arrays, maths · expected sum `n*(n+1)//2` minus actual sum, or a set
- [ ] **NeetCode 136** · [Single Number](https://leetcode.com/problems/single-number/) ([NeetCode](https://neetcode.io/problems/single-number/question)) · Easy · Arrays, hashing · `Counter`, or XOR
- [ ] **NeetCode 66** · [Plus One](https://leetcode.com/problems/plus-one/) ([NeetCode](https://neetcode.io/problems/plus-one/question)) · Easy · Arrays, digits · carry from the end, or convert to an integer and back
- [ ] **LeetCode 485** · [Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/) · Easy · Arrays · running count and maximum
- [ ] **LeetCode 414** · [Third Maximum Number](https://leetcode.com/problems/third-maximum-number/) · Easy · Arrays · tracking the top three distinct values, or `set()` and `sorted()`

**Concept check** (try each one before opening the answer)

1. Why does `len(set(nums)) != len(nums)` tell you whether a list contains duplicates?

   <details><summary>Answer</summary>

   A set keeps only one copy of each value, so if any value repeats, the set is shorter than the list. If the lengths are equal, every value is unique.

   </details>

2. Why does comparing `sorted(s)` with `sorted(t)` work for checking anagrams, and what does `Counter` do differently?

   <details><summary>Answer</summary>

   Two strings are anagrams exactly when they contain the same characters the same number of times. Sorting puts equal characters together, so the sorted results are equal. `Counter(s) == Counter(t)` compares the character counts directly and is faster for long strings.

   </details>

3. Why does XOR-ing all elements find the single number when every other number appears twice?

   <details><summary>Answer</summary>

   `x ^ x` is `0` and `x ^ 0` is `x`, and XOR does not depend on order. Pairs cancel out, leaving only the number that appears once. For example, `1 ^ 2 ^ 1` is `2`.

   </details>

4. For Missing Number with values from `0` to `n`, why does `n * (n + 1) // 2 - sum(nums)` give the missing value?

   <details><summary>Answer</summary>

   $\frac{n(n+1)}{2}$ is the sum of all integers from `0` to `n`. Subtracting the sum of the values that are present leaves exactly the missing one.

   </details>

5. In Two Sum, why is a dict of values seen so far faster than checking every pair?

   <details><summary>Answer</summary>

   For each value `x`, the needed partner `target - x` can be looked up in the dict in about constant time, so one pass is enough. Checking every pair takes time proportional to $n^2$.

   </details>

## Common beginner gotchas

Short reminders of the traps beginners hit most often, tagged with the stage where each one matters. Every example was run on Python 3.13 and 3.14.

- **Mutable default arguments** (Stage 7). Wrong: `def f(x, acc=[]): acc.append(x); return acc`, where `f(1)` then `f(2)` gives `[1, 2]`. Fix: `def f(x, acc=None):` and create the list inside with `if acc is None: acc = []`. Why: default values are created once, when the function is defined, so every call shares the same list.
- **`=` vs `==`** (Stage 2). Wrong: `if x = 5:`. Fix: `if x == 5:`. Why: `=` assigns and `==` compares; using `=` in a condition is a `SyntaxError`.
- **`is` vs `==` for numbers and strings** (Stage 6). Wrong: `if name is 'admin':` or `if n is 257:`. Fix: use `==` to compare values, and keep `is` for `None` (`x is None`). Why: `is` checks identity, not value. CPython reuses some objects (small ints from -5 to 256, and some strings), so `is` can look correct by accident. For example, `a = 257; b = 257; a is b` is `True` in a script because both names share one constant, but `int('257') is int('257')` is `False`, and Python warns about `is` with a literal.
- **Modifying a list while iterating over it** (Stage 9). Wrong: `for x in xs: if x == 2: xs.remove(x)`, which turns `[1, 2, 2, 3]` into `[1, 2, 3]`. Fix: build a new list, `xs = [x for x in xs if x != 2]`. Why: removing an item shifts the later items left, so the loop skips the next one.
- **Integer vs float division, and float precision** (Stage 1). Wrong: expecting `7 / 2` to be `3`, `-7 // 2` to be `-3`, or `0.1 + 0.2 == 0.3` to be `True`. Fix: use `//` when you need a whole number, remember it rounds down (`-7 // 2` is `-4`), and compare floats with `math.isclose()`. Why: `/` always returns a float (`3.5`), and binary floats cannot store `0.1` exactly (`0.1 + 0.2` is `0.30000000000000004`).
- **`[[0] * n] * m` aliasing** (Stage 6). Wrong: `g = [[0] * 3] * 2; g[0][0] = 7` gives `[[7, 0, 0], [7, 0, 0]]`. Fix: `g = [[0] * 3 for _ in range(2)]`. Why: the outer `* 2` repeats a reference to the same inner list, so both rows are one list.
- **String immutability** (Stage 5). Wrong: `s[0] = 'H'`, or calling `s.upper()` and expecting `s` to change. Fix: build a new string and keep it, for example `s = 'H' + s[1:]` or `s = s.upper()`. Why: strings cannot be changed in place; methods return a new string.
- **Off-by-one with `range` and slicing** (Stages 2 and 5). Wrong: expecting `range(1, 5)` to include `5`, or `'abcdef'[1:4]` to be `'bcde'`. Fix: remember the stop is excluded: `range(1, 5)` is `1, 2, 3, 4`, and `'abcdef'[1:4]` is `'bcd'`. Why: both stop before the end value, so a slice `s[i:j]` has `j - i` characters.
- **Shadowing built-ins** (all stages). Wrong: `list = [1, 2, 3]` and later `list((4, 5))`, which raises `TypeError: 'list' object is not callable`. Fix: use names like `items`, `text` or `total` instead of `list`, `str`, `sum`, `dict` or `input`. Why: assigning to a built-in name hides the built-in for the rest of that scope.
- **Late-binding closures in loops** (Stage 7). Wrong: `funcs = [lambda: i for i in range(3)]`, where calling them gives `[2, 2, 2]`. Fix: capture the value with a default argument, `lambda i=i: i`, which gives `[0, 1, 2]`. Why: the functions look up `i` when they are called, not when they are created, so they all see the final value.
- **Dict key order, and `KeyError` vs `.get`** (Stages 6 and 8). Wrong: `d['c']` for a missing key, or assuming sets keep an order. Fix: `d.get('c')` (returns `None`) or `d.get('c', 0)`. Why: `d['c']` raises `KeyError: 'c'`. Dicts keep insertion order (`{'b': 1, 'a': 2}` iterates `b`, `a`), but sets do not guarantee any order.
- **`sort()` returns `None`** (Stage 6). Wrong: `nums = nums.sort()`, which makes `nums` equal to `None`. Fix: `nums.sort()` on its own line, or `nums = sorted(nums)`. Why: `list.sort()` sorts in place and returns `None`; `sorted()` returns a new list.
- **Comparison chaining** (Stage 2). Wrong: reading `1 < x < 5` as `(1 < x) < 5`, or writing `x < 1 or x > 5` when you meant "x is between 1 and 5". Fix: use `1 < x < 5`, which means `1 < x and x < 5`. Why: Python chains comparisons, unlike some other languages.
- **`input()` returns a string** (Stage 1). Wrong: `n = input()` and then `n * 2`, which repeats the text (`'42'` gives `'4242'`). Fix: `n = int(input())`, so `n * 2` is `84`. Why: `input()` always returns `str`, even when the user types digits.
- **Indentation and mixed tabs** (Stages 2 and 3). Wrong: indenting one line of a block with a tab and the next with spaces, which raises `TabError: inconsistent use of tabs and spaces in indentation`. Fix: use 4 spaces per level everywhere, and let your editor insert spaces for Tab. Why: Python uses indentation to define blocks, and it does not allow tabs and spaces to be mixed inconsistently.
