# Gloss 1.0.1

Gloss 1.0.1 strengthens permanent redaction and verification across complex edge-case PDF layouts and project packs.

## What is strengthened in 1.0.1
Following deeper adversarial PDF testing after our 1.0.0 launch, Gloss 1.0.1 tightens redaction and reporting for seven edge cases:
1. Headings with wide letter spacing;
2. Words split across the bottom of one page and the top of the next;
3. Marked terms appearing inside a link's underlying web address;
4. Content sitting outside the visible crop box of a cropped page;
5. Form answers typed with extra spaces;
6. Project packs exported with redactions applied (ensuring notes files also reflect redacted highlights and comments);
7. Manually marked words that also appear in document titles or bookmarks (now clearly flagged).

In every case, Gloss 1.0.1 either removes the matching content permanently or tells you clearly where a term remains so you can handle it.

## Upgrading from 1.0.0
If you used Gloss 1.0.0 to redact documents with any of the layouts above (such as cropped pages, spaced headings, or links), we recommend re-running redaction on the original file in Gloss 1.0.1.

## Known limits
- Unseen text that was not marked is not always flagged automatically.
- Elements that cross the edge of a cropped page stay in the file, and Gloss names the page.
- If a document title or metadata property still holds a marked word, Gloss flags it unless you also run Remove hidden information.

Gloss is free and MIT licensed, from Oscail Institute. Support: https://ko-fi.com/oscailinstitute
