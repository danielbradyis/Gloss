<!-- For build 6eaca6f747. -->
# Gloss 1.0.1

This release fixes redaction. **If you redacted a PDF or shared a project pack with Gloss 1.0.0, check those copies.**

## What was wrong in 1.0.0
Gloss could call a copy checked while a name stayed:
1. in a heading with spaced letters;
2. split between the foot of one page and the top of the next;
3. in the address of a link;
4. outside the visible part of a cropped page.

Also:
5. a name typed with spaces in a form answer stayed;
6. a project pack made with redactions applied still gave the name in its notes file when a highlight covered it or a comment held it;
7. a word you marked by hand stayed in the document's title or a bookmark, and Gloss said nothing.

## What 1.0.1 does
It removes these, or names where the word is left so that you can deal with it. Read what Gloss says after saving.

## Check your 1.0.0 copies and packs
Open the original in Gloss 1.0.1, redact it again, and replace the copy or pack you shared.

## Known limits
- Unseen text that you did not mark is not always named.
- What crosses the edge of a cropped page stays in the file. Gloss names the page.
- If a title or a property still holds a word you marked, Gloss names it and leaves it to you, unless you also remove hidden information.

Gloss is free and MIT licensed, from Oscail Institute. Support: https://ko-fi.com/oscailinstitute
