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
├── README.md
└── skills/
    ├── osint-fact-checking/
    │   └── SKILL.md
    └── osint-post-generation-rules/
        └── SKILL.md
```

## Versioning

This repository uses Semantic Versioning (`MAJOR.MINOR.PATCH`) for repository milestones and Git tags, and tracks individual skill maturity in the table below.

| Version / Tag | Scope | Notes |
| --- | --- | --- |
| `v0.1.0` | Repository bootstrap | Initial `README.md` setup |
| `v0.2.0` (available, tag pending) | `skills/osint-post-generation-rules` | First English OSINT skill release; skill available, Git tag pending |
| `v0.3.0` (available, tag pending) | `skills/osint-fact-checking` | General post analysis & fact-checking skill; skill available, Git tag pending |
| `v0.3.1` (current, tag pending) | `skills/osint-fact-checking/SKILL.md` | Added AI disclaimer section; corresponding Git tag pending creation after PR merge |
