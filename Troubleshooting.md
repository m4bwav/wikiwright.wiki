Errors a missing or wrong prerequisite gives, and their fixes. For errors from `wikiwright.py` itself, see [What the helper checks](What-The-Helper-Checks) and the [FAQ](FAQ).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).

## Git

- **`'git' is not recognized`.** See [Install Git](Install-Git).
- **`remote: Repository not found` when cloning `REPO.wiki.git`.** The wiki has no first page yet. GitHub creates the wiki repository only after a page is saved on the website; `preflight` says so and prints the link.
- **`Filename too long` on Windows.** See the [FAQ](FAQ#adding-the-marketplace-fails-with-filename-too-long).

## GitHub CLI

- **`gh: command not found` from `preflight`.** See [Install the GitHub CLI](Install-GitHub-CLI).
- **`gh auth login` asked for, or `HTTP 401`.** Sign in ([Sign in](Install-GitHub-CLI#sign-in)).

## Node and .NET

- **`node` or `dotnet` not found during verification.** Only npm and NuGet wikis need them ([Install Node](Install-Node), [Install .NET](Install-DotNet)).
