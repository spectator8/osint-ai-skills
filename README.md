# OSINT AI Skills

A modular collection of AI agent skills, guidelines, and prompt frameworks designed to support Open-Source Intelligence (OSINT) workflows, media analysis, and fact-checking.

## Included Skills

### 1. Media Analysis & Post Generation (`osint-post-generation-rules`)
- **Focus:** Transforming raw OSINT inputs (metadata, dates, images, and videos) into structured, concise reports and posts for X (Twitter).
- **Output:** Strictly in English, formatted for quick readability on social media.

### 2. General Fact-Checking & Verification (`osint-fact-checking`)
- **Focus:** Analyzing claims, cross-referencing sources, detecting manipulation or out-of-context framing, and conducting structured fact-checking on general posts and statements.
- **Output:** Neutral fact-check summaries with extracted claims, verdicts, evidence checks, open questions, and an AI disclaimer.

## Repository Structure

```text
osint-ai-skills/
├── CHANGELOG.md
├── README.md
├── VERSION
└── skills/
    ├── osint-fact-checking/
    │   └── SKILL.md
    └── osint-post-generation-rules/
        └── SKILL.md
```

## Versioning

This repository uses Semantic Versioning (`MAJOR.MINOR.PATCH`).

- The current version is stored in [`VERSION`](VERSION).
- Historical changes and version entries are recorded in [`CHANGELOG.md`](CHANGELOG.md).
- Git tags are not used for version tracking.
