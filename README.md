# Cyberpunk TCG Judge Companion

Offline-first, mobile-friendly quick-reference PWA combining two official source manuals:

- **Comprehensive Rules** — updated November 17, 2026; 619 indexed rules.
- **Tournament Rules** — updated December 3, 2026; tournament policy sections, penalty guide, match rules, format rules, and judge program references.

## Features

- Search the Comprehensive Rules and Tournament Rules independently.
- Browse game rules by chapter and tournament policies by section.
- The Rules FAQ includes 25 general answers and 278 card-specific answers.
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


## Update 4 — CRM / TRM / Rules FAQ

- Replaced Judge Tools with the official Rules FAQ (25 general answers and 278 card-specific answers, based on the 51-page FAQ updated November 9, 2026).
- Renamed the Comprehensive Rules tab and added its own search field.
- Added independent search fields for Comprehensive Rules, Tournament Rules, and Rules FAQ.
- The top search now searches across all three reference databases and labels results by source.
- Split nested Tournament Rules subsection headings into individual entries (including 3.4.1–3.4.6).
- Updated the service-worker cache to `cyberpunk-judge-v4` and added `faq.json` to offline assets.

Note: The PDF text extraction does not preserve some card keyword and icon glyphs. Keyword text that was rendered as colored blocks in the FAQ PDF has been restored in square-bracket form (for example, `[ADRENALINE]`, `[BLOCKER]`, and `[QUICK]`) so it remains searchable and readable offline. Some non-keyword game-action symbols are still not represented as text; consult the official FAQ for those symbols and authoritative formatting.


## Update 5 — FAQ keyword text

- Restored missing keyword labels in 14 FAQ entries using the rendered text in the supplied 51-page PDF.
- Keyword labels use uppercase square-bracket notation, such as `[ADRENALINE]`, `[BLOCKER]`, `[GO SOLO]`, `[QUICK]`, and `[CALL]`.
- Updated the service-worker cache to `cyberpunk-judge-v5` so returning devices fetch the corrected FAQ data.


## Update 6 — Complete FAQ keyword transcription

- Reprocessed all 51 rendered PDF pages and restored all 124 colored keyword labels found in the source FAQ, in both questions and answers.
- Restored terms include `[ADRENALINE]`, `[BLOCKER]`, `[GO SOLO]`, `[QUICK]`, `[ATTACK]`, `[DEFEATED]`, `[PLAY]`, and `[CALL]`.
- All 303 FAQ entries (25 general and 278 card-specific) were matched in source order; every detected keyword label is bracketed and searchable.
- Updated the service-worker cache to `cyberpunk-judge-v6`.

The separate card-action icons and other non-keyword symbols are still not transcribed as words.
