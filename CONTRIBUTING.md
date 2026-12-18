# Contributing to rosdock

Thank you for wanting to help. This page says how a change gets into rosdock.

## First an issue

Every change starts with an issue: a bug you found, or an idea you have. Describe what happens, what you expected, and how to see it. Please search the open issues first.

Wait for an answer before you write code for a larger change. That way you know whether it fits the plan, and nobody works for nothing.

To report a security hole, **do not** open an issue: see [SECURITY.md](SECURITY.md).

## Then a pull request

- Name the issue in the description, for example `Closes #12`. A check fails if no issue is named.
- One topic per pull request. Write the title and the commit messages in English.
- Add or change tests for what you change. The checks (build, tests, linters, CodeQL) must pass.
- The workflows of a pull request from outside run only once a maintainer approves them. They only read and get no secrets.

## How a change is taken over

rosdock is developed in a repository of its own, and this one is published from it. Pull requests are therefore not merged here. A maintainer takes your change over with a `Co-authored-by:` line that names you, so it stays yours in the history, and closes the pull request with a link to the commit. It then appears here with the next publication.

## Licence

rosdock is under the [MIT licence](https://github.com/rosdock/rosdock/blob/main/LICENSE). By contributing you agree that your contribution is published under the same licence.
