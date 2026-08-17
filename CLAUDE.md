# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this repo is

**Awesome Security** — a curated, community-maintained list of security software,
libraries, documents, books, and resources. It is a member of the "awesome-*"
family of GitHub lists. This is **content, not code**: there is nothing to build,
compile, run, or test.

The deliverable is a single Markdown document. "Development" here means editing
Markdown to add, remove, re-describe, or re-categorize links.

## Repository layout

- `README.md` — the entire list (~520 lines). Starts with a table of contents that
  anchors to each section, followed by categorized entries.
- `contributing.md` — the rules contributors must follow when adding links.
- `LICENSE` — the license.

There is no source tree, package manifest, CI config, or test suite.

## How `README.md` is organized

- Top-level categories are `##` headings (e.g. Network, Endpoint, Threat
  Intelligence, Web, Exploits & Payloads, DevOps, EBooks).
- Sub-categories are `###` headings (e.g. under Network: Scanning / Pentesting,
  Monitoring / Logging, IDS / IPS, Honey Pot / Honey Net).
- Every entry is a single bullet in the form:
  `- [Name](url) - Succinct description.`
- The table of contents at the top mirrors the heading structure with anchor links.

## Editing conventions (from `contributing.md`)

When adding or changing entries, follow these rules:

- Use the exact format `[Name](link)` followed by ` - ` and a short description.
- Add new links to the **bottom of the relevant category**, not the top.
- One logical change per pull request.
- Titles should be capitalized.
- Check spelling and grammar; keep descriptions succinct.
- Remove trailing whitespace.
- Search the existing list first to avoid duplicates.
- New categories or improved categorization are welcome.

## Working guidance for Claude

- **Keep the table of contents in sync.** If you add, rename, or remove a `##`/`###`
  heading, update the corresponding anchor entry in the TOC at the top of
  `README.md`. Anchors are the heading text lowercased, spaces → `-`, and special
  characters dropped (e.g. `## IDS / IPS` → `#ids--ips`).
- **Match the surrounding style.** New bullets should read like their neighbors:
  one line, a real description (not marketing copy), no trailing period preference
  is enforced but stay consistent within the section.
- **Preserve alphabetical/logical grouping** where a section already follows one;
  otherwise append to the bottom per the contributing rules.
- **Don't invent categories** unless the request calls for reorganization — prefer
  placing a link in the closest existing sub-category.
- **No build/test step exists.** After edits, verify by re-reading the diff and
  confirming links and anchors are well-formed. There is nothing to run.

## Git

- The default branch is `master`.
- Do not open a pull request unless explicitly asked.
