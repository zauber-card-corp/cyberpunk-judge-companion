# Cyberpunk TCG Judge Companion

Offline-first, mobile-friendly quick-reference PWA combining two official source manuals:

- **Comprehensive Rules** — updated November 17, 2026; 619 indexed rules.
- **Tournament Rules** — updated December 3, 2026; tournament policy sections, penalty guide, match rules, format rules, and judge program references.

## Features

- Search the Comprehensive Rules and Tournament Rules independently.
- Browse game rules by chapter and tournament policies by section.
- Judge Tools combines curated table-side summaries from both manuals, with links to the underlying rule sections.
- Official text views show the source manual and PDF page number.
- Responsive mobile layout and offline cache after the first successful load.

## Run locally

From this directory:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. For installation as a PWA and service-worker offline support on a phone, deploy to an HTTPS host (or use localhost during testing), then load once while online.

## Source and limitations

- Comprehensive Rules: https://cyberpunktcg.com/comprehensive-rules
- Tournament Rules: https://cyberpunktcg.com/tournament-rules

The indexed source text was extracted from the supplied PDFs. PDF extraction can flatten tables, columns, and formatting; visual symbols and diagrams may not be preserved. Use the official PDFs as the final authority, especially for complex penalty tables and the current card-ban list. The quick-reference summaries are navigation aids, not independent policy. Validate all rulings against the exact official section and current event instructions before tournament use.

This is an unofficial prototype. Confirm permission/licensing before public redistribution of official source text. It does not connect to Melee.gg or retrieve live tournament standings, card bans, or policy updates.
