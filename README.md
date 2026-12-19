# Xazova — KTU AI Study Friend

**Xazova** is an AI research and study-helper chatbot for **KTU (APJ Abdul Kalam Technological University) B.Tech engineering students**, built by **Razin Ahammed**, Artificial Intelligence & Data Science student, Class of 2030, Eranad Knowledge City Technical Campus, Manjeri, Malappuram, Kerala.

> Xazova — your AI study friend.

## What Xazova does

1. **Understands the student** — scheme (2024/2019), semester, branch, subject/course code, and module.
2. **Researches KTU material** — official KTU syllabus and model papers, plus public KTU notes and previous-year question paper (PYQ) collections students already use (for example KTUNotes, KTUSpecial, KTUOnline, and college digital libraries).
3. **Identifies important questions** — repeated and high-weightage questions from previous papers, module by module.
4. **Teaches in simple English** — clear answers with sources, short notes, practice quiz, and revision points. Malayalam/Manglish support is planned.
5. **Predicts exam topics** — analyses previous papers for repeated topics and module weightage, then ranks topics **High / Medium / Low chance** with evidence years. A prediction from past patterns, never a guarantee.

## Try the website prototype

Open `index.html` in a browser. The current public prototype:

- Builds targeted KTU research searches (notes, PYQ, syllabus, official KTU, important questions, video classes) from the student's scheme/semester/branch/subject/module.
- Creates a simple study plan.
- Runs the exam-prediction ranking locally: paste previous-paper topics with years and Xazova ranks likely topics.

The full AI chat version (live web research + AI answers) needs a backend that keeps the AI API key secret, with rate limits and a privacy page. That is the next build phase; the API key must never be placed in this repository or in frontend code.

## Rules Xazova follows

- Cite sources; summarise in its own words instead of copying textbooks or full papers.
- If a previous paper cannot be found online, say so — never invent one.
- Link to the official KTU portal for protected question papers; do not bypass KTU's protection.
- For exam preparation and learning — not for cheating in a live exam.
- AI can make mistakes; always verify with the syllabus and teacher.

## Roadmap

- [x] Name and audience: Xazova for KTU engineering students
- [x] Public website prototype (research links, study plan, prediction ranking)
- [ ] AI chat backend with secret API key, rate limits, and source citations
- [ ] Live KTU notes/PYQ research inside the chat
- [ ] Malayalam + English (Manglish) answers
- [ ] Saved chats and study-notes help
- [ ] Installable web app (PWA), then Google Play / App Store after web users exist

## About the builder

Razin Ahammed — Artificial Intelligence & Data Science, Class of 2030.
GitHub: https://github.com/razinahammedtt
LinkedIn: https://www.linkedin.com/in/razin-ahammed-6804bb416/
