# Principles

Table of Contents:

- [Principles](#principles)
  - [Unix](#unix)
  - [Zen](#zen)
  - [SOLID](#solid)
  - [Additional Principles](#additional-principles)
    - [DRY (Don't Repeat Yourself)](#dry-dont-repeat-yourself)
    - [KISS (Keep It Simple Stupid)](#kiss-keep-it-simple-stupid)
  - [Twelve-Factor App](#twelve-factor-app)

## UNIX

The following [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy) are very applicable here:

```text
- Write programs that do one thing and do it well.
- Write programs to work together.
- Write programs to handle text streams, because that is a universal interface.
```

## Zen

The following 18 [Python design principles](https://peps.python.org/pep-0020/#the-zen-of-python) are very applicable here:

```text
 1. Beautiful is better than ugly.
 2. Explicit is better than implicit.
 3. Simple is better than complex.
 4. Complex is better than complicated.
 5. Flat is better than nested.
 6. Sparse is better than dense.
 7. Readability counts.
 8. Special cases aren't special enough to break the rules.
 9. Although practicality beats purity.
10. Errors should never pass silently.
11. Unless explicitly silenced.
12. In the face of ambiguity, refuse the temptation to guess.
13. There should be one-- and preferably only one --obvious way to do it.
14. Although that way may not be obvious at first unless you're Dutch.
15. Now is better than never.
16. Although never is often better than *right* now.
17. If the implementation is hard to explain, it's a bad idea.
18. If the implementation is easy to explain, it may be a good idea.
```

## SOLID

SOLID acronym stands for:

* [**S**ingle Responsibility Principle (SRP)](https://en.wikipedia.org/wiki/Single-responsibility_principle)
* [**O**pen Closed Principle (OCP)](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)
* [**L**iskov Substitution Principle (LSP)](https://en.wikipedia.org/wiki/Liskov_substitution_principle)
* [**I**nterface Segregation Principle (ISP)](https://en.wikipedia.org/wiki/Interface_segregation_principle)
* [**D**ependency Inversion Principle (DIP)](https://en.wikipedia.org/wiki/Dependency_inversion_principle)

More info: [educative.io](https://www.educative.io/answers/what-are-the-solid-principles-in-java)

## Additional Principles

![image](https://user-images.githubusercontent.com/627874/202248616-89466ea8-528f-42f5-a867-d7cc295cd76f.png)

### DRY (Don't Repeat Yourself)

[DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) is a basic principle of software development aimed at reducing repetition of information. The DRY principle is stated as, “Every piece of knowledge or logic must have a single, unambiguous representation within a system.”

Divide your code and logic into smaller reusable units and use that code by calling it where you want. Don’t write lengthy methods, but divide logic and try to use the existing piece in your method.

### KISS (Keep It Simple Stupid)

[KISS](https://en.wikipedia.org/wiki/KISS_principle) is a design principle which states that designs and/or systems should be as simple as possible. Wherever possible, complexity should be avoided in a system — as simplicity guarantees the greatest levels of user acceptance and interaction.

Each method should only solve one small problem (the **S** from **SOLID**), not many use cases. If you have a lot of conditions in the method, break these out into smaller methods. It will not only be easier to read and maintain, but it can help find bugs a lot faster.

## Twelve-Factor App

The [twelve-factor app](https://12factor.net/) is a methodology for building and deploying modern, scalable, and maintainable software applications. It provides a solid guideline for building modern applications that can run on numerous environments without breaking or losing performance.

1. [Codebase](https://12factor.net/codebase)
2. [Dependencies](https://12factor.net/dependencies)
3. [Config](https://12factor.net/config)
4. [Backing Services](https://12factor.net/backing-services)
5. [Build, Release, Run](https://12factor.net/build-release-run)
6. [Processes](https://12factor.net/processes)
7. [Port Binding](https://12factor.net/port-binding)
8. [Concurrency](https://12factor.net/concurrency)
9. [Disposability](https://12factor.net/disposability)
10. [Dev/Prod Parity](https://12factor.net/dev-prod-parity)
11. [Logs](https://12factor.net/logs)
12. [Admin Processes](https://12factor.net/admin-processes)
