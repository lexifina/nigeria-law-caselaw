# Nigeria law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Nigeria's case law, which global-law reads at `nigeria/national/caselaw/`.

Decisions of Nigeria's courts as the courts themselves publish them: the Supreme Court of Nigeria (supremecourt.gov.ng, its judgments register), the High Court of the Federal Capital Territory, Abuja (fcthighcourt.gov.ng, its judgments library) and the National Industrial Court of Nigeria (the judgment pages of its former website, nicn.gov.ng, read from Internet Archive copies). One file and one commit per decision, in the order the decisions were delivered, each commit dated noon (Lagos) on the day of delivery and credited to the court. Layout: `<court>/<year>/<file>.md`, each with YAML front matter (court, date, number, url, source, title, text_source, date_basis).

Text is the typed text the Supreme Court's register returns, or the PDF's own text layer, or the page text; the wording is not changed. 144 decisions published only as page scans with no text layer (most Supreme Court PDFs published in 2026) are read by OCR, and each says so in `text_source` and its commit (`Text-source: text by OCR ...`); OCR text is checked (the case number, an English vocabulary test, a date that fits the case year) and goes through the same protection. Where the court's register gives no date, the day of delivery is read from the decision; `date_basis` says how.

Left out: protected matters (children, family and matrimonial causes, sexual offences, mental health, asylum), listed without text in the builder's records only; page scans not yet read by OCR or held by its checks; the Court of Appeal's 17 judgments listed at courtofappeal.gov.ng, which are Google Drive files that refuse download. NigeriaLII and commercial law reports are not used.

Currently: 4,100 decisions from 1961-04-06 to 2026-10-27 (68.7% of the 5,972 decisions these courts list); 107 scans wait for OCR; 360 held back as protected.

| Court | Decisions here |
|---|---:|
| Supreme Court of Nigeria | 367 |
| National Industrial Court of Nigeria | 1,283 |
| High Court of the Federal Capital Territory, Abuja | 2,450 |
