# ECSS v11 (212-83) — 300-Question Full Syllabus Practice Suite

A lightweight, single-file interactive practice web app covering the **EC-Council Certified Security Specialist (ECSS v11 / Exam 212-83)** syllabus with **300 original scenario-based and conceptual questions**.

- **Live Site (Safari / Any Browser):** https://phantom7773.github.io/ecss-v11-practice/
- **Local File:** `ecss_v11_300_practice.html` (works 100% offline in Safari)

---

## Syllabus Coverage (300 Questions Total)

The 300 questions are distributed across all 8 ECSS v11 domains and evenly interleaved into **15 batches of 20 questions each** so every batch covers the entire syllabus:

| Syllabus Domain | Questions |
| --- | ---: |
| Network Security Fundamentals | 35 |
| Network Security Controls | 40 |
| Cloud, Wireless, Mobile & IoT Security | 35 |
| Data Security, Cryptography & Monitoring | 40 |
| InfoSec & Ethical Hacking Fundamentals | 30 |
| Threats, Attacks & Countermeasures | 55 |
| Penetration Testing | 25 |
| Computer Forensics & Data Acquisition | 40 |
| **Total** | **300** |

---

## How to Use

### 1. Open the Quiz
- **Online:** Visit https://phantom7773.github.io/ecss-v11-practice/ in Safari (Mac or iPhone).
- **Offline (Mac Safari):**
  ```zsh
  open -a Safari ecss_v11_300_practice.html
  ```
  Or double-click `ecss_v11_300_practice.html` in Finder.

### 2. Practice in 20-Question Batches (`B1`–`B15`)
1. Select any batch (`B1` to `B15`) from the left sidebar.
2. Tick an option (**A**, **B**, **C**, or **D**) for each of the 20 questions.
3. Click **Check Batch Score (20 Qs)** to grade that batch immediately:
   - Shows your batch score out of 20, percentage, and **70% ECSS pass benchmark** status (`14/20`).
   - Displays a domain-by-domain score summary for that batch.
   - Highlights correct answers in green, incorrect choices in red, and reveals concise explanations under every question.
4. Use **Reset This Batch** if you want to clear and retake a specific 20-question set, or **Next 20 →** to continue.

### 3. Evaluate All 300 Questions (`Evaluate All 300`)
Click **Evaluate All 300** in the top bar (or batch footer) at any time to view your full evaluation report:
- **Overall KPIs:** Grand total out of 300, accuracy % on attempted questions, wrong/unanswered counts, and overall 70% exam-readiness verdict.
- **Portion Breakdown by Syllabus Domain:** Progress bars and accuracy percentages for all 8 ECSS v11 domains so you can spot weak areas quickly.
- **Batch-by-Batch Table:** Scores and pass/fail status across all 15 batches with one-click **Open** links.
- **Incorrect & Unanswered Review:** Filterable list of missed or blank questions with correct answers, explanations, and direct links back to their batch.

### 4. Auto-Save & Print / Export as PDF
- **Auto-Save:** Your selected answers and checked batches are automatically saved in Safari's `localStorage`, so refreshing or reopening keeps your progress.
- **Save as PDF:** Click **Print / Save PDF** in the top bar (or press `Cmd + P` in Safari) to export the active batch or the full evaluation report as a clean PDF.
- **Start Fresh:** Click **Reset All** in the top bar to clear all 300 answers and start over.

---

## Repository Files
- `index.html` — GitHub Pages entry point for the 300-question practice suite.
- `ecss_v11_300_practice.html` — Identical standalone HTML file for offline Safari use.
- `README.md` — Setup and usage instructions.
