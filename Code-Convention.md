# Code Convention

Table of Contents:

- [Code Convention](#code-convention)
  - [Overview](#overview)
  - [Indentation](#indentation)
  - [Line Length](#line-length)
  - [Newline at End of File](#newline-at-end-of-file)
  - [Coding Style](#coding-style)
  - [CSS Units](#css-units)
  - [Image](#image)
  - [enum vs string](#enum-vs-string)
  - [comments](#comments)

## Overview

Coding conventions/guidelines are [a set of guidelines](https://en.wikipedia.org/wiki/Coding_conventions) for a specific programming language that recommend programming style, practices, and methods for each aspect of a program written in that language. These conventions usually cover file organization, indentation, comments, declarations, statements, white space, naming conventions, programming practices, programming principles, programming rules of thumb, architectural best practices, etc. These are guidelines for software structural quality. Software programmers are highly recommended (in most cases, enforced) to follow these guidelines to **help improve the readability** of their source code and **make software maintenance easier**.

> [!WARNING]
> Offenders and rule breakers will get slapped.
>
> ![cat-slap](https://github.com/user-attachments/assets/df48a85f-faec-452b-8b04-8ba83960e957)

## Indentation

We use [spaces](https://hoffa.medium.com/400-000-github-repositories-1-billion-files-14-terabytes-of-code-spaces-or-tabs-7cfe0b5dd7fd#.fswbmzt2l), not [tabs](https://youtu.be/oRva7UxGQDw?si=m3DWX6CnjK61A2ac).

Regarding whitespace, follow the approach below (ordered by priority):

1. For **whitespace insensitive languages** (e.g. Java, Kotlin, C#, C++, XML, HTML), spaces should be set to **2**.
    1. 2 spaces allow for more to fit in a single line.
    2. Modern text editors and IDEs (such as [VSCode Bracket Pair Colorization](https://code.visualstudio.com/blogs/2021/09/29/bracket-pair-colorization) feature) have solved this code scope readability issue.
2. For **whitespace sensitive languages** (e.g. Python), spaces should be set to **4**.
    1. Readability is the primary concern.
3. Follow language's guideline/specification on the recommended number of whitespace.

Notable exceptions include:

- [YAML](https://yaml.org/spec/1.2.2/#61-indentation-spaces)'s spec recommends **2** spaces (directive #3), but is a **whitespace sensitive** language (directive #2).

## Line Length

We use **100 characters** as the standard line length (hard wrap),
as it provides the best balance of:

- Maximizing code per line.
- Maximizing readability on laptops and other smaller screens.
- Reducing code complexity per line.
- Reducing arbitrary line breaks.
- Enough space for side-by-side editor/comparison.
- Enough space for navigation views in IDE.

Other Examples:

- 80 characters:
  - Standard/traditional line length set by [IBM punch cards](https://softwareengineering.stackexchange.com/questions/148677/why-is-80-characters-the-standard-limit-for-code-width).
  - Proponents of this tradition include [Google](https://google.github.io/styleguide/cppguide.html#Line_Length) and [Python](https://peps.python.org/pep-0008/#maximum-line-length).
- 120 characters (or more):
  - Support for modern widescreen monitors.
  - Prevents comfortable side-by-side view on 14"/16" laptop screens.

## Newline at End of File

Mostly due to [historical reasons](https://thoughtbot.com/blog/no-newline-at-end-of-file), every text file (including JavaScript source files) should end with a `\n` or "newline" character.

## Coding Style

> to err is human

Since human makes mistakes, we use tools to enforce coding style consistency. The enforced coding rules are in:

| File                                                                                              | Documentation                                                                                                                                                  |
|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [.editorconfig](https://github.com/vonix-id/styleguide/blob/main/.editorconfig)                   | [Defining coding styles for the text editor.](https://editorconfig.org/)                                                                                       |
| [.gitattributes](https://github.com/vonix-id/styleguide/blob/main/.gitattributes)                 | [Files and paths attributes used by Git.](https://git-scm.com/docs/gitattributes)                                                                              |
| [.gitignore](https://github.com/vonix-id/styleguide/blob/main/.gitignore)                         | [Specify untracked files to ignore by Git.](https://git-scm.com/docs/gitignore)                                                                                |
| [.markdownlint.json](https://github.com/vonix-id/styleguide/blob/main/.markdownlint.json)         | [A Node.js style checker and lint tool for Markdown/CommonMark files.](https://github.com/DavidAnson/markdownlint)                                             |
| [.prettierrc](https://github.com/vonix-id/styleguide/blob/main/.prettierrc)                       | [Opinionated code formatter.](https://prettier.io/docs/en/configuration.html)                                                                                  |
| [checkstyle.xml](https://github.com/vonix-id/styleguide/blob/main/checkstyle.xml)                 | [Checkstyle is a development tool to help programmers write Java code that adheres to a coding standard.](https://checkstyle.sourceforge.io/)                  |
| [detect-config.yml](https://github.com/vonix-id/styleguide/blob/main/detekt-config.yml)           | [A static code analyzer for Kotlin](https://detekt.dev)                                                                                                        |
| [intellij_codestyle.xml](https://github.com/vonix-id/styleguide/blob/main/intellij_codestyle.xml) | [IntelliJ importable code style scheme.](https://www.jetbrains.com/help/idea/configuring-code-style.html)                                                      |
| [tsconfig.json](https://github.com/vonix-id/styleguide/blob/main/tsconfig.json)                   | [The file specifies the root files and the compiler options required to compile the project.](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) |

## CSS Units

- We strongly prefer the responsive/relative `rem` unit over the fixed `px` units.
- To make calculating sizing easier, define the default base style so that `1rem` is equal to `10px` (instead of `16px`).

## Image

When possible, always use:
* [WEBP](https://en.wikipedia.org/wiki/WebP) for pixel-based image formats.
* [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) for vector-based image formats.

## enum vs string

- If your set of parameters is limited and known at compile time, use [enum](https://en.wikipedia.org/wiki/Enumerated_type). (e.g. sex, types, etc.)
- If your set of parameters is open and unknown at compile time, use strings. (e.g. name, address, identifiers)

## comments

- [Comments are not Version Control](https://coding.abel.nu/2012/07/comments-are-not-version-control/)
