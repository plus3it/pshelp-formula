# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This formula updates PowerShell help on Windows. It has one state, `pshelp`. The state copies the help files in `pshelp/content/` to the Salt minion cache directory. Then it runs `Update-Help -SourcePath` against that directory. It runs the update only when the PowerShell major version is 3 or higher. CI tests the state on `windows-2019` and `windows-2022`.

### Formula-specific files

- `pshelp/content/`: PowerShell help content (109 `*_HelpContent.cab` files and 109 `*_HelpInfo.xml` files). The `pshelp` state copies this directory to the minion. `.gitattributes` marks `*.cab` as binary. The "Formula Maintenance" section of `README.md` describes how the files are produced.
- `tests/pillar/test-empty/`: the only test pillar. It holds only a `.gitkeep` file and has no `top.sls`.

### Deviations from the salt-formula profile

- There is no `pillar.example`. The formula has no pillar keys, and `README.md` says no configuration is required.
