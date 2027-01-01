# Python Basics Tracker

A beginner tracker for **Python fundamentals**, built from Striver's takeUforward basics (the "Beginner Problems" part of the A2Z DSA sheet), HackerRank's Python track, and simple Easy problems from LeetCode and NeetCode. It starts from input/output and builds up through conditionals, loops, patterns, basic maths, strings, lists, tuples, dictionaries, sets, functions, recursion and frequency counting. It ends with a short set of **easy, simple** array and string problems. DSA problems that need real algorithmic logic (Medium or Hard problems, dynamic programming, graphs, trees, backtracking, sliding window, and two-pointer problems beyond the trivial) are left out.

**How to use:** go through the stages in order, starting at Stage 1. Open each problem from its link and solve it in Python. When it's solved, tick its box by changing `- [ ]` to `- [x]`. Each line shows the source (and the LeetCode number where there is one), the linked title, the level, the topic, and the Python concept it practises. On takeUforward you can pick Python in the editor. On NeetCode problems, the NeetCode page is linked next to the LeetCode page.

## Progress summary

| Stage | Problems | Striver | HackerRank | LeetCode | NeetCode | Done |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1. Input, output and data types | 8 | 0 | 8 | 0 | 0 | 0 / 8 |
| 2. Conditionals and loops | 3 | 0 | 2 | 1 | 0 | 0 / 3 |
| 3. Pattern printing (Striver) | 12 | 12 | 0 | 0 | 0 | 0 / 12 |
| 4. Basic maths | 14 | 10 | 0 | 4 | 0 | 0 / 14 |
| 5. Strings | 10 | 0 | 7 | 2 | 1 | 0 / 10 |
| 6. Lists, tuples, dictionaries and sets | 13 | 0 | 12 | 1 | 0 | 0 / 13 |
| 7. Functions and recursion basics | 6 | 4 | 1 | 1 | 0 | 0 / 6 |
| 8. Basic hashing and frequency counting | 5 | 3 | 2 | 0 | 0 | 0 / 5 |
| 9. Basic arrays and lists | 10 | 8 | 0 | 2 | 0 | 0 / 10 |
| 10. Easy, simple DSA (arrays and strings) | 12 | 0 | 0 | 2 | 10 | 0 / 12 |
| **Total** | **93** | **37** | **32** | **13** | **11** | **0 / 93** |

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

## Stage 2: Conditionals and loops (3)

**What to learn in this stage:** Practise `if`/`elif`/`else`, comparison and boolean operators, `for` and `while` loops, and `range()`.

- [ ] **HackerRank** · [Python If-Else](https://www.hackerrank.com/challenges/py-if-else/problem) · Easy · Conditionals · `if`/`elif`/`else`, `%`, chained comparisons
- [ ] **HackerRank** · [Loops](https://www.hackerrank.com/challenges/python-loops/problem) · Easy · Loops · `for` loop over `range()`, squares
- [ ] **LeetCode 412** · [Fizz Buzz](https://leetcode.com/problems/fizz-buzz/) · Easy · Loops with conditions · loop, `%`, `str()` conversion, building a list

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

## Stage 5: Strings (10)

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

## Stage 6: Lists, tuples, dictionaries and sets (13)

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

## Stage 7: Functions and recursion basics (6)

**What to learn in this stage:** Write your own functions with parameters and return values, then practise recursion: a base case plus a call on a smaller input.

- [ ] **HackerRank** · [Map and Lambda Function](https://www.hackerrank.com/challenges/map-and-lambda-expression/problem) · Easy · Functions · functions, `lambda`, `map()`, `list()`
- [ ] **Striver** · [Sum of First N Numbers](https://takeuforward.org/practice/dsa/sum-of-first-n-numbers) · Basic · Recursion · base case, recursive call
- [ ] **Striver** · [Factorial of a Given Number](https://takeuforward.org/practice/dsa/factorial-of-a-given-number-ii) · Basic · Recursion · recursive factorial
- [ ] **LeetCode 509** · [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) · Easy · Recursion · recursive Fibonacci, or a simple loop
- [ ] **Striver** · [Sum of Digits in a Given Number](https://takeuforward.org/practice/dsa/sum-of-digits-in-a-given-number) · Basic · Recursion (digital root) · repeating digit sums until one digit remains
- [ ] **Striver** · [Reverse an array 2](https://takeuforward.org/practice/dsa/reverse-an-array-ii) · Core · Recursion on arrays · recursion with two indices, or slicing `[::-1]`

## Stage 8: Basic hashing and frequency counting (5)

**What to learn in this stage:** Use dictionaries, `collections.Counter` and `collections.defaultdict` to count occurrences and look values up quickly.

- [ ] **HackerRank** · [collections.Counter()](https://www.hackerrank.com/challenges/collections-counter/problem) · Easy · Frequency counting · `Counter`, iterating counts
- [ ] **HackerRank** · [DefaultDict Tutorial](https://www.hackerrank.com/challenges/defaultdict-tutorial/problem) · Easy · Dictionaries · `defaultdict(list)`, grouping indices
- [ ] **Striver** · [Highest Occurring Element in an Array](https://takeuforward.org/practice/dsa/highest-occurring-element-in-an-array) · Core · Frequency counting · frequency dict or `Counter`, tie-breaking
- [ ] **Striver** · [Second Highest Occurring Element](https://takeuforward.org/practice/dsa/second-highest-occurring-element) · Core · Frequency counting · frequency dict, sorting by frequency
- [ ] **Striver** · [Sum of Highest and Lowest Frequency](https://takeuforward.org/practice/dsa/sum-of-highest-and-lowest-frequency) · Core · Frequency counting · frequency dict, `max()` and `min()` of counts

## Stage 9: Basic arrays and lists (10)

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
