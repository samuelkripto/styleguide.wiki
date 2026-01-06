# Naming Convention

There are only [2 hard problems in Computer Science](https://martinfowler.com/bliki/TwoHardThings.html):

```text
0. cache invalidation
1. naming things
2. off-by-1 errors
```

Table of Contents:

- [Naming Convention](#naming-convention)
  - [Why Naming Conventions are Important](#why-naming-conventions-are-important)
    - [Names are Long Lived](#names-are-long-lived)
    - [Names are Contracts](#names-are-contracts)
    - [Good Naming Rules](#good-naming-rules)
  - [Content Sections](#content-sections)
    - [Use Headings for Structure](#use-headings-for-structure)
    - [Code Blocks](#code-blocks)
    - [Lists](#lists)
  - [General Naming Conventions](#general-naming-conventions)
    - [Capitalizing Compound Words and Common Terms](#capitalizing-compound-words-and-common-terms)
    - [Word Choice](#word-choice)
    - [Abbreviations](#abbreviations)
    - [Acronyms](#acronyms)
    - [Naming New Versions of Existing APIs](#naming-new-versions-of-existing-apis)
  - [SwiftUI](#swiftui)
    - [Views](#views)
    - [Modifiers](#modifiers)
    - [Observable Objects and Models](#observable-objects-and-models)
    - [Environment Keys](#environment-keys)
    - [Constants](#constants)
  - [Java and/or Kotlin](#java-andor-kotlin)
    - [Boolean](#boolean)
    - [DateTime](#datetime)
    - [Function Name Prefix for Converting and Casting](#function-name-prefix-for-converting-and-casting)
    - [Interfaces](#interfaces)
    - [`.not()` Operator Function](#not-operator-function)
  - [REST API Request or Response](#rest-api-request-or-response)
  - [REST API Design](#rest-api-design)
    - [HTTP Methods](#http-methods)
    - [Use Nouns instead of Verbs](#use-nouns-instead-of-verbs)
    - [Plural Nouns are Preferable to Singular](#plural-nouns-are-preferable-to-singular)
    - [Represent Complex Parameters with a Query String](#represent-complex-parameters-with-a-query-string)
    - [Avoid Using a Forward Slash at the End of the URL](#avoid-using-a-forward-slash-at-the-end-of-the-url)
    - [Use a Forward Slash to Set a Relationship](#use-a-forward-slash-to-set-a-relationship)
    - [Use a Hyphen to Increase URL Friendliness](#use-a-hyphen-to-increase-url-friendliness)
    - [Avoid Using Underscores in URLs](#avoid-using-underscores-in-urls)
    - [Use Lowercase Letters for Resources](#use-lowercase-letters-for-resources)
    - [Avoid Using File Extensions](#avoid-using-file-extensions)
  - [Custom HTTP Headers](#custom-http-headers)
  - [Unit Tests](#unit-tests)
  - [Database](#database)
    - [`underscore_name` instead of `CamelCase`](#underscore_name-instead-of-camelcase)
    - [Plural instead of Singular tables](#plural-instead-of-singular-tables)
    - [Column Names](#column-names)
    - [Flyway](#flyway)

## Why Naming Conventions are Important

![1_co8Y5tF6xAfj7AFLvNLMiA](https://user-images.githubusercontent.com/627874/202246843-4a0a6592-b1ff-4b96-af0b-32ce2626a242.png)

A programmer is always said to write clean codes, where naming has to be appropriate so that for any other programmer it acts as an easy way out to read the code. At a smaller level, this seems meaningless but think of the industrial level where it becomes necessary to write clean codes in order to save time for everyone who reads your code.

### Names are Long Lived

Data structures are meant to last much longer than application logic.

### Names are Contracts

Once they are set, changing them may break dependent applications. This is even more reason to name things properly before the first use.

### Good Naming Rules

1. Indicate Purpose

   ```kotlin
   ❌ val date = getDate() // expiration date
   ✅ val expirationDate = getDate()
   ```

2. Avoid Disinformation

   ```kotlin
   ❌ List<Account> accountList = new LinkedList<>() // might not be a list
   ✅ List<Account> accounts = new LinkedList<>()
   ```

3. Add Meaning

   ```kotlin
      // what kind of data?
   ❌ fun processData(data: String) { ... }
      // clear meaning
   ✅ fun processUserData(data: String) { ... }
   ```

4. Searchable

   ```kotlin
      // generation year, month, day, hour, minute, second
   ❌ int genymdhms

      // clear and pronounceable name
   ✅ int generationTimestamp
   ```

5. Add Context

   ```kotlin
   ✅ fun save(name: String) { ... }
   ✅ fun saveCustomerName(n: String) { ... }
   ```

6. Find a Balance

   ```kotlin
   class EfficientStringHandlingController { ... }
   ```

## Content Sections

The following are some guidelines on structuring a markdown document.

### Use Headings for Structure

- Start each page with a `#` heading for the title, followed by `##` and `###` for subheadings. Example:

  ```markdown
  # General Guidelines

  ## Clarity Over Brevity
  Use descriptive names that clearly convey purpose, even if longer.

  ## Avoid Abbreviations
  Prefer full words unless abbreviations are widely recognized.
  ```

### Code Blocks

- Use fenced code blocks for code examples. Specify the language (e.g. `swift`) to enable syntax highlighting. Example:

  ```swift
  struct LoginView: View {
    var body: some View {
      Text("Login")
    }
  }
  ```

### Lists

- Use ordered lists for step-by-step instructions and unordered lists for general points. Example:

  ```markdown
  - Use descriptive file names.
  - Follow a logical hierarchy.
  ```

## General Naming Conventions

Generally follows the same guidelines from [Microsoft](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions).

### Capitalizing Compound Words and Common Terms

- ❌️ DO NOT capitalize each word in so-called closed-form compound words.
  Treat a closed-form compound word as a single word.

| ✔️️ Good       | ❌️ Bad                       |
|---------------|------------------------------|
| `callback`    | `CallBack`, `callBack`       |
| `canceled`    | `cancelled`                  |
| `email`       | `EMail`, `eMail`             |
| `endpoint`    | `EndPoint`, `endPoint`       |
| `filename`    | `FileName`, `fileName`       |
| `gridline`    | `GridLine`, `gridLine`       |
| `hashtable`   | `HashTable`, `hashTable`     |
| `id`          | `ID`                         |
| `indexes`     | `indices`                    |
| `metadata`    | `MetaData`, `metaData`       |
| `ok`          | `OK`                         |
| `pi`          | `PI`                         |
| `placeholder` | `PlaceHolder`, `placeHolder` |
| `username`    | `UserName`,`userName`        |
| `whitespace`  | `WhiteSpace`,`whiteSpace`    |

### Word Choice

- ✔️️ DO choose easily readable identifier names.
  For example, a property named `HorizontalAlignment` is more English-readable than `AlignmentHorizontal`.
- ✔️️ DO favor readability over brevity.
  For example, the property name `CanScrollHorizontall` is better than `ScrollableX` (an obscure reference to the X-axis).
- ❌️ DO NOT use underscores, hyphens, or any other nonalphanumeric characters.
- ❌️ DO NOT use Hungarian notation.
- ❌️ AVOID using identifiers that conflict with keywords of widely used programming languages.
- ✔️️ DO use semantically interesting names rather than language-specific keywords for type names.
  For example, `GetLength` is a better name than `GetInt`.

### Abbreviations

- ❌️ DO NOT use abbreviations or contractions as part of identifier names.
  For example, use `GetWindow` rather than `GetWin`.
- ❌️ DO NOT use any acronyms that are not widely accepted, and even if they are, only when necessary.
- When appropriate, use well-known acronyms to replace lengthy phrase names.
  For example, use `UI` for User Interface, or `OLAP` for On-line Analytical Processing.

### Acronyms

- Two letter acronyms (like `IO` or `DB`), should have the same case for both letters.
  For example, for PascalCase identifiers (like a class name) you might have `DBRate` instead of
  `DbRate`, while for a camelCase identifier (like a local variable) you might have `ioChannel`.
- Three letters or longer acronyms use mixed case.
  For example, for PascalCase identifiers (like a class name) you might have `XmlDocument` instead
  of `XMLDocument`, while for a camelCase identifier (like a local variable) you might have
  `httpRequest`.

### Naming New Versions of Existing APIs

- ✔️️ DO use a name similar to the old API when creating new versions of an existing API.
  This helps to highlight the relationship between the APIs.
- ✔️️ DO prefer adding a suffix rather than a prefix to indicate a new version of an existing API.
  This will assist discovery when browsing documentation, or using autocomplete. The old version
  of the API will be organized close to the new APIs, because most browsers and autocomplete show
  identifiers in alphabetical order.
- ✔️️ CONSIDER using a brand new, but meaningful identifier, instead of adding a suffix or a prefix.
- ✔️️ DO use a numeric suffix to indicate a new version of an existing API, particularly if the
  existing name of the API is the only name that makes sense (i.e. if it is an industry standard)
  and if adding any meaningful suffix (or changing the name) is not a appropriate option.
- ❌️ DO NOT use the "Ex" (or a similar) suffix for an identifier to distinguish it from an earlier
  version of the same API.

## SwiftUI

This section outlines specific naming conventions for SwiftUI components to maintain consistency across the project.

### Views

- Use `PascalCase` for view names and end with `View` to indicate their type. Example:

  ```swift
  struct LoginView: View {
    var body: some View {
      Text("Login")
    }
  }
  ```

### Modifiers

- Use descriptive names that indicate the purpose of the modifier. Example:

  ```swift
  extension View {
    func roundedCorners(_ radius: CGFloat) -> some View {
      self.cornerRadius(radius)
    }
  }
  ```

### Observable Objects and Models

- Use `PascalCase` for class and struct names, and indicate their purpose. Example:

  ```swift
  class UserViewModel: ObservableObject {
    @Published var username: String = ""
  }
  ```

### Environment Keys

- Use descriptive names and suffix with `Key`. Example:

  ```swift
  struct CustomFontKey: EnvironmentKey {
    static let defaultValue: Font = .body
  }
  ```

### Constants

- Use `camelCase` for constants within SwiftUI files and prefix them with `static` if they are part of a struct. Example:

  ```swift
  struct Constants {
    static let padding: CGFloat = 16.0
  }
  ```

## Java and/or Kotlin

- Generally follows the official [Kotlin](https://kotlinlang.org/docs/coding-conventions.html)
  coding conventions, but with minor revisions (e.g. [two spaces instead of four spaces](https://github.com/samuelkripto/styleguide/wiki/Code-Convention#indentation)).
- Our Kotlin coding convention rules (and revisions) are defined in [`detekt-config.yaml`](https://github.com/samuelkripto/styleguide/blob/main/detekt-config.yaml).

### Boolean

For boolean variables, use the prefix `is`, `has`, or `can`:

- `isEnabled`
- `hasAccess`
- `canEdit`

See also: [[Boolean Naming Conventions]].

### DateTime

For DateTime variables, use the postfix `At`:

- `createdAt`
- `updatedAt`
- `deletedAt`
- `enabledAt`
- `disabledAt`

### Function Name Prefix for Converting and Casting

- Use the `to` prefix when converting or creating a new type (e.g.
  [`toString()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/to-string.html),
  [`toInt()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/to-int.html),
  [`toList()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/to-list.html)).
- Use the `as` prefix when casting types (e.g.
  `List` as `Iterable` -> [`asIterable()`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/as-iterable.html),
  `Cat` as `Animal` -> `asAnimal()`).

### Interfaces

Use a noun and short noun phrase for the interface, then using a prefix for each implementation describing how it's implemented. e.g.:

- [`List`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html) interface, with implementations including [`ArrayList`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html) (using array), [`LinkedList`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/LinkedList.html) (using linked objects), etc.
- [`Set`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Set.html) interface, with implementations including [`HashSet`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/HashSet.html) (using hash table), [`TreeSet`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/TreeSet.html) (using tree map), etc.
- [`Map`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Map.html) interface, with implementations including [`HashMap`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/HashMap.html) (using hash table), [`LinkedHashMap`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/LinkedHashMap.html) (using linked map), etc.
- `Reader` interface, with implementations including `FileReader` and `StringReader`, etc.
- `Truck` interface, with implementations such as `DumpTruck`, `TransferTruck`, `CementTruck`, `TestTruck`, `FakeTruck`, `MainTruck`, etc.

> [!WARNING]
> Do not suffix the name of your class implementations with `Impl` (_implementation_) (such as `TruckImpl`),
> because that name is meaningless!
>
> If you do so, **we will hunt you down**.

### `.not()` Operator Function

Kotlin provides the `.not()` operator function used for logical negation. For example:

```kotlin
val isLoggedIn = false
val isNotLoggedIn = isLoggedIn.not() // isNotLoggedIn == true

val hasPermission = true
val doesNotHavePermission = !hasPermission // equivalent to hasPermission.not()
```

Notes:

- The `.not()` operator is equivalent to the logical NOT operator (`!`) in Kotlin.
- The `.not()` is considered an operator function because it follows the naming convention of having
  a single dot (`.`) before the function name.
- **In most cases**, the `!` operator is preferred due to its readability, simplicity, and
  familiarity.
- The `.not()` operator might be useful in situations where you want to emphasize the negation
  operation or when dealing with custom data types that overload the `!` operator for different
  purposes.

## REST API Request or Response

- Should always be in [JSON](https://en.wikipedia.org/wiki/JSON) format.
- Use `snake_case` style[^1].
  - see: [docs/decisions/0005_json_property_naming_strategy.md](https://github.com/samuelkripto/engine2/blob/main/docs/decisions/0005_json_property_naming_strategy.md)
- Suffix your domain model classes with `Request` or `Response` appropriately.
  - e.g. `UpdateAccountRequest` and `UpdateAccountResponse`.
  - Don't use `DTO`, `JDO`, `Bean`, or any other silly suffixes.
- Always ensure that `Request` body and all of its fields are nullable:
  - User might not send the correctly formatted request body.
  - Fields are filled with invalid format or data types (e.g. number fields with strings, etc.).

[^1]: Starting in V2.

## REST API Design

References:

- [Deep Dive into REST API Design and Implementation Best Practices (YouTube, 12m)](https://youtu.be/7nm1pYuKAhY?si=v_Ls1JLbSUrGxbua)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [RESTful API Best Practices by Spencer Schneidenbach](https://www.youtube.com/watch?v=x0yNKU-tz1Y)
- [Beautiful REST+JSON APIs by Les Hazlewood](https://www.youtube.com/watch?v=MiOSzpfP1Ww)
- [Top 5 RESTful API Design Best Practices by Vladimir Sidorenko](https://gearheart.io/articles/restful-api-design-best-practices/)
- [REST API Best Practices and Endpoint Design Examples by Kolade Chris](https://www.freecodecamp.org/news/rest-api-best-practices-rest-endpoint-design-examples/)
- Developer Docs:
  - [Stripe](https://docs.stripe.com/)
  - [Twilio](https://www.twilio.com/docs)
  - [Airtable](https://airtable.com/developers/web/api/introduction)

### HTTP Methods

The most common methods include:

| HTTP Method | CRUD Operation | Description                                                                   |
|-------------|:--------------:|-------------------------------------------------------------------------------|
| 🟢 GET       |      Read      | Retrieves a resource.                                                         |
| 🟠 POST      |     Create     | Create a new resource.                                                        |
| 🔵 PUT       |     Update     | Updates an existing resource.                                                 |
| 🟣 PATCH     |     Update     | Partially updates an existing resource.                                       |
| 🔴 DELETE    |     Delete     | Removes a resource.                                                           |

### Use Nouns instead of Verbs

The endpoints should use nouns, signifying what each of them does.

For example, `https://mysite.com/v1/posts`

is better than:

- `https://mysite.com/v1/getPosts`
- `https://mysite.com/v1/createPost`

### Plural Nouns are Preferable to Singular

Using plural or singular nouns for defining resources has no any impact on how your API will work; however, there are common conventions that are used in all good RESTful APIs. One of such convention is the use of plural nouns for defining resources.

- `/users` is better than `/user`
- `/users/16` is better than `/user/16`.
- `https://mysite.com/v1/posts/123` is better than `https://mysite.com/v1/post/123`.

Note: avoid mixing singular and plural nouns.

### Represent Complex Parameters with a Query String

In RESTful APIs, a query string (“?”) is commonly used for setting complex parameters to define resources. It keeps the URL short, logical, and simple. Remember that all optional parameters must be recognized through a query string.

```HTTP
GET /users?location=US&age=21
```

is better than

```HTTP
GET /users
GET /US-basedUsers
GET /US-basedUsersAnd21-agedUsers
```

### Avoid Using a Forward Slash at the End of the URL

A trailing forward slash (“/”) has no semantic meaning and can lead to confusion. That is why a forward slash should be avoided when forming the URL, even though gearheart.io/portfolio/ and gearheart.io/portfolio will be treated equally by most web frameworks and components. Furthermore, a good RESTful API will use the 301st redirect to display the page without a forward slash in the URL.

### Use a Forward Slash to Set a Relationship

Using a forward slash for indicating a hierarchy in the URL has become a commonly used principle:

`/forbes.com/technology/#5b89537f4bad`

This example shows a relationship between a home page “forbes.com” and the category “technology.”

### Use a Hyphen to Increase URL Friendliness

To allow users easily read your URL, use hyphens (“-”) or even a camel case, instead of one long line of words. In all RESTful APIs, a hyphen equates to a space:

`/techcrunch.com/2017/09/24/techcrunchs-startup-battlefield-australia-joined-by-leading-aussie-names/`

### Avoid Using Underscores in URLs

Taking into account that web browsers usually underline links to inform users that the URL is clickable, you should avoid using underscores ("_") to define resources. The browser’s underlining format will hide your underscore, which can confuse users.

### Use Lowercase Letters for Resources

Using uppercase letters to define resources makes the URL key sensitive, which may lead to confusion in particular situations. Using lowercase letters will ensure the correctness of the command, even if the URL was input with uppercase letters, but not vice versa:

`/gearheart.io/contacts/` and `/gearheart.io/Contacts/`

If you use the second form to define the resource, it will not work and display an error.

### Avoid Using File Extensions

RESTful APIs should not include a period to indicate a file extension. Instead, they must use the media type to determine how content should be processed. To ensure easy debugging, your API should provide the selection of media types using query parameters.

## Custom HTTP Headers

- The official RFC recommendation ([RFC 6648, June 2012](https://datatracker.ietf.org/doc/html/rfc6648)), recommends to **not** use the `X-` prefix.
- Name custom headers _sensibly_.
- The `X-` prefix was an old RFC recommendation ([RFC 2047](http://www.ietf.org/rfc/rfc2047.txt)) (e.g. `x-gzip`).

## Unit Tests

In Java: `MethodName_StateUnderTest_ExpectedBehavior()`

There are arguments against this strategy that if method names change as part of code refactoring than test name like this should also change or it becomes difficult to comprehend at a later stage. Following are some of the example:

- `isAdult_AgeLessThan18_False()`
- `withdrawMoney_InvalidAccount_ExceptionThrown()`
- `admitStudent_MissingMandatoryFields_FailToAdmit()`

In Kotlin ([**only** for tests](https://kotlinlang.org/docs/coding-conventions.html#names-for-test-methods)),
method names can be more expressive by adding spaces:

- ``fun `adult age is not less than 18`() { /*...*/ }``
- ``fun `invalid account when withdrawing money`() { /*...*/ }``
- ``fun `fail to admit students due to missing mandatory fields`() { /*...*/ }``

## Database

A good article called ["Database Naming Standards" by Ovid](https://dev.to/ovid/database-naming-standards-2061), first published in 2-March-2021.

### `underscore_name` instead of `CamelCase`

Use `snake_case` (all in lowercase).

For example, the words "under value" is different than "undervalue", with CamelCase it's `Undervalue` vs. `UnderValue` (but SQL is case-insensitive and thus it is identical. Underscores help reduce ambiguity and improve readability.

### Plural instead of Singular tables

Use plural (`customers`) as opposed to singular (`customer`).

Plural names are less likely to conflict with reserved keywords. SQL has reserved word such as `user`, or `audit`, or `role`.

### Column Names

- Avoid ambiguity and name column descriptively. (e.g. `celsius` as opposed to `temperature`).
- When possible, name foreign key columns the same as columns they refer to.

### Flyway

- Migration script file naming convention follows the [default spec](https://documentation.red-gate.com/fd/migrations-184127470.html).
- Schema name should be the same as the microservice name (for easy identification).
- Version number starts at 0 and increments by 1 (do not append 0s as prefix).
