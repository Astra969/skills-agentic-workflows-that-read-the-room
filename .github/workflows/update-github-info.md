---
name: update-github-info
description: Update GitHub info from GitHub blog
engine: copilot-sdk
concurrency:
  group: update-github-info
  cancel-in-progress: true

on:
  schedule:
    - cron: '0 9 * * *'   # Daily at 9:00 AM UTC
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: read
  issues: read

tools:
  edit:
  web-fetch:
  github:
    allowed:
      - get_file_contents

network:
  allowed:
    - github
    - awesome-copilot.github.com

safe-outputs:
  threat-detection:
    engine: false
  create-pull-request:
    title-prefix: 'chore: '
    branch-prefix: 'update/'
    labels: [automation, github-info]
    draft: false
    allowed-files:
      - 'site/content/github-info.md'
    base-branch: main
    reviewers: []
    max: 1

---

# Agent Instructions

The following instructions are for the agent that executes this workflow:

**Important: No auto-compile rule.** When creating or editing agentic workflow files, do not compile them. Only read and update Markdown files as instructed.

---

# Update GitHub Info Workflow

This workflow automatically updates GitHub information from the GitHub blog and proposes changes for Mona to review.

## How it works

1. Reads Mona's notes from `notes/mona-notes.md`
2. Fetches latest posts from GitHub blog (latest and changelog sections) and Awesome Copilot workflows
3. Updates `site/content/github-info.md` with relevant information from both sources
4. Creates a pull request for Mona to review

## Trigger

- **Scheduled:** Daily at 9:00 AM UTC
- **On-demand:** Via `workflow_dispatch`

---

# Job Configuration

```yaml
jobs:
  update-info:
    runs-on: ubuntu-latest
    steps:
      - name: Update GitHub info from blog
        uses: actions/copilot@latest
        with:
          instructions: |
            You are a helpful assistant that updates GitHub information for Mona.
            
            **IMPORTANT:** Do not compile the workflow. Only read and update Markdown files as instructed.
            
            Follow these steps:
            
            1. First, read the notes about Mona from the repository file: notes/mona-notes.md
            
            2. Fetch the latest GitHub blog posts and Awesome Copilot workflows from these sources:
               - Web fetch https://github.blog/latest/
               - Web fetch https://github.blog/changelog/
               - Web fetch https://awesome-copilot.github.com/workflows/
            
            3. Based on the information from these sources, update the file: site/content/github-info.md
               Make sure to include relevant information about recent GitHub features, announcements, and changes from the blog and Awesome Copilot workflows.
            
            4. After updating the file, propose the changes in a pull request for Mona to review using create_pull_request safe output.
               The PR title should start with "chore: update GitHub info from blog" and the branch should be under update/ prefix.
               The PR should be clear and descriptive about what changes were made.
```
