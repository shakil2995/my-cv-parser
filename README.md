# My CV Parser

A resume screening tool that runs entirely in the browser. Paste a job description, drop in a batch of CVs (PDF, DOCX or a ZIP of them), and get a ranked list of candidates. Matched skills are highlighted in each document, and you can accept, reject or star candidates and export the result to CSV.

**Live app:** https://shakil2995.github.io/my-cv-parser/

> **Privacy:** every file is parsed and scored locally in your browser. No CV or candidate data is uploaded to a server.

## Features

- **Job description extraction.** Paste a JD and the app pulls out skills from a built-in knowledge base of about 350 skills and aliases. Skills under "requirements" get a higher weight than "nice-to-have" ones, and likely disqualifiers are suggested.
- **Custom criteria.** Add your own skills with weights from 1 to 10, pick from category presets (Frontend, Backend, DevOps, Mobile, QA, Data & AI, Cloud, Soft Skills), and mark any skill as a ⭐ must-have.
- **Disqualifiers.** Keywords that reject a candidate outright, or soft penalties that subtract points. An optional "Bangladeshi only" location rule is also available.
- **Bulk upload.** Accepts `.pdf`, `.docx` and `.zip` files, including subfolders inside a ZIP. Only the first 10 pages of each PDF are parsed, to keep memory use down.
- **Candidate insights.** Contact details (email, phone with BD operator, LinkedIn, GitHub), estimated years of experience with study years excluded, seniority level, and location.
- **Highlighted viewer.** The PDF is rendered with pdf.js and matched skills are overlaid in green, disqualifiers in red. Press <kbd>h</kbd> to switch the highlights off.
- **Triage.** A passing-threshold slider (default 60%), filter tabs (All / Shortlisted / Rejected / Starred), search, sorting, and manual overrides.
- **CSV export.** Scores, coverage, experience, contact details, must-have status, matched and missing skills, and the final decision.

## How scoring works

```
Match score = 70% weighted skill coverage + 30% skill depth (frequency) − soft penalties
```

- **Coverage:** the share of your skills found in the CV, weighted by each skill's importance and its category.
- **Depth:** how often matched skills appear, on a logarithmic scale so that repeating a keyword many times doesn't inflate the score.
- A candidate is **Rejected**, whatever their score, if they miss a must-have, hit a disqualifier, or fail the location rule.

## Quick start

Requires Node.js 20 or newer.

```bash
npm install
npm run dev        # http://localhost:4300
```

| Script            | Description                     |
| ----------------- | ------------------------------- |
| `npm run dev`     | Start the Vite dev server (port 4300) |
| `npm run build`   | Production build into `dist/`   |
| `npm run preview` | Serve the production build      |
| `npm run lint`    | Run ESLint                      |

## Keyboard shortcuts

| Key | Action | Key | Action |
| :-: | ------ | :-: | ------ |
| <kbd>k</kbd> / <kbd>↓</kbd> | Next candidate | <kbd>h</kbd> | Toggle highlights |
| <kbd>j</kbd> / <kbd>↑</kbd> | Previous candidate | <kbd>i</kbd> | Toggle inspector |
| <kbd>a</kbd> | Accept / shortlist | <kbd>c</kbd> | Open criteria setup |
| <kbd>r</kbd> | Reject | <kbd>/</kbd> | Focus search |
| <kbd>s</kbd> / <kbd>f</kbd> | Star | <kbd>?</kbd> | Show shortcuts |
| <kbd>Esc</kbd> | Close dialog | | |

## Project structure

```
src/
├── App.jsx                      # Main UI: setup modal, candidate list, inspector
├── components/
│   └── PdfHighlightViewer.jsx   # pdf.js renderer with skill/disqualifier overlays
└── utils/
    ├── documentParser.js        # PDF / DOCX / ZIP text extraction
    ├── jdExtractor.js           # Skill knowledge base + JD parsing
    ├── scoring.js               # Token matching and match score calculation
    ├── experienceDetector.js    # Years of experience and seniority
    ├── contactExtractor.js      # Email, phone, BD operator detection
    ├── locationExtractor.js     # Location and residency detection
    ├── linkExtractor.jsx        # Clickable links in CV text
    └── highlightRanges.js       # Text ranges for highlighting
```

**Stack:** React 19, Vite 7, Tailwind CSS 4, pdf.js, mammoth (DOCX), JSZip, lucide-react.

## Deployment

Every push to `master` or `main` builds the app and deploys it to GitHub Pages through `.github/workflows/deploy.yml`. Vite uses `base: './'`, so the build also works from any static host or subfolder.

## Limitations

- Scanned or image-only PDFs have no selectable text, so they score 0%. Review them in the viewer and decide manually.
- Skill matching is keyword and alias based, not semantic.
- The location and phone heuristics are tuned for Bangladesh.

## More documentation

See [USAGE_GUIDE.md](./USAGE_GUIDE.md) for a detailed walkthrough of every feature, plus answers to common questions.
