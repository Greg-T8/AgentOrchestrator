# Agent Orchestration trial

A public trial of agent orchestration tools: Hermes Agent, T3 Code, and other candidates, evaluated hands-on. Vocabulary lives in [GLOSSARY.md](GLOSSARY.md); decisions and their reasons live in [docs/adr/](docs/adr/). Use glossary terms in files, issues, and commits.

## Publishing

This repository is public, and so is everything attached to it: files, commit messages, branch names, issues, and comments. Publish what would fit a blog post about the setup: product names, architecture, decisions, VM numbers, job IDs, and versions. Keep out anything that helps someone reach or sign in to the setup: IP addresses, real hostnames and domains, ports, SSH configuration and aliases, usernames and home-directory paths, account emails, Azure tenant and subscription IDs, Telegram chat or bot IDs, tokens and credentials, and screenshots that show any of these. Commits carry the owner's configured Git identity as their author; keep the address itself out of file contents, branch names, issues, and comments. Link to files in this repository rather than to private documents. Once published, the News Aggregator repository carries its own copy of this rule ([ADR 0012](docs/adr/0012-pilot-in-the-public-news-aggregator-repository.md)); change both together.

## GitHub account

All GitHub work runs as `Greg-T8`, scoped per command so other sessions keep their active account:

- Bash: `GH_TOKEN="$(gh auth token --user Greg-T8)" gh <command>`
- PowerShell: `$env:GH_TOKEN = gh auth token --user Greg-T8`, then `Remove-Item Env:GH_TOKEN` when finished.

Before the first GitHub call of a session, confirm `gh api user --jq .login` returns `Greg-T8`. Before the first push, confirm the remote is `https://github.com/Greg-T8/AgentOrchestrator.git`. On a not-found, permission, or credential error, check the account and report the failure; leave `gh auth` state, remotes, and Git configuration as they are. Pass this rule and the scoped token to any delegated agent or script.

## Issue tracker

GitHub issues on `Greg-T8/AgentOrchestrator` are the **task owner** ([ADR 0009](docs/adr/0009-github-issues-as-task-owner.md)). Before creating, claiming, blocking, or closing an issue, read [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md).

## Writing

Write American English.
