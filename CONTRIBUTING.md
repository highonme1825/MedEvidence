# Contributing to MedEvidence

Thank you for your interest in contributing.

MedEvidence is an early-stage open-source project for evidence-based medical education and literature review support.

## Good first contributions

- Improve README examples
- Add tests for PICO extraction
- Add open-access sample texts
- Improve medical terminology parsing
- Add evidence grading templates
- Improve safety warnings and documentation

## Development setup

```bash
git clone https://github.com/YOUR_USERNAME/medevidence.git
cd medevidence
pip install -e .
pytest
```

## Medical safety

Please avoid adding features that present generated text as definitive medical advice. Outputs should remain transparent, reviewable, and clearly labeled as educational or research-support content.

## Pull requests

Before opening a pull request, please:

1. Explain the problem being solved.
2. Include tests when possible.
3. Avoid adding copyrighted medical content unless it is properly licensed.
4. Keep patient privacy in mind and never include personal health information.
