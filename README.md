# IITM GenAI Week Wise Questions

An unofficial, student-created question portal for Introduction to Deep Learning and Generative AI in the IIT Madras BS in Data Science and Applications. It has question PDFs with answer keys for Weeks 1–12, an interactive PDF reader and a topic guide for each week.

Live site: https://shiva-yadav-ds.github.io/intro-dl-and-genai-WeekWise-Pyq/

## Content

- 262 questions from 12 exams (quizzes and end-term exams, 2025 to 2026), each placed in its syllabus week.
- Newest exam first inside every week; original question numbers are kept.
- A question repeated across papers is kept once. See `GenAI_weekwise_question_mapping.md` for the source papers, every repeat left out and the notes printed in the PDFs.

## Files

- `output/pdf/Introduction_to_Generative_AI_week_N_QP.pdf`: the week PDFs.
- `source/tex/Introduction_to_Generative_AI_week_N_QP.tex` and `source/template.tex`: LaTeX sources (built with XeLaTeX; the question images are kept outside this repository).
- `scratch.html`: the PDF reader; every answer stays covered until it is scratched.
- `seo-config.json`: week topics, question counts and descriptions.

After changing a PDF, update `PDF_VERSION` in `app.js`, the `?v=` links and counts in the week pages, then run:

```sh
python3 scripts/check-site.py
node scripts/test-viewer.cjs
```

## Local preview

```sh
python3 -m http.server 8000
```

Curated by Shiva (25f1000035). Not affiliated with IIT Madras.
