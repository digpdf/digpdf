    uvx digpdf report.pdf > report.html
    npx digpdf report.pdf > report.html

`pip install digpdf` and `npm install digpdf` also work, or download the archive for your platform below. See the
README for details.

**New**

- digpdf converts Word, Excel and PowerPoint files (`.docx`, `.xlsx`, `.pptx`) to HTML. Each Excel sheet and each
  PowerPoint slide is a page. Hidden sheets, slides, rows and columns, comments, speaker notes, tracked deletions and
  chart alternative text have `data-hidden`. Office files are not rendered to PNG.
- Each `<img>` names the images it shows by their SHA-256 in `data-sha256`. Pass a hash to digpdf to get the image
  as a file, from the command line, Python or JavaScript. An image the page does not show has `data-hidden`.

**Changed**

- `pdf.creator`, `pdf.producer`, `pdf.created` and `pdf.modified` are now `source.creator`, `source.producer`,
  `source.created` and `source.modified`. `<meta name="source">` is now `<meta name="source.sha256">` and holds the
  hash alone. The new `<meta name="source.type">` gives the file's media type.
- An OCR layer already in a PDF is no longer marked `data-ocr`. Its text is read like any other text in the file,
  and where it is hidden it has `data-hidden` and `data-text`.

**Improved extraction**

- Headings. digpdf compares styles across the document and uses a PDF's own heading tags where most of them agree
  with the layout. A line with a bullet before it is no longer taken for a heading.
- Tables. Header lines above a table are joined to it where they fit its columns, a header centred over all the value
  columns spans them all, and a row label that wraps to the next line stays one cell.
- Reading order. Headings side by side are each read before their own column, and a page's last line, set well apart
  from the text above it, stays separate.
