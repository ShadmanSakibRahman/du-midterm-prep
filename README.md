# DU PMICS — InfoSec & Cryptography Midterm Prep

**Live site:** https://shadmansakibrahman.github.io/du-midterm-prep/

A study companion I put together while preparing for my Information Security & Cryptography midterm in the Professional Masters in Information & Cyber Security programme at Dhaka University. The first three class slide decks cover a lot of ground — CIA triad, threat modelling, the cyber kill chain, classical ciphers, DES, AES, real-world breaches — and I wanted one place where everything sits together, in the format the actual exam uses.

## What's in it

- **10 likely exam questions** written in the standard DU paper format: five questions, answer any three, each worth 10 marks, broken into 2–3 sub-questions. These are the topics I think are most likely to show up based on the slide emphasis.
- **40 MCQs** with instant feedback and an explanation under every option, so wrong answers actually teach you something instead of just being marked red.
- **A clean, focused reading view** — dark theme, monospace body text, no clutter, works fine on phone or laptop the night before the exam.

## Why I built it

Reading through three PDFs the morning of the exam is rough. Having the questions, the answer rationale, and a quick MCQ drill in one tab made revision a lot less painful for me, and I figured classmates sitting the same paper might want the same thing.

Not affiliated with the university — just a student's revision notes shared publicly.

## Running it locally

It's a single static `index.html` with no build step. Open the file in a browser, or:

```bash
python -m http.server 8000
```

then visit `http://localhost:8000`.

## Author

Shadman Sakib Rahman — DU PMICS student.
