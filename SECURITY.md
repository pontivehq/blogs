# Security

This repository holds the posts, authors and images published on pontive.com's blog. A change that would put a script, a misleading link or someone else's content on pontive.com is a security issue.

## Reporting a vulnerability

Report privately through GitHub: **Security → Report a vulnerability** on this repository. Please do not open a public issue. We aim to acknowledge reports within three working days.

## What protects this repository

- `main` is protected: every change goes through a reviewed pull request, CI must pass, and history cannot be rewritten.
- The website rebuilds only from `main`, and its deploy hooks are never exposed to pull requests.

For Pontive's services themselves, use the same reporting channel on https://github.com/pontivehq/skills.
