# ITC6480 · Teaching cloud architecture through design defense

What should a student be able to explain after a successful deployment? This four-credit course plan expands a six-week AWS Cloud Architecting course into a 15-week semester. The extra time gives students a chance to defend an architecture, hear a critique and revise the same design before the capstone.

[Read the outline as a PDF](output/doc/Course%20Outline%20Finalized%20Contents.pdf) · [Word edition](output/doc/Course%20Outline%20Finalized%20Contents.docx) · [Markdown source](output/doc/Course%20Outline%20Finalized%20Contents.md) · [Original outline](Course%20Outline.pdf)

## Inside week 10

The automation module connects **CLO5**, defending decisions with evidence, to a CloudFormation exercise. Here is how I would follow that objective through the week.

| Stage | What the student does | Evidence to bring to a defense |
| --- | --- | --- |
| Interpret | Read a template and identify what it automates. | Point to a resource and explain which manual step it replaces. |
| Practice | Complete the guided CloudFormation lab and the deployment challenge. | Show what stayed consistent across deployments and what still required review. |
| Defend | Explain a choice in terms of repeatability, reliability and governance. | Describe one change after critique and the risk it addresses. |

The last column gives suggested discussion prompts. The [assessment plan](output/doc/Course%20Outline%20Finalized%20Contents.md#assessment-strategy) assigns **15%** to weekly defenses and AI-supported critique logs, **10%** to the midterm proposal and live defense, and **20%** to the final capstone package, presentation and demonstration. Labs, quizzes and peer work make up the rest.

The documents use the course code **ITC6480**. This repository contains the curriculum and a document generator. It supplies no AWS accounts, lab environments or student outcomes.

<details>
<summary>Regenerate Word and PDF copies without overwriting the originals</summary>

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

</details>
