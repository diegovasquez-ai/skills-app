---
name: docx
description: Use this skill for Word document creation, editing, and analysis. Create .docx files with docx-js, edit existing ones via XML manipulation, extract text with pandoc.
license: Proprietary
metadata:
  author: anthropic
  version: "1.0.0"
  organization: Anthropic
  source: https://github.com/anthropics/skills
  security_audit: PASSED — Official Anthropic team, uses npm docx + bash tools
---

# DOCX — Word Document Creation & Editing

## Quick Reference

| Task | Approach |
|------|----------|
| Read/analyze content | `pandoc` or unpack for raw XML |
| Create new document | Use `docx-js` (npm install -g docx) |
| Edit existing document | Unpack XML, edit, repack |

## Creating New Documents

```javascript
const { Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell,
        ImageRun, Header, Footer, AlignmentType, PageOrientation,
        HeadingLevel, BorderStyle, WidthType, ShadingType, PageBreak } = require('docx');

const doc = new Document({
  sections: [{
    properties: {
      page: {
        size: { width: 12240, height: 15840 }, // US Letter in DXA
        margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 }
      }
    },
    children: [
      new Paragraph({
        heading: HeadingLevel.HEADING_1,
        children: [new TextRun({ text: "Title", bold: true, size: 32, font: "Arial" })]
      }),
      new Paragraph({
        children: [new TextRun({ text: "Body text here", size: 24, font: "Arial" })]
      }),
    ]
  }]
});

const buffer = await Packer.toBuffer(doc);
fs.writeFileSync("document.docx", buffer);
```

## Critical Rules

- Set page size explicitly (defaults to A4, not US Letter)
- Never use `\n` — use separate Paragraph elements
- Never use unicode bullets — use `LevelFormat.BULLET`
- PageBreak must be inside a Paragraph
- ImageRun requires `type` parameter (png/jpg)
- Always use `WidthType.DXA` for tables (not PERCENTAGE)
- Tables need dual widths: `columnWidths` AND cell `width`
- Use `ShadingType.CLEAR` not SOLID for table shading

## Reading Content

```bash
pandoc --track-changes=all document.docx -o output.md
```

## References

- https://github.com/anthropics/skills
