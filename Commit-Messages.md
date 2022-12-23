# Contains

- [Commit Type](#1-commit-type)
- [Commit Structure](#2-commit-structure)
- [Reference](#reference)

# Commit Type
- feat: adds new features
- fix: fixes bugs
  - hotfix: hot fix
- refactor: rewrites/restructures code but not changing any behaviours
  - perf: changes related to performance
  - revert: brings back a previous commit (not recommended, create a new merge instead)
- style: changes related to coding style (indentation, brackets, new lines, etc)
- docs: documentation changes
- build: changes for build or setup (npm, dependencies, CI/CD, build tool, project version, etc)
- ops: operations changes (deployment, backup, recovery, infrastructure, etc)
- chore: grunt tasks, no production or testing code changes (.gitignore, .gitattributes, etc)
- cicd: CI/CD configuration changes (Jenkins, Travis, SauceLabs, etc)
  - test: adds tests or corrects existing tests
- container: changes related to container configuration (Docker, Kubernetes, etc)
- release: identifies a commit for an official release
- security: changes related to project privacy/security (credentials, etc)

# Commit Structure
```zsh
<type>(<optional_scope>): <subject>

<body>

<footer>
```

For example:
```zsh
feat: add random number generator

Implement random library to generate number.

Issue #5
```

<u> Notes: </u>
- Scope must be noun and represents teh section of the code base.
- Subject:
  - Uses imperative, present tense ("add" instead of "adds" or "added").
  - No dot(.) at end.
  - No capitalize first letter.
  - Limits line in 50 chars.
- Body:
  - Uses imperative mood.
  - Limits line at 72 chars.
  - Describe what and why, not how.
  - Add new line between paragraphs.
  - Do NOT add new line between elements in unordered list.
- Footer:
  - Contains BREAKING CHANGE, external links, issue reference and other meta-information.
  - BREAKING CHANGE must be indicated at the very beginning of the footer, adds ! right after commit type to draw attention.
  - Uses Close/Fix/Resolve <issue_id> for PR stage only (Fix/Resolve for PR request, Close for PR review).
- Uses backtick for `code reference`, bold font for <b>file name</b>.

- Set up rulers to calculate characters
```zsh
$ git config core.editor "code --wait"

# VSCode (settings.json)
"[git-commit]": {
  "editor.rulers": [50, 72]
}
```

# Reference

- [Commit Messages Convention](https://kapeli.com/cheat_sheets/Conventional_Commits.docset/Contents/Resources/Documents/index)

### See also

- [Basic markdown syntax](https://www.markdownguide.org/basic-syntax/)