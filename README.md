# pdf-sorter

Sorts contract PDFs into folders by the office named in them.

**Status:** working proof of concept.

## What it does

1. Reads every PDF in `originalPDFs`.
2. Looks for a line that ends with an office location it knows.
3. Copies the PDF into that office's folder in `pdf_outputs`, or into `Other` if it can't tell.
4. Saves a small text file beside each one with the lines that mention a location, so they're quick to check by eye.

The originals are never moved or changed.

## How it's built

One Python file, `pdfTextFinder.py`. `PyPDF2` gets the text out of the PDFs. The offices, contracts and everything in them are made up.

## How to run it

```
pip install PyPDF2 tqdm
python pdfTextFinder.py
```

To use it for something else, change `locations` and `important_text` at the top of `pdfTextFinder.py`.

## Notes to self

- With the sample contracts, four are sorted and four go to `Other`. Contracts 5 and 6 have no known office, so that's right.
- Contracts 7 and 8 should go to Harbour Road but don't. The PDF has one space before the dash and `locations` expects two. Matching any number of spaces would fix it.
- It can only read PDFs with real text, not scans.
- `contractTemplate.docx` is for making more test contracts. New files in `originalPDFs` are kept off GitHub, in case they're real.
