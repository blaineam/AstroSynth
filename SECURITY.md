# Security policy

Thanks for taking the time to look. If you think you have found a security problem, please tell me privately first.

## Reporting a vulnerability

Open this repository's **Security** tab and choose **Report a vulnerability**. That opens a private conversation between you and me; nothing is public until it is sorted out. Please don't open a public issue or pull request for a vulnerability.

A few things that help: what you did, what you expected, what happened instead, and which commit or page you tested. You'll hear back within a few days. This is a one-person project, so a fix may take longer than a reply, but I will keep you posted and credit you if you'd like.

## Supported versions

Only the latest commit on the default branch (what is live or published today) is supported.

## What is in scope

AstroSynth is a static browser game with no server and no accounts. The parts worth a careful look:

- Script injection in anything that renders player-entered text (the three-letter high-score initials, which are kept in `localStorage`).
- Anything in the GitHub Actions deploy workflow that could let an outside contributor change what gets published.
- Third-party content loaded into the page that could be swapped out.
