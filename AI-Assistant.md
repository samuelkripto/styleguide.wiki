# Prompt Library

The following are some recommended prompt library for use in IntelliJ.

## Commit Message Generation

```markdown
## Instruction

- Use conventional commit format (<type>([scope]): <subject>).
  - List of acceptable _type_ are: feat, fix, docs, style, refactor, perf, test, build, ci, chore, or revert.
  - _scope_ is an optional contextual information regarding the scope of the commit.
  - _subject_ is the summary/description in present tense.
- Avoid overly verbose descriptions or unnecessary details.
- Do not add backticks ('`') at the beginning and at the end of the commit message.

## Examples

- feat: new feature for the user, not a new feature for build script
- fix: bug fix for the user, not a fix to a build script
- fix(auth): fix social media login bug
- docs: changes to the documentation
- docs(readme): update installation instructions
- style: formatting, missing semi colons, etc; no production code change
- refactor: refactoring production code, eg. renaming a variable
- perf(startup): improve startup performance from 5s to 2s
- test: adding missing tests, refactoring tests; no production code change
- chore: updating grunt tasks etc; no production code change
```