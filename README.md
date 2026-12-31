# OSINT AI Skills

A modular collection of AI agent skills, guidelines, and prompt frameworks designed to support Open-Source Intelligence (OSINT) workflows, media analysis, and fact-checking.

## Included Skills

### 1. Media Analysis & Post Generation (`osint-post-generation-rules`)
- **Focus:** Transforming raw OSINT inputs (metadata, dates, images, and videos) into structured, concise reports and posts for X (Twitter).
- **Output:** Strictly in English, formatted for quick readability on social media.

### 2. General Fact-Checking & Verification *(Coming Soon)*
- **Focus:** Analyzing claims, cross-referencing sources, and conducting structured fact-checking on general posts and statements.

## Repository Structure

```text
osint-ai-skills/
├── media-post-generation/   # Rules for media/metadata-based OSINT posts
└── fact-checking/           # Rules for general post verification (planned)

## Versioning

This repository uses Semantic Versioning (`MAJOR.MINOR.PATCH`) for repository milestones and Git tags, and tracks individual skill maturity in the table below.

| Version / Tag | Scope | Notes |
| --- | --- | --- |
| `v0.1.0` (current) | Repository bootstrap | Initial `README.md` setup |
| `v0.2.0` (planned) | `skills/osint-post-generation-rules` | First English OSINT skill release |
| `v0.3.0` (planned) | `skills/fact-checking` | General post analysis & fact-checking skill |
| `v0.3.1` (patch) | `skills/osint-fact-checking/SKILL.md` | Added AI disclaimer section; corresponding Git tag to be created after merging the PR |
