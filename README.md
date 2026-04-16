# notebooklm-cc

A Claude Code plugin that gives Claude full programmatic access to Google
NotebookLM — create notebooks, add sources (URLs, YouTube, PDFs, audio,
video, images), chat with content, generate artifacts (podcasts, videos,
reports, quizzes, flashcards, infographics, slide decks, mind maps), and
download results in multiple formats.

Packaged as a Claude Code plugin for easy install and shareable across
teams.

## Install

Add the marketplace once per machine, then install the plugin:

```
/plugin marketplace add layerone-mjs/claude-plugins
/install-plugin notebooklm from mike-plugins
```

On first use the skill will walk you through installing the `notebooklm-py`
CLI (Python 3.10+ required) and authenticating with your Google account via
a browser window.

## What the skill covers

- **Setup** — Python version check, virtual-env install of
  `notebooklm-py[browser]`, Playwright Chromium, custom browser-login
  flow (needed because Claude Code's bash tool can't handle the standard
  interactive login).
- **Notebook management** — create, list, set context, delete.
- **Sources** — add URLs, YouTube links, PDFs, local files; web research
  (fast and deep modes); wait for processing.
- **Chat** — ask questions with optional source filtering, save answers
  as notes, dump conversation history.
- **Artifact generation** — audio (podcast / deep-dive / critique /
  debate), video (classic / whiteboard / anime / watercolor / …), slide
  decks (PDF or PPTX), infographics, reports, quizzes, flashcards, mind
  maps, data tables.
- **Downloads** — all generated artifacts to local disk.
- **Co-work mode** — generate a sandbox-compatible version of this skill
  with embedded auth cookies for running in Claude Co-work.

Full command reference is inside the skill itself (`skills/notebooklm/SKILL.md`).

## Attribution

- The skill was originally authored by the community as
  `NotebookLMSkill — Community`. This repo packages it as a Claude Code
  plugin without modification.
- Depends on the [`notebooklm-py`](https://pypi.org/project/notebooklm-py/)
  Python package for the underlying CLI.
- NotebookLM is a Google product; this is an unofficial API — Google can
  change things without warning, and rate limits apply to artifact
  generation.

## License

Distributed under the terms of the original skill's license. If you have
questions about derivative use, check with the community source before
redistributing.
