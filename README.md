# Nigeria: Supreme Court judgments (private)

Judgments of the Supreme Court of Nigeria as a git history: one file per judgment, `supreme-court/<year>/<suit-no>-<case-id>.md`, one commit per judgment dated noon Africa/Lagos on the day it was delivered.

- Source: the Supreme Court's website (supremecourt.gov.ng), its judgment search and the original PDFs it links; where the Court serves a judgment with no PDF, the full typed text its judgments API returns (`Text-source: Supreme Court of Nigeria judgments API, typed text`).
- Text: only PDFs with their own text layer, or the API's typed text, are taken; page scans are not OCRed and are listed as held (233 Supreme Court judgments). Lexifina ran no OCR.
- Not here: the Court of Appeal's 17 judgments listed at coa-admin.courtofappeal.gov.ng are Google Drive files that refuse download (one, the 2023 presidential election petition appeal, is a 794-page scan).
- Left out: protected cases (sexual offences, children, family and matrimonial matters), by the parties' names and the opening of the judgment.
- Trailers: `Court`, `Delivered`, `Suit-no`, `Text-source`, `Source` (the PDF), `Scn-case` (the website's case id).

Judicial decisions are official texts, not eligible for copyright in Nigeria (Copyright Act, 2022, section 3(b)). Lexifina's arrangement, commit messages and tools are CC0 1.0. This repository is private and not legal advice.
