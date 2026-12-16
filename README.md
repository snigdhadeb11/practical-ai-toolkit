# Practical AI Toolkit

[Open the live demo](https://snigdhadeb11.github.io/practical-ai-toolkit/)

Two browser tools for everyday work with unstructured text. Use the built-in examples to try both without sharing personal information.

| Tool | What it does |
| --- | --- |
| **Bug Report Coach** | Organizes product QA notes into steps, expected and actual behavior, and environment. It flags missing fields as questions and copies the result as Markdown for a GitHub issue. |
| **Job Application Evidence Mapper** | Compares job requirements against résumé or project notes, quotes the closest matching line, and highlights weak or missing evidence. |

## Run locally

Open `index.html` in a browser. Clipboard access depends on browser permissions. The hosted demo is served over HTTPS.

## How it works

The coach extracts explicitly labeled fields and numbered steps. The mapper normalizes terms, applies a small alias dictionary, and ranks evidence by shared keywords. It can miss paraphrases and cannot verify that an applicant meets a requirement. Treat matches as prompts for review.

Both tools run entirely in the browser. They use rule-based text processing without a model API, accounts, storage, or uploads.
