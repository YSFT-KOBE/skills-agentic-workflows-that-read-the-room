---
name: update-github-info
description: Keep the GitHub Info page current with practical, sourced developer guidance.
intent: Keep Mona's GitHub Info page current with practical, sourced developer guidance.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
strict: true
network:
  allowed:
    - github.blog
    - github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: true
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    base-branch: main
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md` before making any changes.

Use the web-fetch tool to read:

- https://github.blog/latest/
- https://github.blog/changelog/

Identify recent, practical updates that help developers learn GitHub faster and fit the page's existing themes. Verify details against the linked official story or changelog entry, and cite the exact source URL for every addition derived from either source. Keep summaries short and practical, avoid duplicating information already on the page, and preserve its existing editorial focus.

Edit only `site/content/github-info.md`. Do not change the page unless there is a relevant, meaningful update supported by the sources. If no update is warranted, or the available evidence is insufficient, use `noop` with a brief reason.

When you make a meaningful change, use the configured `create-pull-request` safe output to open a pull request against `main`. In the pull request body, summarize the update, include its source links, and ask Mona to review it. Never push changes directly to `main`, merge the pull request, or use another write mechanism.
