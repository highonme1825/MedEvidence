# MedEvidence

**MedEvidence** is an open-source toolkit for turning medical research papers, clinical guidelines, and systematic reviews into structured, searchable evidence summaries.

The project was started by a medical student who experienced a common problem in medical education and clinical learning: high-quality evidence exists, but extracting practical insights from papers, guidelines, and reviews takes too much time.

MedEvidence aims to make evidence-based medicine easier to access, review, and learn from.

> ⚠️ MedEvidence is an educational and research-support tool. It is not a medical device and does not provide diagnosis, treatment recommendations, or clinical decision-making on its own.

---

## Why this project matters

Medical students, clinicians, researchers, and educators are expected to keep up with a rapidly growing amount of medical literature. However, important evidence is often buried inside long journal articles, clinical guidelines, and systematic reviews.

This creates several problems:

- Medical students struggle to efficiently understand key findings and limitations.
- Clinicians may not have enough time to review full papers during busy practice.
- Researchers need better tools to organize evidence across studies.
- Open-source medical education tools remain limited compared with the scale of the need.

MedEvidence addresses this by providing a transparent, open-source way to convert medical text into structured summaries that highlight:

- Clinical question
- Population
- Intervention or exposure
- Comparator
- Outcomes
- Key findings
- Limitations
- Evidence level
- Practical implications
- Safety notes

---

## Features

- Parse plain-text medical papers or guideline excerpts
- Generate structured evidence summaries
- Extract PICO elements when possible
- Flag uncertainty and study limitations
- Export summaries as Markdown or JSON
- Designed for medical students, educators, researchers, and open-source contributors

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/medevidence.git
cd medevidence
```

Install locally:

```bash
pip install -e .
```

---

## Quick start

Run MedEvidence on the included example text:

```bash
python -m medevidence summarize examples/example_paper.txt --format markdown
```

Export as JSON:

```bash
python -m medevidence summarize examples/example_paper.txt --format json
```

---

## Example output

```markdown
# Evidence Summary

## Clinical Question
Does the provided article discuss whether an intervention, exposure, or diagnostic approach affects a patient-centered outcome?

## PICO
- Population: adults with chronic low back pain
- Intervention/Exposure: supervised exercise therapy
- Comparator: usual care
- Outcomes: pain reduction, functional improvement

## Key Findings
- The text suggests that supervised exercise therapy may improve pain and function.
- The magnitude and certainty of benefit should be interpreted in context.

## Limitations
- The input text may not include full methods or risk-of-bias details.
- This summary should be checked against the original source.

## Evidence Level
Preliminary evidence summary; manual verification required.
```

---

## Roadmap

- [ ] PDF parsing support
- [ ] PubMed metadata integration
- [ ] Risk-of-bias checklist support
- [ ] Guideline comparison mode
- [ ] Systematic review table generator
- [ ] GitHub Actions workflow for automated evidence updates
- [ ] Optional LLM-based summarization backend

---

## Contributing

Contributions are welcome. Useful contributions include:

- Improving medical text parsing
- Adding evidence grading templates
- Creating examples from open-access papers
- Improving documentation
- Adding tests
- Reviewing safety and reliability issues

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## Safety and limitations

MedEvidence is intended for education, literature review, and research assistance. It should not be used as a replacement for professional medical judgment.

All generated summaries should be verified against the original source material before being used in academic, educational, or clinical contexts.

---

## License

This project is licensed under the MIT License.
