# ITC6480 · AWS Cloud Architecting course outline

A four-credit, 15-week course plan that expands a six-week format. The
central exercise is to design an architecture for a business case, defend
the tradeoffs and revise the design after critique. The course identifier
inside the materials is **ITC6480**, despite the spelling of the repository.

## Read the course

- [Markdown source](output/doc/Course%20Outline%20Finalized%20Contents.md) contains the outcomes, weekly sequence and assessment plan.
- [Word edition](output/doc/Course%20Outline%20Finalized%20Contents.docx) and [PDF edition](output/doc/Course%20Outline%20Finalized%20Contents.pdf) are the formatted deliverables.
- [Course Outline.pdf](Course%20Outline.pdf) is the separate source document at the repository root.

To follow one learning outcome, start with CLO5 on communicating
architectural choices. Look for the weekly defense activities, then ask
what evidence a student would need to explain one design revision at the
capstone. This is a curriculum artifact. It contains no AWS environments
or lab accounts.

## Regenerate a review copy

In a Python virtual environment, install the two rendering libraries.
The generator reads the tracked Markdown and writes a DOCX and PDF.
Use a fresh directory to compare both outputs without overwriting the
published copies.

```sh
python3 -m pip install python-docx reportlab
python3 scripts/generate_course_outline_artifacts.py --output-dir review
```

Without `--output-dir`, the [generator](scripts/generate_course_outline_artifacts.py)
writes directly to `output/doc`. Review the title, weekly headings, bullet
lists and page numbers in both formats. The parser handles a limited
Markdown subset, and Word and ReportLab can paginate differently. Edit
the Markdown first so both editions stay aligned.
