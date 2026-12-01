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

This formula sets the computer name. The `name-computer` state sets the hostname on RedHat-family Linux and the computer name on Windows. On RedHat-family Linux it also updates `/etc/hosts`. When `dns_domain` and `nameserver` are set, it installs `dnspython` and creates DNS forward and reverse records with `ddns.present`. If no computer name is found, the state only prints a help message. CI tests Linux on AlmaLinux 8 and 9, and Windows on `windows-2019` and `windows-2022`.

### Formula-specific files

- `name-computer/map.jinja`: reads the computer name, name pattern, and DNS settings from grains and pillar. It also defines the RedHat and Windows states. `init.sls` renders them.
- `tests/requirements-python.txt`: Python packages that the Linux test jobs install (`salt-python-requirements-files` in `test.yml`).
- `tests/pillar/test-empty/`: contains only `.gitkeep`, so it has no pillar data. `test.yml` uses it to run the state with no pillar data.
