---
name: pptx
description: Use this skill for PowerPoint presentation creation, editing, and analysis. Create .pptx files with pptxgenjs, edit via XML, extract text with markitdown.
license: Proprietary
metadata:
  author: anthropic
  version: "1.0.0"
  organization: Anthropic
  source: https://github.com/anthropics/skills
  security_audit: PASSED — Official Anthropic team, uses npm pptxgenjs + bash tools
---

# PPTX — PowerPoint Presentations

## Quick Reference

| Task | Guide |
|------|-------|
| Read/analyze content | `python -m markitdown presentation.pptx` |
| Edit or create from template | Unpack XML, edit, repack |
| Create from scratch | Use pptxgenjs (npm install -g pptxgenjs) |

## Design Principles

- **Pick a bold, content-informed color palette** specific to the topic
- **Dominance over equality**: One color dominates (60-70%), 1-2 supporting, one accent
- **Dark/light contrast**: Dark backgrounds for title + conclusion, light for content
- **Every slide needs a visual element** — no text-only slides
- **NEVER use accent lines under titles** (hallmark of AI-generated slides)

## Color Palettes

| Theme | Primary | Secondary | Accent |
|-------|---------|-----------|--------|
| Midnight Executive | `1E2761` | `CADCFC` | `FFFFFF` |
| Coral Energy | `F96167` | `F9E795` | `2F3C7E` |
| Ocean Gradient | `065A82` | `1C7293` | `21295C` |
| Teal Trust | `028090` | `00A896` | `02C39A` |

## Typography

| Element | Size |
|---------|------|
| Slide title | 36-44pt bold |
| Section header | 20-24pt bold |
| Body text | 14-16pt |
| Captions | 10-12pt muted |

## Reading Content

```bash
python -m markitdown presentation.pptx
```

## Visual QA (Required)

```bash
# Convert to images for visual inspection
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
pdftoppm -jpeg -r 150 output.pdf slide
```

Always run at least one fix-and-verify cycle before declaring success.

## Dependencies

- `pip install "markitdown[pptx]"` — text extraction
- `npm install -g pptxgenjs` — creating from scratch
- LibreOffice (`soffice`) — PDF conversion
- Poppler (`pdftoppm`) — PDF to images

## References

- https://github.com/anthropics/skills
