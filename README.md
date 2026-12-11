# Cross-Border Compass

A single-file compliance tool for Relationship Managers (RMs) handling cross-border work with Brazilian clients.

Built from the KPMG *Brazil Cross-Border Services Catalogue* (02/2025) and the *Product Distribution Manual* (04/2024).

## Features

- **Activity permissibility matrix** — 80+ activities across 20 KPMG categories, with dynamic verdicts (Permitted / Restricted / Prohibited / N/A) based on client country, RM country, interaction location, and contact initiator (proactive vs reverse solicitation).
- **Pre-travel briefing** — 8 printable cards (core principle, common pitfalls, safe activities, FX thresholds, legal framework, travel checklist, emergency contacts, CVM investor tiers).
- **Real-time decision helper** — natural-language engine that identifies the activity from a free-text description and returns an immediate verdict with signed-attestation capability.
- **Compliance audit trail** — WORM-style log, timestamped, with a simulated SHA-256 hash and JSON export.
- **Scripted bot** — 13 bilingual intents covering the most frequent RM questions.
- **Bilingual FR / EN** — language toggle switches the entire interface, matrix, and bot without reload.

## Usage

Open `index.html` in any modern browser. No build step, no dependencies.

Deploy as a GitHub Page: Settings → Pages → source `main` / root.

## Scope

Currently implements the **Brazil** ruleset. The data model is extensible — additional country rulesets can be added under the `COUNTRIES` object in the embedded JavaScript, following the same structure as `COUNTRIES.BR`.

## Disclaimer

This tool is a working aid built from publicly cited KPMG materials for internal reference. It is not legal advice. All regulatory decisions must be validated by compliance and legal counsel.
