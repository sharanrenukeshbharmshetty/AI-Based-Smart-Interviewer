# AI-Based Smart Interviewer (ConfidAI)

[![Frontend Static & Syntax Checks](https://github.com/sharanrenukeshbharmshetty/AI-Based-Smart-Interviewer/actions/workflows/ci.yml/badge.svg)](https://github.com/sharanrenukeshbharmshetty/AI-Based-Smart-Interviewer/actions/workflows/ci.yml)

**ConfidAI** is a browser-based AI Interview Companion designed to simulate technical and HR interviews, build communication confidence, and provide immediate performance feedback.

## Features

- **16 Interview Domains**: Covers Data Structures & Algorithms, Web Development, Data Analytics, Machine Learning, DBMS, Operating Systems, Computer Networks, Java, Python, Cloud Computing, Cybersecurity, Soft Skills & HR, Aptitude & Reasoning, and Mechanical, Civil, and Electrical Engineering.
- **4 Difficulty Levels**: Practice across `Easy`, `Medium`, `Hard`, and `Expert` levels (`16 domains × 4 levels × 30 questions = 1,920` domain questions, plus `20` universal questions).
- **Multi-Language Support**: Select from English (`en-US`), Hindi (`hi-IN`), Kannada (`kn-IN`), German (`de-DE`), and French (`fr-FR`).
- **Voice & Interactive UI**: Uses Web Speech API (`window.speechSynthesis` and speech recognition) alongside an animated interviewer avatar (`Aria`), live interview timer, and real-time confidence/fear indicators.
- **Post-Interview Breakdown**: Summarizes Overall Score, Confidence, Accuracy, Communication, and feedback tips after completing a session.

## Project Structure

- `index.html` — Application screens (loading, login/register/guest access, dashboard, interview room, and results summary).
- `app.js` — Interview flow, domain selection, voice controls, metrics tracking, and feedback generation.
- `questions.js` — Question bank spanning 16 domains and 4 difficulty tiers.
- `styles.css` — Styling and responsive layout.

## Running Locally

Because ConfidAI is a static frontend application, you can run it directly in any modern browser:

1. Clone the repository:
   ```bash
   git clone https://github.com/sharanrenukeshbharmshetty/AI-Based-Smart-Interviewer.git
   cd AI-Based-Smart-Interviewer
   ```
2. Open `index.html` in a browser, or serve the folder locally:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Notes & Browser Support

- **Guest Access:** Click **Continue as Guest** on the login screen to jump directly into domain selection without creating an account.
- **Voice Features:** Uses the browser Web Speech API (`window.speechSynthesis` and speech recognition); modern Chromium-based browsers (Chrome/Edge) provide the most consistent microphone support.
- **CI Checks:** GitHub Actions (`.github/workflows/ci.yml`) validates required static assets and runs `node --check` on `app.js` and `questions.js`.
