# Branches and pull requests

A branch isolates a change; a pull request (PR) lets people discuss the difference before merging. Practice in your own fork or a disposable repository, not someone else's project.

## Setup

Install Git and configure an author identity. On GitHub, fork a repository you may change or use one you own. Clone it using the URL under Code, then open the cloned folder in a terminal.

## Create a branch

Run `git status` first. If you have uncommitted work, save it rather than discarding it. From the intended base branch, run `git switch -c lesson-notes`; choose another name if it already exists. Check `git branch --show-current`.

## Make and inspect a commit

Edit a small, non-sensitive file. Run `git diff` to inspect changes, then stage only the intended file with `git add path/to/file`. Review `git diff --staged` and commit with `git commit -m "Explain the change"`. Check `git status` and `git log -1 --oneline`.

## Push and open a pull request

Push your branch with `git push -u origin lesson-notes`. On GitHub, open a pull request from that branch to the intended base branch. If using a fork, choose the upstream repository as the base and your fork as the head. Describe why the change helps and how you checked it; review Files changed before requesting review.

Address feedback with additional commits and push again; the PR updates. Resolve conflicts carefully, preserving others' work. Merge only when the repository's rules and maintainers allow it.

## Exercise

In a practice repository, create a branch, add a short note explaining one Git command, inspect and commit it, and open a PR. Compare the base and head; check that the diff contains only your note. Ask a collaborator for feedback if available. Do not publish credentials or personal data.
