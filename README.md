# Surgical Insight Hub

Surgical Insight Hub (SIH) is a medical education website for surgical trainees. It provides surgical learning notes, operative guides, a multiple-choice question (MCQ) bank, an MCQ Arena with SHARP debriefs, and other study resources.

**Live site:** https://surgicalinsighthub.pages.dev

## Project contents

- Static HTML, CSS, and JavaScript frontend served from the repository root.
- MCQ content and browser-side study tools in `js/` and `compiled_mcqs/`.
- Clinical notes and operative guides in `notes/`.
- Python and JavaScript utilities for extracting, validating, and enriching MCQs.
- GitHub Actions workflows in `.github/workflows/`.

## Run locally

The static site has no frontend build step. From the repository root, run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Python pipeline scripts may need the dependencies listed in `requirements.txt`:

```bash
python3 -m pip install -r requirements.txt
```

Individual scripts may also require provider credentials. Supply those through environment variables or your CI platform's secret store; never commit credentials or local `.env` files.

## Contributions

Bug reports and focused improvements are welcome through GitHub issues and pull requests. For changes to educational material, include reliable references and clearly identify content that needs clinical review.

## Licensing and clinical use

There is not yet a repository-wide `LICENSE` file. Although `package.json` lists ISC for the Node package, that does not establish reuse rights for every question, note, image, or other third-party work in this repository. Check ownership and permissions before reusing or redistributing those materials.

SIH is an educational resource, not a substitute for clinical judgment, local protocols, or specialist advice. Verify clinical decisions against current authoritative guidance.
