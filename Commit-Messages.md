# Contents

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
  - chore: grunt tasks, no production or testing code changes (.gitignore, .gitattributes, etc)
- ci: CI/CD configuration changes (Jenkins, Travis, SauceLabs, etc)
  - container: changes related to container configuration (Docker, Kubernetes, etc)
- test: adds tests or corrects existing tests

### Worth mentioning (need to verify usage)
- release: identifies a commit for an official release
- security: changes related to project privacy/security (credentials, etc)
- ops: operations changes (deployment, backup, recovery, infrastructure, etc)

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
- No <b>Markdown</b> syntax
- Scope must be noun and represents the section of the code base and written in lowercase.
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
- Uses backtick for `code reference`.
- Uses [] for reference, e.g.
```zsh
<body>
[Something] is mentioned here.

<footer>
Links:
[Something]: hyperlink
```

- Set up rulers to calculate characters
```zsh
$ git config core.editor "code --wait"

# VSCode (settings.json)
"[git-commit]": {
  "editor.rulers": [50, 72]
}
```

# Reference

- [Git commit emoji](https://nitayneeman.com/posts/understanding-semantic-commit-messages-using-git-and-angular/#using-emojis)
- [Gitmoji](https://gitmoji.dev/)
- [Commit messages convention](https://kapeli.com/cheat_sheets/Conventional_Commits.docset/Contents/Resources/Documents/index)
- [Git commit messages](https://robertcooper.me/post/git-commit-messages)
- [How to write a good commit message](https://medium.com/@hritik.jaiswal/how-to-write-a-good-commit-message-9d2d533b9052)
- [Commit messages guidelines](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53)
- [Angular commit messages convention](https://gist.github.com/brianclements/841ea7bffdb01346392c)
- [Conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)

### See also

- [Emoji](https://getemoji.com/)
- [Update/Modify/Change/Create/Add/Delete/Remove](https://ux.stackexchange.com/questions/43174/update-vs-modify-vs-change-create-vs-add-delete-vs-remove)