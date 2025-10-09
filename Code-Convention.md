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
    - [Rule 1: Comments are not Version Control](#rule-1-comments-are-not-version-control)
    - [Rule 2: Comments should not duplicate the code](#rule-2-comments-should-not-duplicate-the-code)
    - [Rule 3: Good comments do not excuse unclear code](#rule-3-good-comments-do-not-excuse-unclear-code)
    - [Rule 4: If you can't write a clear comment, there may be a problem with the code](#rule-4-if-you-cant-write-a-clear-comment-there-may-be-a-problem-with-the-code)
    - [Rule 5: Comments should dispel confusion, not cause it](#rule-5-comments-should-dispel-confusion-not-cause-it)
    - [Rule 6: Explain unidiomatic code in comments](#rule-6-explain-unidiomatic-code-in-comments)
    - [Rule 7: Provide links to the original source of copied code](#rule-7-provide-links-to-the-original-source-of-copied-code)
    - [Rule 8: Include links to external references where they will be most helpful](#rule-8-include-links-to-external-references-where-they-will-be-most-helpful)
    - [Rule 9: Add comments when fixing bugs](#rule-9-add-comments-when-fixing-bugs)
  - [Kotlin Utility classes vs. Extension functions](#kotlin-utility-classes-vs-extension-functions)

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

| File                                                                                                  | Documentation                                                                                                                                                  |
|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [.editorconfig](https://github.com/samuelkripto/styleguide/blob/main/.editorconfig)                   | [Defining coding styles for the text editor.](https://editorconfig.org/)                                                                                       |
| [.gitattributes](https://github.com/samuelkripto/styleguide/blob/main/.gitattributes)                 | [Files and paths attributes used by Git.](https://git-scm.com/docs/gitattributes)                                                                              |
| [.gitignore](https://github.com/samuelkripto/styleguide/blob/main/.gitignore)                         | [Specify untracked files to ignore by Git.](https://git-scm.com/docs/gitignore)                                                                                |
| [.markdownlint.json](https://github.com/samuelkripto/styleguide/blob/main/.markdownlint.json)         | [A Node.js style checker and lint tool for Markdown/CommonMark files.](https://github.com/DavidAnson/markdownlint)                                             |
| [.prettierrc](https://github.com/samuelkripto/styleguide/blob/main/.prettierrc)                       | [Opinionated code formatter.](https://prettier.io/docs/en/configuration.html)                                                                                  |
| [checkstyle.xml](https://github.com/samuelkripto/styleguide/blob/main/checkstyle.xml)                 | [Checkstyle is a development tool to help programmers write Java code that adheres to a coding standard.](https://checkstyle.sourceforge.io/)                  |
| [detect-config.yml](https://github.com/samuelkripto/styleguide/blob/main/detekt-config.yml)           | [A static code analyzer for Kotlin](https://detekt.dev)                                                                                                        |
| [intellij_codestyle.xml](https://github.com/samuelkripto/styleguide/blob/main/intellij_codestyle.xml) | [IntelliJ importable code style scheme.](https://www.jetbrains.com/help/idea/configuring-code-style.html)                                                      |
| [tsconfig.json](https://github.com/samuelkripto/styleguide/blob/main/tsconfig.json)                   | [The file specifies the root files and the compiler options required to compile the project.](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) |

## CSS Units

- We strongly prefer the responsive/relative `rem` unit over the fixed `px` units.
- To make calculating sizing easier, define the default base style so that `1rem` is equal to `10px` (instead of `16px`).

## Image

When possible, always use:

- [WEBP](https://en.wikipedia.org/wiki/WebP) for pixel-based image formats.
- [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) for vector-based image formats.

## enum vs string

- If your set of parameters is limited and known at compile time, use [enum](https://en.wikipedia.org/wiki/Enumerated_type). (e.g. sex, types, etc.)
- If your set of parameters is open and unknown at compile time, use strings. (e.g. name, address, identifiers)

## comments

These are the 10 rules/best-practices[^codecomments] for writing code comments:

[^codecomments]: [Best practices for writing code comments (Stackoverflow, 2021)](https://stackoverflow.blog/2021/12/23/best-practices-for-writing-code-comments/)

### Rule 1: [Comments are not Version Control](https://coding.abel.nu/2012/07/comments-are-not-version-control/)

It was fine in the 80s (when there are no version control systems), but today it is a code smell.

❌ Example:

```csharp
// ********************************************************************
// * Logger helper                                                    *
// *                                                                  *
// * 2005-03-01 First Version, Anders Abel                            *
// * 2007-08-17 Added Console Output, Anders Abel                     *
// * 2009-12-15 Removed file output, John Doe                         *
// *                                                                  *
// * Usage: Call Logger.Write() with string to be logged.             *
// ********************************************************************
public static class Logger
{
  public static void Write(string message)
  {
    //using(StreamWriter writer = new StreamWriter("c:\\temp\\log.txt"))
    //{
    //    writer.WriteLine(message);
    //}
    Console.WriteLine(message);
  }
}
```

### Rule 2: Comments should not duplicate the code

Comments that add no information have negative value because they:

- Add visual clutter.
- Take time to write and read.
- Can become out-of-date.

❌ Example:

```csharp
i = i + 1; // Add one to i
```

### Rule 3: Good comments do not excuse unclear code

Common misuse of comments is to provide information that should have been in the code. A simple example is when someone names a variable with a single letter and then adds a comment describing its purpose:

❌ Example:

```csharp
private static Node getBestChildNode(Node node) {
  Node n; // best child node candidate
  for (Node node: node.getChildren()) {
    // update n if the current state is better
    if (n == null || utility(node) > utility(n)) {
      n = node;
    }
  }
  return n;
}
```

✅ Example:

```csharp
private static Node getBestChildNode(Node node) {
  Node bestNode;
  for (Node currentNode: node.getChildren()) {
    if (bestNode == null || utility(currentNode) > utility(bestNode)) {
      bestNode = currentNode;
    }
  }
  return bestNode;
}
```

As Kernighan and Plauger wrote in The Elements of Programming Style:

> "Don't comment bad code — rewrite it."

### Rule 4: If you can't write a clear comment, there may be a problem with the code

[Kernighan's Law](https://github.com/dwmkerr/hacker-laws#kernighans-law):

> Debugging is twice as hard as writing the code in the first place.
> Therefore, if you write the code as cleverly as possible, you are, by definition,
> not smart enough to debug it.

Instead, rewrite the code to something you understand well enough to explain or, better yet, that is straightforward.

### Rule 5: Comments should dispel confusion, not cause it

A story from Steven Levy's Hackers: Heroes of the Computer Revolution:

> [Peter Samson] was particularly obscure in refusing to add comments to his source code explaining
> what he was doing at a given time. One well-distributed program Samson wrote went on for hundreds
> of assembly-language instructions, with only one comment beside an instruction that contained the
> number 1750. The comment was RIPJSB, and people racked their brains about its meaning until
> someone figured out that 1750 was the year Bach died, and that Samson had written an abbreviation
> for Rest In Peace Johann Sebastian Bach.

### Rule 6: Explain unidiomatic code in comments

A judgment call needs to be made as to whether code requires explanation.
When learning Kotlin, I encountered code in an Android tutorial of the form:

```kotlin
if (b == true)
```

I immediately wondered whether it could be replaced with (as one would do in Java):

```kotlin
if (b)
```

After a little research, I learned that nullable Boolean variables are explicitly compared to true
in order to avoid an ugly null check:

```kotlin
if (b != null && b)
```

I recommend not including comments for common idioms unless writing a tutorial specifically for novices.

### Rule 7: Provide links to the original source of copied code

Including a reference to the source enables future readers to get the full context, such as:

- What problem was being solved?
- Who provided the code?
- Why the solution is recommended?
- What commenters thought of it?
- Whether it still works?
- How it can be improved?

❌ Example:

```java
// Magical formula taken from a stackoverflow post,
// reputedly related to human vision perception.
return (int) (0.3 * red + 0.59 * green + 0.11 * blue);
```

✅ Example:

```java
// Converts a Drawable to Bitmap. via https://stackoverflow.com/a/46018816/2219998.
```

### Rule 8: Include links to external references where they will be most helpful

Links to standards and other documentation can help readers understand the problem your code is solving.

✅ Example:

```java
// http://tools.ietf.org/html/rfc4180 suggests that CSV lines
// should be terminated by CRLF, hence the \r\n.
csvStringBuilder.append("\r\n");
```

### Rule 9: Add comments when fixing bugs

Comments should be added not just when initially writing code but also when modifying it,
especially fixing bugs.

✅ Example:

```java
 // NOTE: At least in Firefox 2, if the user drags outside of the browser window,
  // mouse-move (and even mouse-down) events will not be received until
  // the user drags back inside the window. A workaround for this issue
  // exists in the implementation for onMouseLeave().
  @Override
  public void onMouseMove(Widget sender, int x, int y) { .. }
```

Not only does the comment help the reader understand the code in the current and referenced methods,
it is helpful for determining whether the code is still needed and how to test it.

## Kotlin Utility classes vs. Extension functions

In Kotlin, _utility classes_ (objects with static-like helpers) are rarely the first choice. Kotlin
was designed to make top-level functions and extension functions the default way to express this
kind of logic.

- Kotlin-idiomatic _best practice_ is to prefer extension and top-level functions.
- Use a utility class/object only when you need state, DI, polymorphism, or Java-oriented static
  exposure.

When to use extension functions?

- You’re adding behavior that conceptually belongs to an existing type without modifying it.
- The function primarily depends on the receiver (e.g., `Account.requireNormalStatus()`,
  `UserDetails.hasAuthority(...)`).
- The API reads better at call sites and becomes discoverable through dot-completion.
- The function is stateless and pure; no need for constructor-injected collaborators.

When to use top-level functions?

- The function doesn’t conceptually _belong_ to a single receiver type or uses multiple parameters
  equally.
- You want a simple, testable, static function without introducing a type just to host it.
- You can group them by feature in files (e.g., `AccountValidators.kt`, `AccessControl.kt`).

When a utility class/object is appropriate?

- You need a singleton with state or dependencies (caching, configuration, injected services).
- You want polymorphism via interfaces/strategies (test doubles, multiple implementations).
- You must expose JVM static methods for Java callers or annotations (`@file:JvmName`, `@JvmStatic`)
  are desired.
- You need a stable, explicit namespace for discoverability or to avoid name clashes.

Trade-offs to consider?

- **Discoverability**: Extensions on Account/UserDetails surface nicely in IDE completion; top-level
  functions are discoverable by file/package. Utility objects add an extra qualifier but can serve
  as a namespace.
- **Testability**: Extension and top-level functions are static at bytecode level (easy to call,
  hard to mock). If you need mocking, prefer injecting a service instead of static utilities.
- **Interop**: If Java callers need static methods, either provide a utility object with
  `@JvmStatic` or use `@file:JvmName` for top-level functions.
- **Organization**: Group by receiver and responsibility. Example:
  - `AccountExtensions.kt` for behavior (`getAuthorities`, `getMfaStatus`, `toAccountDetails`)
  - `AccountValidators.kt` for require/validate functions (as extensions or top-level)
  - `SecurityExtensions.kt` for UserDetails/Authentication helpers
