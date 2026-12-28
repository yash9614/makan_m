# Python Core Concept Tracker

A concept tracker for **core, practical Python**, designed to run **in parallel** with the Python basics tracker. The basics tracker builds fluency with input/output, conditionals, loops, strings, collections, functions and easy problems. This tracker adds the everyday and industrial skills that problem sets usually skip: exceptions, files and modules, generators, classes, the standard library, decorators, type hints, threading, asyncio, and small programs that combine them.

**Runs in parallel with:**

- [Python Basics Tracker on the `python-tracker` branch](https://github.com/yash9614/makan_m/blob/python-tracker/python_tracker.md): the original 90 problems in Stages 1–10.
- [Python Basics Tracker on `main`](python_tracker) (file `python_tracker`): the same Stages 1–10, later extended to 142 problems with practice-board and iNeuron additions.

The stage pairing below works with either version, because both use the same Stages 1–10.

**How to use:** each week, do the basics-tracker stages listed in the [parallel study plan](#parallel-study-plan) and the core stages paired with them. Tick a box by changing `- [ ]` to `- [x]` when you have written and run the code yourself. Items marked **Script** point to the example scripts in [yash9614/Nrish_Karik_SataDience](https://github.com/yash9614/Nrish_Karik_SataDience/tree/main/DSA-Python/python-udemy-main): read the script, retype it, then change it as the item asks. Items marked **Explain the bug** or **Fix** are short debugging drills: predict or explain what goes wrong, then write the corrected version. Open the **Interview Q&A** toggles only after trying to answer out loud.

**Scope rule (same as the basics tracker):** start from the basics, keep exercises small, and leave out logic-heavy DSA. Nothing here is meant to be hard; the concurrency stages are about understanding behaviour, not clever algorithms.

## Contents

- [Master progress table](#master-progress-table)
- [Parallel study plan](#parallel-study-plan)
- [How the core stages map to the review suggestions](#how-the-core-stages-map-to-the-review-suggestions)
- [Stage C1: Exceptions and error handling](#stage-c1-exceptions-and-error-handling)
- [Stage C2: Files, modules and context managers](#stage-c2-files-modules-and-context-managers)
- [Stage C3: Comprehensions, generators and iterators](#stage-c3-comprehensions-generators-and-iterators)
- [Stage C4: Classes and practical OOP basics](#stage-c4-classes-and-practical-oop-basics)
- [Stage C5: Standard library depth](#stage-c5-standard-library-depth)
- [Stage C6: Decorators and type hints basics](#stage-c6-decorators-and-type-hints-basics)
- [Stage C7: Threading basics](#stage-c7-threading-basics)
- [Stage C8: Asyncio basics](#stage-c8-asyncio-basics)
- [Stage C9: Async plus blocking work](#stage-c9-async-plus-blocking-work)
- [Stage C10: Mixing threads, processes and async](#stage-c10-mixing-threads-processes-and-async)
- [Stage C11: Mini-projects](#stage-c11-mini-projects)
- [Production and interview readiness checklist](#production-and-interview-readiness-checklist)

## Master progress table

| Core stage | Topic | Review stage | Paired basics stage(s) | Items | Est. time | Status |
| --- | --- | --- | --- | ---: | --- | --- |
| C1 | Exceptions and error handling | 11 | 1–2 | 8 | 3–4 h | - [ ] |
| C2 | Files, modules and context managers | 12 (+18 context managers) | 3–4 | 8 | 3–4 h | - [ ] |
| C3 | Comprehensions, generators and iterators | 17 | 5–6 | 7 | 3 h | - [ ] |
| C4 | Classes and practical OOP basics | OOP gap | 6–7 | 7 | 4 h | - [ ] |
| C5 | Standard library depth | stdlib gap | 6, 8 | 8 | 3–4 h | - [ ] |
| C6 | Decorators and type hints basics | 18–19 | 7 | 8 | 3–4 h | - [ ] |
| C7 | Threading basics | 13 | 8–9 | 8 | 4 h | - [ ] |
| C8 | Asyncio basics | 14 | 9 | 7 | 3–4 h | - [ ] |
| C9 | Async plus blocking work | 15 | 10 | 6 | 2–3 h | - [ ] |
| C10 | Mixing threads, processes and async | 16 | 10 | 6 | 3 h | - [ ] |
| C11 | Mini-projects (4 small tools) | mini-project gap | After 10, or alongside C8–C10 | 4 | 8–10 h | - [ ] |
| — | Production and interview readiness checklist | — | End | 12 | 2 h | - [ ] |
| **Total** | | | | **89** | **about 42–48 h** | |

## Parallel study plan

About 5 weeks at roughly 8–10 hours a week, split between the two trackers. If you have less time, stretch each week to two; the pairing stays the same. No calendar dates are needed.

| Week | Basics tracker (`python_tracker.md`, Stages 1–10) | Core tracker (this file) | Why they pair | Suggested split |
| --- | --- | --- | --- | --- |
| Week 1 | Stages 1–3: input/output and data types, conditionals and loops, pattern printing | C1 Exceptions and error handling; start C2 Files, modules and context managers | `input()` returns strings that often fail `int()`; loops and conditions are where `try`/`except` first pays off | 60% basics, 40% core |
| Week 2 | Stages 4–5: basic maths, strings | Finish C2; C3 Comprehensions, generators and iterators | String and maths drills become small file-processing and streaming scripts | 50% basics, 50% core |
| Week 3 | Stages 6–7: lists, tuples, dictionaries and sets; functions and recursion basics | C4 Classes and practical OOP; C5 Standard library depth; start C6 Decorators and type hints | Dictionaries lead naturally to `defaultdict` and `Counter`; functions lead to classes, decorators and type hints | 50% basics, 50% core |
| Week 4 | Stages 8–9: basic hashing and frequency counting; basic arrays and lists | Finish C6; C7 Threading basics; C8 Asyncio basics | Frequency counting is reused in the log-analyzer project; concurrency starts once functions are comfortable | 40% basics, 60% core |
| Week 5 | Stage 10: easy, simple DSA (arrays and strings) | C9 Async plus blocking work; C10 Mixing threads, processes and async; C11 Mini-projects; readiness checklist | The mini-projects combine everything; finish any basics problems left over | 30% basics, 70% core |

**Recommended time per basics stage** (rough guide): Stage 1 about 2 h, Stage 2 about 1.5 h, Stage 3 about 3 h, Stage 4 about 3 h, Stage 5 about 2.5 h, Stage 6 about 3.5 h, Stage 7 about 2 h, Stage 8 about 2 h, Stage 9 about 2.5 h, Stage 10 about 3 h.

## How the core stages map to the review suggestions

| Review suggestion | Where it is covered |
| --- | --- |
| Stage 11: Exceptions and error handling | [Stage C1](#stage-c1-exceptions-and-error-handling) |
| Stage 12: Files and context managers | [Stage C2](#stage-c2-files-modules-and-context-managers) |
| Stage 13: Threading basics | [Stage C7](#stage-c7-threading-basics) |
| Stage 14: Asyncio basics | [Stage C8](#stage-c8-asyncio-basics) |
| Stage 15: Async plus blocking work | [Stage C9](#stage-c9-async-plus-blocking-work) |
| Stage 16: Mixing threads and async | [Stage C10](#stage-c10-mixing-threads-processes-and-async) |
| Stage 17: Generators and iterators | [Stage C3](#stage-c3-comprehensions-generators-and-iterators) |
| Stage 18: Decorators and context managers | [Stage C6](#stage-c6-decorators-and-type-hints-basics) and [Stage C2](#stage-c2-files-modules-and-context-managers) |
| Stage 19: Type hints basics | [Stage C6](#stage-c6-decorators-and-type-hints-basics) |
| Gap: OOP basics (5–7 problems) | [Stage C4](#stage-c4-classes-and-practical-oop-basics) |
| Gap: standard library depth | [Stage C5](#stage-c5-standard-library-depth) |
| Gap: writing small programs (3–4 mini-projects) | [Stage C11](#stage-c11-mini-projects) |
| Suggestion: time per stage or weekly plan | [Parallel study plan](#parallel-study-plan) |
| Suggestion: official tutorial reference per stage | The **Docs** line in every stage |

## Stage C1: Exceptions and error handling

**What to learn:** Handle runtime errors with `try`/`except`/`else`/`finally`, catch several exception types, raise your own exceptions, and keep the original cause with `raise ... from`.

**Docs:** [Errors and Exceptions (tutorial)](https://docs.python.org/3/tutorial/errors.html) · [Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)

**Parallel pairing:** basics Stages 1–2 (input/output, conditionals and loops). Review Stage 11.

**Scripts:** [`01_basic.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/01_basic.py) to [`08_file_handling.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/08_file_handling.py) in `11_exceptions/`.

- [ ] **Script** · [`01_basic.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/01_basic.py) and [`02_try_except.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/02_try_except.py) · Run the unhandled `IndexError`, read the traceback from bottom to top, then catch a `KeyError` on a missing menu item and print a friendly message.
- [ ] **Script** · [`03_complex_try.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/03_complex_try.py) · Trace which of `try`, `except`, `else` and `finally` run for a good flavor and for `"unknown"`. Write the order down before running it.
- [ ] **Script** · [`04_multiple_exception.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/04_multiple_exception.py) · Handle `KeyError` and `TypeError` in separate `except` clauses, then rewrite it with one clause `except (KeyError, TypeError) as e` and explain when each style is better.
- [ ] **Script** · [`05_custom_exceptions.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/05_custom_exceptions.py) and [`06_custom_except_two.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/06_custom_except_two.py) · Replace the built-in `ValueError` with your own `UnsupportedFlavorError(Exception)`, and catch `OutOfIngredientsError` so the program does not crash.
- [ ] **Script** · [`07_complete_order.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/07_complete_order.py) · Catch `InvalidChaiError` and `TypeError` separately instead of `except Exception`, and keep the `finally` message.
- [ ] Write `parse_int(text)` that converts user input and, on `ValueError`, re-raises a clearer `ValueError(f"not a number: {text!r}") from e`. Print the chained traceback and identify the `__cause__`.
- [ ] **Explain the bug** · A bare `except:` swallows errors, including `KeyboardInterrupt`:

```python
def load_count(text):
    try:
        return int(text)
    except:
        return 0

print(load_count("12"))
print(load_count("twelve"))
```

  Explain why returning `0` for bad input can hide real bugs, and why a bare `except:` is worse than `except ValueError:`. Fix it so bad input is reported (log or raise) instead of silently becoming `0`.
- [ ] **Fix the pitfall** · Write a loop that keeps asking for a number until the input is valid, using `try`/`except ValueError` inside a `while True` loop and `break` on success.

**Key industrial pitfalls**

- Catch the most specific exception you can handle. `except Exception` is acceptable at a top-level boundary (for example a request handler) only if you log it.
- Keep the `try` block small so you know which line raised the error.
- Use `else` for code that should run only when no exception happened, and `finally` (or `with`) for cleanup.
- Never use exceptions for normal control flow in hot loops without a reason, but "easier to ask forgiveness than permission" (EAFP) is idiomatic Python for lookups and conversions.

<details><summary>Interview Q&A: What is the difference between <code>else</code> and <code>finally</code> in a <code>try</code> statement?</summary>

`else` runs only if the `try` block finished without raising an exception, so it holds code that depends on success. `finally` always runs, whether the block succeeded, raised, or returned, so it is used for cleanup such as closing resources. In practice, `with` statements often replace `finally` for cleanup.

</details>

<details><summary>Interview Q&A: Why is a bare <code>except:</code> discouraged?</summary>

A bare `except:` catches every exception that inherits from `BaseException`, including `KeyboardInterrupt` and `SystemExit`, so Ctrl+C or a shutdown can be swallowed. It also hides bugs such as `NameError` from typos. Catch specific exceptions, or `except Exception` at a boundary where you log the error.

</details>

<details><summary>Interview Q&A: What does <code>raise ... from</code> do?</summary>

It chains exceptions. `raise NewError("...") from e` sets the new exception's `__cause__` to `e`, and the traceback shows "The above exception was the direct cause of the following exception". This keeps the original low-level error while presenting a clearer high-level one. `raise NewError(...) from None` hides the context.

</details>

## Stage C2: Files, modules and context managers

**What to learn:** Read and write text, CSV and JSON files safely with `with`, work with paths using `pathlib`, split code into modules, and write your own context managers.

**Docs:** [Reading and Writing Files (tutorial)](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files) · [Modules (tutorial)](https://docs.python.org/3/tutorial/modules.html) · [`pathlib`](https://docs.python.org/3/library/pathlib.html) · [`contextlib`](https://docs.python.org/3/library/contextlib.html) · [`csv`](https://docs.python.org/3/library/csv.html) · [`json`](https://docs.python.org/3/library/json.html)

**Parallel pairing:** basics Stages 3–4 (patterns, basic maths). Review Stage 12, plus the context-manager part of review Stage 18.

**Scripts:** extends [`08_file_handling.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/08_file_handling.py).

- [ ] **Script** · [`08_file_handling.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/11_exceptions/08_file_handling.py) · Compare the commented `open()`/`try`/`finally` version with the `with open(...)` version. Extend it to append (`"a"`) two more orders, then read the file back line by line and print each line with `.strip()`.
- [ ] Read a text file that may not exist: catch `FileNotFoundError` and print a clear message. Always pass `encoding="utf-8"`.
- [ ] Write a list of dictionaries to a CSV file with `csv.DictWriter`, then read it back with `csv.DictReader` (use `newline=""` when opening CSV files).
- [ ] Save a dictionary to JSON with `json.dump(..., indent=2)` and load it with `json.load`. Handle `json.JSONDecodeError` for a broken file.
- [ ] Redo the text-file exercise with `pathlib.Path`: `Path("orders.txt").read_text(encoding="utf-8")`, `.write_text()`, `.exists()`, `.suffix`, and `Path("data") / "orders.txt"`.
- [ ] Create `utils.py` with a function, import it from `main.py`, and add `if __name__ == "__main__":` so the demo code runs only when the file is executed directly.
- [ ] Write a custom context manager twice: once as a class with `__enter__`/`__exit__`, and once with `@contextlib.contextmanager` and `yield`. Make it print "opened" and "closed" around a block, and confirm "closed" prints even if the block raises.
- [ ] **Explain the bug** · The file is never closed explicitly, and the path depends on where the script is run from:

```python
from pathlib import Path

def count_lines(name):
    f = open(name)
    return len(f.readlines())

print(count_lines("orders.txt"))
print(Path("orders.txt").exists())
```

  Explain why relying on garbage collection to close files is risky (especially with writes, which may stay buffered), and fix it with `with`. Then explain why a relative path can fail when the working directory changes, and fix it with `Path(__file__).parent / name`.

**Key industrial pitfalls**

- Always use `with` for files, network sessions and locks.
- Specify `encoding="utf-8"` explicitly; the default depends on the platform.
- Use `pathlib` for new code; it is clearer than string concatenation for paths.
- Do not name your own module after a standard library module (for example `json.py` or `csv.py`), or imports will break.

<details><summary>Interview Q&A: Why use <code>with</code> instead of <code>open()</code> and <code>close()</code>?</summary>

`with` guarantees that the file is closed when the block ends, even if an exception is raised, because the context manager's `__exit__` runs during cleanup. Manual `close()` is easy to skip on early returns or errors, which can leak file handles or leave buffered writes unflushed.

</details>

<details><summary>Interview Q&A: What does <code>if __name__ == "__main__":</code> do?</summary>

When a file is run directly, Python sets its `__name__` to `"__main__"`. When it is imported, `__name__` is the module name. The guard lets a file act both as an importable module and as a script, without running its demo or CLI code on import.

</details>

<details><summary>Interview Q&A: How do you write a context manager?</summary>

Either define a class with `__enter__` (returns the resource) and `__exit__` (does cleanup; returning a true value suppresses the exception), or decorate a generator function with `@contextlib.contextmanager`, put setup before `yield`, and cleanup in `finally` after `yield`.

</details>

## Stage C3: Comprehensions, generators and iterators

**What to learn:** Build lists, dicts and sets with comprehensions, and process data lazily with generator expressions, `yield` and `yield from` so large files never need to fit in memory.

**Docs:** [List Comprehensions (tutorial)](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions) · [Generators (HOWTO, via tutorial on classes/iterators)](https://docs.python.org/3/tutorial/classes.html#generators) · [`yield` expressions](https://docs.python.org/3/reference/expressions.html#yield-expressions)

**Parallel pairing:** basics Stages 5–6 (strings; lists, tuples, dictionaries and sets). Review Stage 17.

**Scripts:** [`08_generators/01_basics.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/08_generators/01_basics.py).

- [ ] Write a dict comprehension that maps each word in a sentence to its length, and a set comprehension of the unique lowercase first letters.
- [ ] Rewrite a `for` loop that builds a filtered list as a list comprehension with an `if`, then as a generator expression passed to `sum()`. Compare the two with a large range.
- [ ] **Script** · [`01_basics.py` (generators)](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/08_generators/01_basics.py) · Step through the generator with `next()`, then trigger `StopIteration` and explain why a `for` loop does not show that error.
- [ ] Write a generator `read_lines(path)` that yields stripped, non-empty lines from a file one at a time, and use it in a pipeline: `read_lines` → filter → count.
- [ ] Use `yield from` to chain two generators (for example lines from two files) into one.
- [ ] Compare memory: build a list of 1,000,000 squares versus a generator expression, and check sizes with `sys.getsizeof()`. Explain why the generator stays small.
- [ ] **Explain the bug** · A generator can be consumed only once:

```python
squares = (n * n for n in range(5))
print(sum(squares))
print(list(squares))
print(max(squares, default=None))
```

  Predict the three outputs, explain why the second and third are empty, and fix it either by recreating the generator or by materializing a list when you really need to reuse the values.

**Key industrial pitfalls**

- Generators are lazy and single-use; convert to a list only if you need random access or reuse.
- Do not build huge lists just to loop over them once; stream instead.
- Keep comprehensions readable: if it needs more than one condition and one loop, a normal loop is clearer.

<details><summary>Interview Q&A: What is the difference between an iterable, an iterator and a generator?</summary>

An iterable is anything you can loop over (it has `__iter__`), such as a list. An iterator is the object that produces values one at a time with `__next__` and remembers its position. A generator is an iterator created by a function with `yield` or by a generator expression; it produces values lazily and raises `StopIteration` when done.

</details>

<details><summary>Interview Q&A: When would you use a generator instead of a list?</summary>

When you process items one at a time and do not need them all at once, especially for large or unbounded data such as log files, database cursors or streams. Generators keep memory roughly constant and can start producing results before all input is read.

</details>

## Stage C4: Classes and practical OOP basics

**What to learn:** Model data and behaviour with classes: `__init__`, instance vs class attributes, methods, `@property`, `@dataclass`, simple inheritance and composition, and readable `__repr__`/`__eq__`.

**Docs:** [Classes (tutorial)](https://docs.python.org/3/tutorial/classes.html) · [`dataclasses`](https://docs.python.org/3/library/dataclasses.html)

**Parallel pairing:** basics Stages 6–7 (collections; functions and recursion basics). Review gap: OOP basics (5–7 problems).

- [ ] Create a `Chai` class with `flavor` and `price` set in `__init__`, and a method `describe()` that returns an f-string. Create two instances and call the method.
- [ ] Add `__repr__` so printing an instance shows useful information, and `__eq__` so two objects with the same flavor and price compare equal.
- [ ] Show the difference between an instance attribute and a class attribute: add a class attribute `shop_name`, change it on the class, and see it on all instances.
- [ ] Add a `@property` `price_with_tax` and a setter for `price` that rejects negative values with `ValueError`.
- [ ] Rewrite the `Chai` class as a `@dataclass` and compare how much code disappears (`__init__`, `__repr__`, `__eq__` are generated).
- [ ] Use simple inheritance: `MasalaChai(Chai)` overrides `describe()`. Then model composition: an `Order` holds a list of `Chai` objects and computes a total.
- [ ] **Explain the bug** · A mutable class attribute is shared by every instance:

```python
class Order:
    items = []

    def add(self, item):
        self.items.append(item)

a = Order()
b = Order()
a.add("masala")
print(b.items)
```

  Explain why `b.items` is not empty, and fix it by creating `self.items = []` inside `__init__`.

**Key industrial pitfalls**

- Never use a mutable default (list or dict) as a class attribute unless it is intentionally shared.
- Prefer composition over deep inheritance hierarchies.
- Use `@dataclass` for simple data containers; add `frozen=True` when instances should not change.

<details><summary>Interview Q&A: What is the difference between a class attribute and an instance attribute?</summary>

A class attribute is stored on the class and shared by all instances. An instance attribute is stored on each object, usually set via `self` in `__init__`. Lookup checks the instance first, then the class. Mutating a shared mutable class attribute affects every instance, which is a common bug.

</details>

<details><summary>Interview Q&A: What does <code>@dataclass</code> give you?</summary>

It auto-generates `__init__`, `__repr__` and `__eq__` from annotated fields, and optionally ordering, frozen (read-only) instances, and default factories for mutable defaults. It is ideal for small data-holding classes.

</details>

<details><summary>Interview Q&A: What is the difference between <code>__str__</code> and <code>__repr__</code>?</summary>

`__repr__` is the unambiguous developer representation, used in the REPL and in containers; ideally it looks like code that recreates the object. `__str__` is the readable form for users, used by `print()`. If `__str__` is missing, Python falls back to `__repr__`.

</details>

## Stage C5: Standard library depth

**What to learn:** Use the batteries included for everyday data and backend work: `collections` (`defaultdict`, `deque`, `namedtuple`, `Counter`), `itertools`, `functools`, `pathlib`, `logging`, `argparse`, `json` and `csv`.

**Docs:** [`collections`](https://docs.python.org/3/library/collections.html) · [`itertools`](https://docs.python.org/3/library/itertools.html) · [`functools`](https://docs.python.org/3/library/functools.html) · [`logging`](https://docs.python.org/3/library/logging.html) · [`argparse`](https://docs.python.org/3/library/argparse.html)

**Parallel pairing:** basics Stages 6 and 8 (collections; basic hashing and frequency counting). Review gap: standard library depth.

- [ ] Group words by first letter with `defaultdict(list)`, and compare with the `dict.setdefault` version.
- [ ] Use `deque(maxlen=3)` as a "last 3 events" buffer, and `deque.popleft()` to process a simple queue in order.
- [ ] Define `Point = namedtuple("Point", "x y")`, create two points, and access fields by name.
- [ ] Use `Counter` on a list of log levels and print `.most_common(2)`.
- [ ] Use `itertools.chain` to loop over two lists as one, `islice` to take the first 5 items of a generator, `groupby` on a **sorted** list of records by key, and `product` to list all size/flavor combinations.
- [ ] Speed up a slow recursive function (for example Fibonacci) with `@functools.lru_cache`, and use `functools.partial` to pre-fill one argument of a function.
- [ ] Replace `print` debugging in a small script with `logging` (`logging.basicConfig(level=logging.INFO)`, `logger.info`, `logger.warning`, `logger.exception` inside an `except`).
- [ ] Add a command-line interface with `argparse`: a positional input file and an optional `--top` integer with a default. Then **explain the bug**: `itertools.groupby` only groups *consecutive* equal keys, so unsorted input produces split groups; fix it by sorting on the same key first.

**Key industrial pitfalls**

- `groupby` needs sorted input on the same key.
- `lru_cache` keeps results in memory and requires hashable arguments; set `maxsize` for long-running services.
- Use `logging` instead of `print` in services so levels, timestamps and destinations can be configured.
- Accessing a missing key on a `defaultdict` creates it; use `.get()` or `in` when you only want to check.

<details><summary>Interview Q&A: When would you use <code>deque</code> instead of a list?</summary>

`deque` gives O(1) appends and pops at both ends, while `list.pop(0)` or `insert(0, x)` is O(n). Use it for queues, sliding windows and "last N items" buffers (`maxlen`).

</details>

<details><summary>Interview Q&A: What is the difference between <code>defaultdict</code> and <code>dict.get</code>?</summary>

`defaultdict(factory)` creates a default value automatically when a missing key is accessed, which simplifies grouping and counting. `dict.get(key, default)` returns a default without inserting anything. Use `defaultdict` when you build the structure, and `get` when you only read.

</details>

## Stage C6: Decorators and type hints basics

**What to learn:** Write decorators with `@functools.wraps` (timing, logging, retry), and add modern type hints: `list[str]`, `dict[str, int]`, `X | None`, `Callable`, `TypedDict` and a simple `Protocol`.

**Docs:** [Decorators primer](https://docs.python.org/3/glossary.html#term-decorator) · [`functools.wraps`](https://docs.python.org/3/library/functools.html#functools.wraps) · [`typing`](https://docs.python.org/3/library/typing.html) · [Type hints cheat sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html)

**Parallel pairing:** basics Stage 7 (functions and recursion basics). Review Stages 18 (decorators) and 19 (type hints).

**Scripts:** [`09_decorators/`](https://github.com/yash9614/Nrish_Karik_SataDience/tree/main/DSA-Python/python-udemy-main/09_decorators).

- [ ] **Script** · [`01_basics.py` (decorators)](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/09_decorators/01_basics.py) · Run it, then remove `@wraps(func)` and print `greet.__name__` again to see the difference.
- [ ] **Script** · [`02_logging_decorator.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/09_decorators/02_logging_decorator.py) · Turn it into a `timing` decorator that prints how long the wrapped function took using `time.perf_counter()`, and make sure it returns the original result.
- [ ] **Script** · [`03_auth_decorator.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/09_decorators/03_auth_decorator.py) · Change it to raise `PermissionError` instead of returning `None`, and explain why silent `None` returns can hide bugs.
- [ ] Write a `retry(times=3)` decorator (a decorator that takes arguments) that retries a function when it raises a chosen exception, and re-raises after the last attempt.
- [ ] Add type hints to three functions you already wrote: parameters and return types using `list[str]`, `dict[str, int]` and `str | None`. Run `python -m py_compile` to confirm they are valid.
- [ ] Write a function that takes a `Callable[[int], int]` and applies it to each item of a list.
- [ ] Define a `TypedDict` for a config (`host: str`, `port: int`) and a small `Protocol` with a `read() -> str` method; write two classes that satisfy it without inheriting from it.
- [ ] **Explain the bug** · A decorator that forgets to return the result:

```python
from functools import wraps

def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print("calling", func.__name__)
        func(*args, **kwargs)
    return wrapper

@log_call
def add(a, b):
    return a + b

print(add(2, 3))
```

  Predict the output, explain why it is `None`, and fix the wrapper so it returns `func(*args, **kwargs)`.

**Key industrial pitfalls**

- Always use `@functools.wraps` so the wrapped function keeps its name, docstring and type hints.
- Always return the wrapped function's result (and re-raise or handle its exceptions deliberately).
- Type hints are not enforced at runtime; use them for readability, editor help and static checkers such as mypy or pyright.
- Use `X | None` on Python 3.10+; `Optional[X]` is the older equivalent.

<details><summary>Interview Q&A: What is a decorator?</summary>

A decorator is a callable that takes a function and returns a new function, usually a wrapper that adds behaviour before or after the original call. `@deco` above `def f` means `f = deco(f)`. Common uses are logging, timing, caching, retries and access checks.

</details>

<details><summary>Interview Q&A: Why use <code>functools.wraps</code>?</summary>

Without it, the wrapper replaces the original function's `__name__`, `__doc__` and other metadata, which breaks debugging, documentation tools and some frameworks that inspect function names. `@wraps(func)` copies that metadata onto the wrapper.

</details>

<details><summary>Interview Q&A: Are type hints enforced in Python?</summary>

No. Python stores them (in `__annotations__`) but does not check them at runtime. They help readers, editors and static type checkers such as mypy or pyright, and libraries such as Pydantic and FastAPI use them for validation.

</details>

## Stage C7: Threading basics

**What to learn:** Start threads with `threading.Thread`, understand daemon vs non-daemon threads and `join()`, get an intuition for the GIL, and recognise and fix race conditions and deadlocks with locks and lock ordering.

**Docs:** [`threading`](https://docs.python.org/3/library/threading.html) · [GIL (glossary)](https://docs.python.org/3/glossary.html#term-global-interpreter-lock)

**Parallel pairing:** basics Stages 8–9 (hashing and frequency counting; basic arrays and lists). Review Stage 13.

**Scripts:** [`07_daemon.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/07_daemon.py) to [`10_deadlock.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/10_deadlock.py), plus [`12_threads_concurrency/`](https://github.com/yash9614/Nrish_Karik_SataDience/tree/main/DSA-Python/python-udemy-main/12_threads_concurrency).

- [ ] **Script** · [`07_daemon.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/07_daemon.py) and [`08_non_daemon.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/08_non_daemon.py) · Run both and explain why the daemon version exits immediately while the non-daemon version keeps running (stop it with Ctrl+C).
- [ ] Start three threads that each `time.sleep()` for a different time and print when done. Call `join()` on each and print "all done" only after they finish. Then pass arguments with `args=(...)`.
- [ ] **Script** · [`09_race_condition.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/09_race_condition.py) · Run it several times and record the printed stock. Explain why it is often less than 200000.
- [ ] **Fix the race condition** · Protect `chai_stock += 1` in `09_race_condition.py` with a `threading.Lock` (use `with lock:`) and confirm the result is always 200000. Then try `RLock` and explain when a re-entrant lock is needed.
- [ ] **Script** · [`10_deadlock.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/10_deadlock.py) · Run it and observe whether it hangs. Note that it may sometimes finish if one thread completes before the other starts, which is why deadlocks are intermittent.
- [ ] **Fix the deadlock via lock ordering** · Make `task2()` acquire `lock_a` before `lock_b`, the same order as `task1()`, and confirm the program always finishes. Add `t1.join(); t2.join()` at the end.
- [ ] Compare CPU-bound work in threads vs processes by reading [`03_gil_threading.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/12_threads_concurrency/03_gil_threading.py) and [`04_gil_multiprocessing.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/12_threads_concurrency/04_gil_multiprocessing.py). Explain why threads help I/O-bound work but not CPU-bound Python code under the GIL.
- [ ] **Explain the bug** · Calling the target instead of passing it, and forgetting to join:

```python
import threading
import time

def work(name):
    time.sleep(0.2)
    print("done", name)

t = threading.Thread(target=work("A"))
t.start()
print("main finished")
```

  Explain why `work("A")` runs in the main thread before `Thread` is created (and why `target` receives `None`), and why "main finished" can print before "done A". Fix it with `target=work, args=("A",)` and `t.join()`.

**Key industrial pitfalls**

- Any read-modify-write on shared state from several threads needs a lock.
- Always acquire multiple locks in the same global order to avoid deadlocks; keep locked sections short.
- Daemon threads are killed abruptly at interpreter exit; do not use them for work that must finish or flush data.
- The GIL means only one thread executes Python bytecode at a time in standard CPython; threads still overlap while waiting on I/O.

<details><summary>Interview Q&A: What is the GIL, and what does it mean for threads?</summary>

The Global Interpreter Lock lets only one thread execute Python bytecode at a time in standard CPython. So threads do not speed up CPU-bound Python code; use multiprocessing for that. Threads still help I/O-bound work, because a thread waiting on I/O releases the GIL and others can run. Free-threaded (no-GIL) builds exist as an optional build in recent CPython versions.

</details>

<details><summary>Interview Q&A: What is the difference between a daemon and a non-daemon thread?</summary>

The program exits when only daemon threads remain; daemon threads are stopped abruptly. Non-daemon threads keep the program alive until they finish. Use daemon threads for background monitoring that can be dropped, and non-daemon threads (with `join()`) for work that must complete.

</details>

<details><summary>Interview Q&A: What is a deadlock and how do you prevent it?</summary>

A deadlock happens when two or more threads each hold a lock the other needs, so none can proceed. Prevent it by acquiring locks in a fixed global order, holding as few locks as possible, using timeouts (`lock.acquire(timeout=...)`), or redesigning to avoid nested locks.

</details>

## Stage C8: Asyncio basics

**What to learn:** Write coroutines with `async`/`await`, understand the event loop, run coroutines concurrently with `asyncio.gather` and `asyncio.TaskGroup`, add timeouts, and fetch many URLs concurrently.

**Docs:** [`asyncio`](https://docs.python.org/3/library/asyncio.html) · [Coroutines and tasks](https://docs.python.org/3/library/asyncio-task.html) · [Developing with asyncio](https://docs.python.org/3/library/asyncio-dev.html)

**Parallel pairing:** basics Stage 9 (basic arrays and lists). Review Stage 14.

**Scripts:** [`01_async_one.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/01_async_one.py) to [`03_async_three.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/03_async_three.py).

- [ ] **Script** · [`01_async_one.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/01_async_one.py) · Write a single coroutine that prints, sleeps with `await asyncio.sleep(2)`, and prints again. Run it with `asyncio.run()`. Then call the coroutine without `await` or `asyncio.run()` and explain the "coroutine was never awaited" warning.
- [ ] **Script** · [`02_async_two.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/02_async_two.py) · Run three coroutines concurrently with `asyncio.gather` and time the whole run; confirm it takes about 3 seconds, not 9. Then `await` them one after another and compare.
- [ ] **Script** · [`03_async_three.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/03_async_three.py) · Fetch multiple URLs concurrently with `aiohttp` (or `httpx.AsyncClient`). Collect the status codes as results from `gather`.
- [ ] Rewrite the `gather` example with `async with asyncio.TaskGroup() as tg:` and `tg.create_task(...)` (Python 3.11+), and explain how errors are reported differently.
- [ ] Add a timeout with `async with asyncio.timeout(1):` around a coroutine that sleeps for 3 seconds, and catch `TimeoutError`.
- [ ] **Explain the bug** · `time.sleep` inside an async function blocks the event loop:

```python
import asyncio
import time

async def brew(name):
    print("start", name)
    time.sleep(1)
    print("end", name)

async def main():
    await asyncio.gather(brew("masala"), brew("ginger"), brew("green"))

asyncio.run(main())
```

  Time the run, explain why it takes about 3 seconds instead of 1, and fix it by replacing `time.sleep(1)` with `await asyncio.sleep(1)`.
- [ ] **Explain the bug** · Using a blocking HTTP library inside async code: call `requests.get` (or `urllib`) inside an `async def` that is gathered with others, observe that the requests run one after another, and explain why an async client is needed (or see Stage C9 for offloading).

**Key industrial pitfalls**

- Any blocking call (`time.sleep`, `requests`, heavy CPU loops, synchronous DB drivers) inside a coroutine stalls every other task on the loop.
- Keep references to tasks created with `asyncio.create_task`; otherwise they can be garbage-collected before finishing.
- `gather` returns results in the order of the awaitables, not completion order.
- Always set timeouts on network calls.

<details><summary>Interview Q&A: How does asyncio achieve concurrency with a single thread?</summary>

Asyncio runs an event loop on one thread. A coroutine runs until it hits an `await` on something that is not ready, such as I/O or `asyncio.sleep`; it then yields control, and the loop runs another ready task. When the awaited operation completes, the coroutine resumes. Concurrency comes from switching at await points, not from parallel execution.

</details>

<details><summary>Interview Q&A: Why does <code>time.sleep</code> block the event loop but <code>await asyncio.sleep</code> does not?</summary>

`time.sleep` is a blocking call: it holds the thread, so the event loop cannot switch to other tasks. `await asyncio.sleep` schedules a wake-up and yields control back to the loop, which can run other coroutines meanwhile.

</details>

<details><summary>Interview Q&A: <code>asyncio.gather</code> vs <code>TaskGroup</code>?</summary>

Both run awaitables concurrently. `gather` returns a list of results and by default propagates the first exception while other tasks keep running. `TaskGroup` (3.11+) is a context manager: if one task fails, the others are cancelled, and errors are raised together as an `ExceptionGroup`. `TaskGroup` is generally preferred for new code.

</details>

## Stage C9: Async plus blocking work

**What to learn:** Keep the event loop responsive by offloading blocking I/O to threads with `asyncio.to_thread` or `loop.run_in_executor(..., ThreadPoolExecutor)`, and CPU-bound work to processes with `ProcessPoolExecutor`.

**Docs:** [Running in threads (`asyncio.to_thread`)](https://docs.python.org/3/library/asyncio-task.html#asyncio.to_thread) · [Running in executor](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.loop.run_in_executor) · [`concurrent.futures`](https://docs.python.org/3/library/concurrent.futures.html)

**Parallel pairing:** basics Stage 10 (easy, simple DSA). Review Stage 15.

**Scripts:** [`04_thread_async.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/04_thread_async.py) and [`05_process_async.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/05_process_async.py).

- [ ] **Script** · [`04_thread_async.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/04_thread_async.py) · Offload the blocking `check_stock` function with `loop.run_in_executor(pool, check_stock, "Masala chai")`, and run a second coroutine alongside it to show the loop stays responsive.
- [ ] Rewrite the same example with `await asyncio.to_thread(check_stock, "Masala chai")` and compare the two versions.
- [ ] **Script** · [`05_process_async.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/05_process_async.py) · Run the CPU-bound `encrypt` function in a `ProcessPoolExecutor`. Explain why `if __name__ == "__main__":` is required when starting processes.
- [ ] Offload several blocking calls at once: `await asyncio.gather(*(asyncio.to_thread(check_stock, item) for item in items))`, and time it against sequential calls.
- [ ] **Fix** · Take the blocking `requests.get` example from Stage C8 and make it non-blocking for the loop by wrapping it in `asyncio.to_thread`. Confirm other coroutines keep running.
- [ ] **Explain the bug** · Passing a coroutine or calling the blocking function directly:

```python
import asyncio
import time

def slow_read():
    time.sleep(1)
    return "data"

async def main():
    result = slow_read()
    print(result)
    result = await asyncio.to_thread(slow_read)
    print(result)

asyncio.run(main())
```

  Explain why the first call blocks the loop even though it sits inside `async def`, and why `asyncio.to_thread` needs the function itself (not `slow_read()`). Also note that arguments passed to a process pool must be picklable.

**Key industrial pitfalls**

- Use threads for blocking I/O (legacy clients, file reads), processes for CPU-bound Python work.
- Process pools copy data between processes; large arguments and results are expensive, and lambdas or nested functions cannot be pickled.
- Thread pools have limited workers; unbounded submission can queue up and exhaust memory.

<details><summary>Interview Q&A: When do you use <code>asyncio.to_thread</code>?</summary>

When async code must call a blocking, synchronous function, such as a legacy HTTP client, a blocking database driver or file I/O. `to_thread` runs it in a worker thread and returns an awaitable, so the event loop can keep running other tasks.

</details>

<details><summary>Interview Q&A: Thread pool or process pool for CPU-bound work?</summary>

Process pool. Threads share the GIL, so CPU-bound Python code in threads does not run in parallel. Processes have separate interpreters and can use multiple cores. Threads are the right choice for blocking I/O.

</details>

## Stage C10: Mixing threads, processes and async

**What to learn:** Run a background daemon worker thread alongside an async main loop, hand data safely between threads and the loop, and choose between threads, processes and asyncio.

**Docs:** [`threading`](https://docs.python.org/3/library/threading.html) · [`queue.Queue`](https://docs.python.org/3/library/queue.html) · [`loop.call_soon_threadsafe`](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.loop.call_soon_threadsafe) · [`multiprocessing`](https://docs.python.org/3/library/multiprocessing.html)

**Parallel pairing:** basics Stage 10 (easy, simple DSA). Review Stage 16.

**Scripts:** [`06_bgworker.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/06_bgworker.py).

- [ ] **Script** · [`06_bgworker.py`](https://github.com/yash9614/Nrish_Karik_SataDience/blob/main/DSA-Python/python-udemy-main/13_async_python/06_bgworker.py) · Run the background daemon worker thread alongside `asyncio.run(fetch_orders())`. Explain why the program exits after about 3 seconds even though the worker loops forever.
- [ ] Make the worker stop cleanly: pass a `threading.Event`, have the worker check `stop.is_set()`, and set it from the main code before exit.
- [ ] Thread-safe handoff with `queue.Queue`: a worker thread puts results into the queue, and an async coroutine reads them with `await asyncio.to_thread(q.get)`.
- [ ] Thread-safe handoff with the loop: from a worker thread, call `loop.call_soon_threadsafe(queue.put_nowait, item)` on an `asyncio.Queue`, and consume it in a coroutine.
- [ ] Fill in the decision matrix below from memory, then check it.
- [ ] **Explain the bug** · Touching asyncio objects directly from another thread:

```python
import asyncio
import threading

async def main():
    q = asyncio.Queue()
    loop = asyncio.get_running_loop()

    def worker():
        loop.call_soon_threadsafe(q.put_nowait, "from thread")

    threading.Thread(target=worker).start()
    print(await q.get())

asyncio.run(main())
```

  The code above is the fixed version. First write the buggy version that calls `q.put_nowait("from thread")` directly inside `worker`, and explain why `asyncio.Queue` is not thread-safe and why `call_soon_threadsafe` (or a `queue.Queue`) is the correct handoff. Also explain why a daemon worker can lose data if the program exits mid-write.

**When to use Threads vs. Processes vs. Asyncio**

| Situation | Best choice | Why |
| --- | --- | --- |
| Many concurrent network calls (APIs, web scraping, async DB drivers) | Asyncio | Thousands of connections on one thread, low overhead, needs async libraries |
| A few blocking I/O calls with synchronous libraries | Threads (`ThreadPoolExecutor`, `asyncio.to_thread`) | Simple, works with any blocking library |
| CPU-bound Python work (parsing, compression, numeric loops) | Processes (`ProcessPoolExecutor`, `multiprocessing`) | Bypasses the GIL and uses multiple cores |
| Background monitoring or periodic logging next to a main program | Daemon thread | Runs independently; stops when the program exits |
| Mixing blocking libraries into an async app | Asyncio + `asyncio.to_thread` / executor | Keeps the event loop responsive |
| CPU-heavy step inside an async service | Asyncio + `ProcessPoolExecutor` | Offloads CPU work without blocking the loop |
| Handing results from a thread to async code | `queue.Queue` or `loop.call_soon_threadsafe` | Asyncio objects are not thread-safe |

**Key industrial pitfalls**

- Never call asyncio APIs from another thread except through `call_soon_threadsafe` or `asyncio.run_coroutine_threadsafe`.
- Daemon threads are not joined at exit; signal them to stop and join non-daemon workers when data must be saved.
- Mixing models is fine, but keep each boundary explicit and small.

<details><summary>Interview Q&A: Threads vs processes vs asyncio: how do you choose?</summary>

Use asyncio for many concurrent I/O operations when async libraries exist. Use threads for blocking I/O with synchronous libraries or a small number of concurrent tasks. Use processes for CPU-bound work that needs multiple cores. They can be combined: an async service can offload blocking calls to threads and CPU work to processes.

</details>

<details><summary>Interview Q&A: How do you safely pass data from a thread to an asyncio coroutine?</summary>

Asyncio objects such as `asyncio.Queue` are not thread-safe. From another thread, schedule the operation on the loop with `loop.call_soon_threadsafe(...)`, or use `asyncio.run_coroutine_threadsafe` for coroutines. Alternatively, use the thread-safe `queue.Queue` and read it from async code via `asyncio.to_thread(q.get)`.

</details>

## Stage C11: Mini-projects

**What to learn:** Combine several core stages into small, complete programs with input validation, error handling, files and a clean structure. Each project should fit in one or two files.

**Docs:** [`argparse`](https://docs.python.org/3/library/argparse.html) · [`pathlib`](https://docs.python.org/3/library/pathlib.html) · [`logging`](https://docs.python.org/3/library/logging.html) · [`json`](https://docs.python.org/3/library/json.html)

**Parallel pairing:** after basics Stage 10, or alongside C8–C10. Review gap: writing small programs.

- [ ] **Mini-project 1: Robust CLI calculator / expense tracker** (C1, C2, C4, C6) · Build a command-line expense tracker. Accept commands such as `add`, `list` and `total`. Validate amounts and raise a custom `InvalidAmountError` for bad input. Persist expenses to a JSON file with `with` and `pathlib`, and reload them on start. Model an expense as a `@dataclass`. Handle a missing or corrupt JSON file gracefully. Optional: add type hints.
- [ ] **Mini-project 2: Safe batch file renamer / organizer** (C2, C5) · Organize files in a folder into subfolders by extension using `pathlib`. Add a `--dry-run` flag with `argparse` that only prints planned moves, never overwrite an existing file (add a numeric suffix instead), and log every action with `logging`. Test on a copy of a folder first.
- [ ] **Mini-project 3: Streaming log analyzer / word-frequency counter** (C3, C5) · Read a large text or log file lazily with a generator that yields lines, parse each line, and count words or log levels with `Counter`. Print the top N with `most_common(N)`, and group entries by level with `defaultdict(list)`. Skip malformed lines with `try`/`except` and count how many were skipped. Compare memory with a version that reads the whole file into a list.
- [ ] **Mini-project 4: Concurrent URL health checker / async fetcher** (C6, C8, C9) · Check a list of URLs concurrently with `aiohttp` or `httpx.AsyncClient` and `asyncio.gather(..., return_exceptions=True)`. Limit concurrency with `asyncio.Semaphore(5)`, set a timeout per request, and add a retry decorator with backoff for transient failures. Print a summary table of URL, status and response time, and write results to CSV or JSON.

**Done when:** each project runs from the command line, handles bad input without a traceback, and you can explain each design choice in a minute.

## Production and interview readiness checklist

**Clean code habits**

- [ ] Use `with` for every file, lock, and client session.
- [ ] Catch specific exceptions, and log errors with context instead of swallowing them.
- [ ] Put runnable demo code under `if __name__ == "__main__":`.
- [ ] Add type hints to public functions and run a syntax check with `python -m py_compile`.
- [ ] Use `logging` instead of `print` in anything that runs as a service or scheduled job.
- [ ] Keep functions small, name things clearly, and format with a standard formatter.

**Common Python interview traps**

- [ ] **Mutable default arguments** · Explain why `def add(item, items=[])` keeps items between calls, and fix it with `items=None` and `items = [] if items is None else items`.
  <details><summary>Answer</summary>

  Default values are evaluated once, when the function is defined, so the same list object is reused on every call. Use `None` as the default and create a new list inside the function.

  </details>
- [ ] **Late binding in closures** · Predict the output of `funcs = [lambda: i for i in range(3)]` followed by `[f() for f in funcs]`, and fix it with a default argument `lambda i=i: i`.
  <details><summary>Answer</summary>

  It prints `[2, 2, 2]`. The lambdas look up `i` when they are called, and by then the loop has finished with `i == 2`. Binding the current value as a default argument captures it at creation time.

  </details>
- [ ] **Shallow vs deep copy** · Show that `b = a.copy()` on a list of lists still shares the inner lists, and fix it with `copy.deepcopy(a)`.
  <details><summary>Answer</summary>

  A shallow copy creates a new outer container but reuses references to the inner objects, so changing an inner list is visible in both. `copy.deepcopy` recursively copies nested objects.

  </details>
- [ ] **`is` vs `==`** · Explain why `a == b` can be true while `a is b` is false for two equal lists, and why `is` is used for `None`.
  <details><summary>Answer</summary>

  `==` compares values, while `is` checks identity (the same object). Two equal lists are different objects. `None` is a singleton, so `x is None` is the correct and conventional check.

  </details>
- [ ] **GIL myths** · Explain why "Python threads are useless" is wrong, and when threads do help.
  <details><summary>Answer</summary>

  The GIL prevents parallel execution of Python bytecode in threads, so CPU-bound work does not speed up. Threads still overlap while waiting on I/O, so they help I/O-bound programs. For CPU-bound parallelism, use processes.

  </details>
- [ ] **Lists vs tuples vs sets vs dicts** · Give one everyday use for each and state which are mutable and which can be dict keys.
  <details><summary>Answer</summary>

  Lists are ordered and mutable (a sequence of records). Tuples are ordered and immutable, and can be dict keys if their contents are hashable (coordinates). Sets are unordered collections of unique hashable items (deduplication, membership tests). Dicts map hashable keys to values (lookups, counting).

  </details>
