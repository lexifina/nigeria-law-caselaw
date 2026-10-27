# How this repository was made

Built by Lexifina's ngcaselaw scripts: fetch.py reads the Supreme Court of Nigeria's judgments register (the JSON its website reads), the FCT High Court's judgment library (its WordPress document API) and Internet Archive copies of the National Industrial Court's former judgment pages, at a paced rate, keeping only text (typed text, the PDF text layer via pdftotext, or the page text; PDFs are not kept); build.py writes one file and one commit per decision in date order and leaves out protected matters. To check a decision, open the page in its `url`.
