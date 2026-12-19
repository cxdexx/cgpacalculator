# FUTO GPA & CGPA Calculator

A single-file, browser-based calculator. The app is in `index.html` and can run locally or be deployed as a static site on Vercel.

## Run

Open `index.html` in a modern browser, or serve the folder locally:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`. No build step, backend, API key, or package installation is required.

## Features

- Manual course and semester entry, editing, and history.
- GPA and CGPA calculations using the FUTO five-point grading scale.
- Browser-local data, JSON backup/import, and CSV export.
- Computer Engineering course-code and credit-unit templates for **Computer Engineering + 300 Level** only.

Templates are suggestions only: they do not add grades or create academic records. Enter grades yourself and save the semester to include it in your history.

## Data and OCR

Records are stored in this browser on this device. Export a JSON backup periodically; clearing browser data may remove saved records. Scanning/OCR is not included in this version and is planned for v0.2.
