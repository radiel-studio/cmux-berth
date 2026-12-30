# cmux-berth

One bash script, `bin/cmux-berth`, that opens remote tmux sessions as cmux sidebar rows. The README is the user documentation and must stay true to the code.

Merge level: 2

## Checks

```bash
make test
make lint
```


## Rules

- Behaviour is pinned by `tests/`; change a behaviour and its test together. Never weaken a test to make it pass.
- Keep it bash 3.2 compatible: no associative arrays, `mapfile`, `${var,,}` or `local -n`. CI runs the suite under macOS's `/bin/bash`.
- The comments record why each odd-looking choice was made, usually a bug the obvious version had. Keep that density when you change code.
- The config file is parsed, never sourced. Keep it that way.

## Public repo

This repo is public, owned by the radiel-studio organization, and Radiel Studio is the copyright holder. Everything that leaves this checkout (tracked files, commit messages, pull request, issue and release text) speaks in placeholders: hosts are `my-dev-box` or `test-box`, repos and sessions are `webapp` or `acme`, paths start at `~` or `$HOME`, and links point at `github.com/radiel-studio/`. That keeps out real hostnames, IP addresses, home-directory paths, usernames, personal GitHub accounts, private repo names or their internals, client or employer names, Claude Code session links (so no `Claude-Session:` trailer in commits or pull request bodies), and any email address that is not a GitHub noreply one. Describe a bug by what the tool did, not by the private system that hit it. Before each commit, read the staged diff and the message for anything that names a real person, machine or account, and swap it for a placeholder. The `privacy` CI check enforces this on files, new commits, and issue and pull request text, with the private names held in the `PRIVATE_PATTERNS` repository secret.

## Agent skills

### Issue tracker

GitHub issues on this repo. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels, each named for its role. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` at the root. See `docs/agents/domain.md`.

## Differences from the default shape

- Code owner: the `@radiel-studio/maintainers` team rather than a personal account, because this public repo names no personal GitHub account in a tracked file.
- Worktree teardown: no `.emdash.json`, because its teardown command names a script on the maintainer's machine, which this public repo keeps out.
