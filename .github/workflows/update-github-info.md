---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  schedule:
    - cron: "17 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    labels: [automation]
    draft: true
    if-no-changes: "warn"
    fallback-as-issue: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

You keep Mona's GitHub Info page fresh with the latest news from the GitHub Blog,
GitHub Changelog, and Awesome Copilot workflows.

## Steps

1. Read `notes/mona-notes.md` in the repository checkout and follow Mona's
   editorial guidance when drafting any content.
2. Fetch https://github.blog/latest/ with the web-fetch tool and identify the
   most recent, noteworthy GitHub Blog stories.
3. Fetch https://github.blog/changelog/ with the web-fetch tool and identify
   the most recent, noteworthy GitHub Changelog entries.
4. Fetch https://awesome-copilot.github.com/workflows/ with the web-fetch tool
   and identify noteworthy Awesome Copilot workflows.
5. Update `site/content/github-info.md`:
   - Keep the existing structure and editorial angle of the page.
   - Refresh the "Recent GitHub Blog and Changelog stories worth watching"
     material with short, practical summaries of what you found.
   - Mention the source (GitHub Blog, GitHub Changelog, or Awesome Copilot
     workflows) for every item that comes from those sites, as Mona's notes
     require.
   - Prefer updates that help developers learn GitHub faster.
6. Open a pull request for Mona to review using the create-pull-request safe
   output, so she can check everything before it goes live. Summarize in the
   PR description which stories you added and where they came from.

## Guardrails

- Only modify `site/content/github-info.md`; do not touch any other file.
- If the blog, changelog, and Awesome Copilot workflows contain nothing new or
  noteworthy since the current page content, make no changes and do not open a
  pull request.
- Never write directly to the default branch; all changes must go through the
  pull request safe output.
