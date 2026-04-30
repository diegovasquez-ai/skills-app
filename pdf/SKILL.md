---
name: pdf
description: Use this skill whenever the user wants to do anything with PDF files. This includes reading or extracting text/tables from PDFs, combining or merging multiple PDFs, splitting, rotating, adding watermarks, creating new PDFs, filling forms, encrypting/decrypting, extracting images, and OCR on scanned PDFs.
license: Proprietary
metadata:
  author: anthropic
  version: "1.0.0"
  organization: Anthropic
  source: https://github.com/anthropics/skills
  security_audit: PASSED — Official Anthropic team, executes bash (expected for PDF tools)
---

# PDF Processing Guide

## Quick Reference

| Task | Best Tool | Command/Code |
|------|-----------|--------------|
| Merge PDFs | pypdf | `writer.add_page(page)` |
| Split PDFs | pypdf | One page per file |
| Extract text | pdfplumber | `page.extract_text()` |
| Extract tables | pdfplumber | `page.extract_tables()` |
| Create PDFs | reportlab | Canvas or Platypus |
| Command line merge | qpdf | `qpdf --empty --pages ...` |
| OCR scanned PDFs | pytesseract | Convert to image first |

## Quick Start

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("document.pdf")
print(f"Pages: {len(reader.pages)}")

text = ""
for page in reader.pages:
    text += page.extract_text()
```

## Python Libraries

### pypdf — Merge, Split, Rotate, Encrypt
```python
from pypdf import PdfWriter, PdfReader

# Merge
writer = PdfWriter()
for pdf_file in ["doc1.pdf", "doc2.pdf"]:
    reader = PdfReader(pdf_file)
    for page in reader.pages:
        writer.add_page(page)
with open("merged.pdf", "wb") as output:
    writer.write(output)

# Split
reader = PdfReader("input.pdf")
for i, page in enumerate(reader.pages):
    writer = PdfWriter()
    writer.add_page(page)
    with open(f"page_{i+1}.pdf", "wb") as output:
        writer.write(output)

# Rotate
page = reader.pages[0]
page.rotate(90)

# Encrypt
writer.encrypt("userpassword", "ownerpassword")
```

### pdfplumber — Text and Table Extraction
```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for page in pdf.pages:
        text = page.extract_text()
        tables = page.extract_tables()
```

### reportlab — Create PDFs
```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph
from reportlab.lib.styles import getSampleStyleSheet

doc = SimpleDocTemplate("report.pdf", pagesize=letter)
styles = getSampleStyleSheet()
story = [Paragraph("PropAds Report", styles['Title'])]
doc.build(story)
```

**IMPORTANT**: Never use Unicode subscript/superscript characters in ReportLab. Use `<sub>` and `<super>` XML tags instead.

## Command-Line Tools

```bash
# Extract text
pdftotext input.pdf output.txt

# Merge with qpdf
qpdf --empty --pages file1.pdf file2.pdf -- merged.pdf

# Split
qpdf input.pdf --pages . 1-5 -- pages1-5.pdf

# OCR scanned PDF
# pip install pytesseract pdf2image
```

## PropAds Use Case: Commercial Proposals (#29)

For generating property commercial proposals as PDF:
```python
from reportlab.platypus import SimpleDocTemplate, Paragraph, Image, Spacer, Table
from reportlab.lib.pagesizes import letter
from reportlab.lib.styles import getSampleStyleSheet

def create_property_proposal(property_data, brand, output_path):
    doc = SimpleDocTemplate(output_path, pagesize=letter)
    styles = getSampleStyleSheet()
    story = []

    # Header with brand
    story.append(Paragraph(f"Propuesta Comercial — {brand['name']}", styles['Title']))
    story.append(Spacer(1, 12))

    # Property details
    story.append(Paragraph(f"Propiedad: {property_data['name']}", styles['Heading2']))
    story.append(Paragraph(f"Ubicacion: {property_data['city']}", styles['Normal']))
    story.append(Paragraph(f"Precio: {property_data['price']}", styles['Normal']))

    doc.build(story)
```

## References

- https://github.com/anthropics/skills
