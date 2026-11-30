# Python · Revision Notes

> Python is my main language. Goal: know it deeply, from the basics up, and be able to explain every concept in simple words, not just use it.

**Started:** Nov 30, 2026

## How I take notes

Each topic gets its own file with the same four parts:

1. **In simple words:** what it is, explained like I'm telling a friend
2. **Example:** a small piece of code I ran myself
3. **Common mistakes:** what trips people up
4. **Interview questions:** questions I should be able to answer without looking

## 📋 Roadmap

✅ done · 🟡 in progress · ⏳ not started

### Level 1: Basics (must be solid)

| # | Topic | Notes | Status |
|---|---|---|---|
| 1 | How Python runs code (interpreter, bytecode, `python file.py` vs REPL) | | ⏳ |
| 2 | Variables, names and objects (everything is an object, `id()`, `is` vs `==`) | | ⏳ |
| 3 | Data types: int, float, str, bool, None | | ⏳ |
| 4 | Mutable vs immutable (why a list changes and a string doesn't) | | ⏳ |
| 5 | Lists, tuples, sets, dicts (when to use which, Big-O of each) | | ⏳ |
| 6 | Strings (slicing, f-strings, common methods) | | ⏳ |
| 7 | Conditions and loops (`for`, `while`, `break`, `continue`, `else` on loops) | | ⏳ |
| 8 | Functions (args, `*args`, `**kwargs`, defaults, the mutable-default trap) | | ⏳ |
| 9 | Scope (LEGB rule, `global`, `nonlocal`) | | ⏳ |
| 10 | Comprehensions (list, dict, set) | | ⏳ |
| 11 | Errors and exceptions (`try/except/else/finally`, raising your own) | | ⏳ |
| 12 | Files and `with` (reading/writing files, JSON, CSV) | | ⏳ |
| 13 | Modules, packages, imports, `if __name__ == "__main__"` | | ⏳ |

### Level 2: Intermediate (asked in every Python interview)

| # | Topic | Notes | Status |
|---|---|---|---|
| 14 | Classes and objects (`__init__`, `self`, instance vs class attributes) | | ⏳ |
| 15 | Inheritance, `super()`, composition vs inheritance | | ⏳ |
| 16 | Dunder methods (`__str__`, `__repr__`, `__eq__`, `__len__`) | | ⏳ |
| 17 | `@property`, `@staticmethod`, `@classmethod` | | ⏳ |
| 18 | Dataclasses | | ⏳ |
| 19 | Iterators and generators (`yield`, why they save memory) | | ⏳ |
| 20 | Decorators (how they work, writing one with arguments) | | ⏳ |
| 21 | Context managers (writing your own `with`) | | ⏳ |
| 22 | Lambda, `map`, `filter`, `sorted(key=...)` | | ⏳ |
| 23 | `collections` (Counter, defaultdict, deque) and `itertools` | | ⏳ |
| 24 | Shallow vs deep copy | | ⏳ |

### Level 3: Advanced (what AI engineering roles test)

| # | Topic | Notes | Status |
|---|---|---|---|
| 25 | Type hints (`list[str]`, `Optional`, `TypedDict`, `Protocol`) | | ⏳ |
| 26 | Pydantic (models, validation, structured LLM outputs) | [freeCodeCamp notes](../Agentic-AI-Complete-Course-freeCodeCamp/pydantic.md) | 🟡 |
| 27 | Async: `async`/`await`, event loop, `asyncio.gather`, semaphores | [freeCodeCamp notes](../Agentic-AI-Complete-Course-freeCodeCamp/async-programming.md) | 🟡 |
| 28 | Threads vs processes vs async, and the GIL | | ⏳ |
| 29 | Memory and garbage collection (reference counting) | | ⏳ |
| 30 | Testing with pytest (fixtures, mocking an API call) | | ⏳ |
| 31 | Logging (not `print`) | | ⏳ |
| 32 | Virtual envs and packaging (`venv`, `uv`, `pip`, `pyproject.toml`) | | ⏳ |
| 33 | Calling APIs (`requests`/`httpx`, retries, timeouts) | | ⏳ |
| 34 | FastAPI basics (routes, request models, async endpoints) | | ⏳ |

## Interview questions I must answer cold

- What's the difference between a list and a tuple? When would you use each?
- Why is `def f(x=[])` a bug?
- What does `is` check vs `==`?
- What is a generator and why use one?
- How does a decorator work under the hood?
- What is the GIL? When do you use threads, processes or async?
- How would you call an LLM API 100 times without waiting for each one?
