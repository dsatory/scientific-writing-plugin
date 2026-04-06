# Scientific Writing Plugin for Claude Code

A Claude Code plugin for biotech and life sciences professionals who write papers, grants, and protocols.

## Slash Commands

### /sci-draft
Structure and draft scientific documents.

- `/sci-draft outline` — Generate an IMRaD outline or other document structure
- `/sci-draft abstract` — Write or refine a structured or unstructured abstract
- `/sci-draft grant` — Draft grant sections (Specific Aims, Significance, Innovation, Approach)
- `/sci-draft flow` — Analyze the argument flow of existing text

### /sci-edit
Scientific editing and revision.

- `/sci-edit path/to/file.md` — Comprehensive edit of a file
- `/sci-edit path/to/file.tex clarity` — Focus on clarity and conciseness
- `/sci-edit path/to/file.md tone` — Check scientific tone consistency
- `/sci-edit path/to/file.md jargon` — Reduce jargon for broader audiences
- `/sci-edit path/to/file.md flow` — Analyze logical flow between paragraphs
- `/sci-edit path/to/file.md topic-sentences` — Strengthen topic sentences

### /sci-figures
Figures, tables, and captions.

- `/sci-figures caption` — Write a publication-quality figure caption
- `/sci-figures table` — Format a table for journal submission
- `/sci-figures panels` — Organize figure panel descriptions and cross-references

## Auto-Activating Skill

**scientific-style** — Automatically provides scientific writing guidance when editing .tex, .md, or .bib files containing scientific content. Covers tense, voice, nomenclature, statistical reporting, and formatting conventions.
