---
name: update-github-info
description: Propose concise, source-linked updates to the GitHub Info site from official GitHub news.
intent: Keep the GitHub Info site current with practical, source-linked official GitHub updates.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
  pull-requests: read
strict: true
checkout:
  ref: main
engine:
  id: copilot
  copilot-sdk: true
  env:
    COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}
tools:
  edit:
  web-fetch:
network:
  allowed:
    - copilot
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    base-branch: main
    allowed-files:
      - site/content/github-info.md
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md` before making any
changes. Use Mona's notes as the editorial requirements and preserve the
existing page structure and tone.

Fetch both official sources:

- https://github.blog/latest/
- https://github.blog/changelog/

Use only claims supported by those pages and their linked official articles.
Select at most three recent items that add practical GitHub guidance for
developers and are not already covered by the page. Add or refresh a concise
`## Recent updates` section in `site/content/github-info.md`. For every item,
include its source (GitHub Blog or GitHub Changelog), a short practical summary,
and a direct link to the original article. Keep the summaries brief.

If either source cannot be fetched, do not edit the page; report the blocker
with `report_incomplete`. If both sources were fetched successfully but there
are no useful, sufficiently supported updates, or the page would not materially
improve, use `noop` with a brief reason.

Before proposing changes, check whether an open pull request for this workflow
already exists. If one does, do not create another; use `noop`. Review your
diff and ensure the only changed file is `site/content/github-info.md`. Open
one pull request against `main` with a concise title and a body that summarizes
the changes and links to their official sources. Leave the pull request for
Mona to review; never merge it or write directly to `main`.
