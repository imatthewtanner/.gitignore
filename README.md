# .gitignore template

A maintained starting point for projects created with Visual Studio on Windows,
macOS, or Linux. The tracked `.gitignore` covers Visual Studio, .NET, Python,
Node.js, IDE, build, test, coverage, and local environment artifacts.

## Usage

Copy `.gitignore` to the root of a repository, then review the few commented
exceptions near the bottom before committing. Keep `.env` files ignored; commit
an `.env.example` with placeholder values instead of real credentials.

## Maintenance

- Do not replace a project-specific ignore file with this template blindly.
- Add tool-specific patterns only when they are not already represented.
- Keep explicit exceptions immediately next to the rule they override.
- Run `git check-ignore --no-index <path>` to verify a candidate path.
