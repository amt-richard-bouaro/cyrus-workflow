# cyrus-workflow

A sandbox repository for trying out and demonstrating the [Cyrus](https://www.atcyrus.com/) agent workflow with [Linear](https://linear.app/).

## Purpose

This repository exists so Cyrus has a safe, low-stakes codebase to work in. It is used to:

- Check that Linear issues assigned to Cyrus are picked up and routed to this repository.
- Watch the full agent lifecycle end to end: reading an issue, making changes on a dedicated branch, and opening a pull request.
- Experiment with prompts, labels, and repository settings before using Cyrus on production projects.

The contents of this repository are intentionally minimal. Changes here are driven by Linear issues rather than by an application roadmap.

## How it works

1. Create an issue in Linear and assign it to Cyrus (or mention Cyrus on the issue).
2. Cyrus creates an isolated git worktree and a branch named after the issue (for example, `cyrus/cyr-1-update-readmemd`).
3. Cyrus makes the requested changes, commits them, and opens a pull request against `main`.
4. Progress and a final summary are posted back to the Linear issue's agent session.
5. A maintainer reviews and merges the pull request.

## Contributing

Open a Linear issue describing the change and assign it to Cyrus, or open a pull request directly against `main`.
