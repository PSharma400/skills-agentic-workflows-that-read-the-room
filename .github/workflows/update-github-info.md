---
name: update-github-info
description: Update the GitHub information page from the official GitHub Blog and Changelog.
intent: Keep the GitHub information page current with practical updates from official GitHub sources.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    labels:
      - github-info
    reviewers:
      - mona
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Information

Review the latest official GitHub news and update the website content for Mona.

1. Read `notes/mona-notes.md` and follow Mona's editorial guidance.
2. Fetch `https://github.blog/latest/` and `https://github.blog/changelog/` using the web-fetch tool.
3. Compare the fetched information with `site/content/github-info.md`.
4. Update only `site/content/github-info.md` with concise, practical, developer-focused changes.
5. Mention the source for every update derived from the GitHub Blog or GitHub Changelog.
6. Use the `create-pull-request` safe output to propose the changes. Do not write directly to `main`.
7. Request Mona as the reviewer and include a short summary of the sources and changes in the pull request.
8. If there are no meaningful changes, use `noop` and briefly explain why no pull request is needed.
