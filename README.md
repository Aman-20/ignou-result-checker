<div align="center">

# 🎓 IGNOU Result Checker

**One place to check your IGNOU grade card and assignment/practical status, with marks, estimated percentage, and a downloadable result.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?logo=vercel)
![License](https://img.shields.io/badge/License-[MIT]-green)


![Screenshot](public/image.webp)

</div>

---

## The Problem

IGNOU students have to visit separate pages to check their grade card and their assignment/practical status. The results are plain tables with no percentage, and there is no easy way to save them. This app brings everything into one clean, mobile-friendly view that students can download and share.

## Features

- **Unified view:** grade card plus assignment/practical status from a single enrolment number and programme code
- **Course-wise marks:** assignment, lab, and term-end scores for each course
- **Estimated percentage:** per course and overall, using the 30% assignment + 70% term-end weighting
- **Visual fail indicators:**
  - 🔴 Term-end theory below 40 is shown in red (fail)
  - 🟠 Assignment or lab marks below 40 are shown in amber
- **Export:** download the result as a **PNG** or **PDF**
- **Responsive:** works on mobile and desktop
- **Privacy-first:** no login, and no student data is stored on the server

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite |
| Export | html2canvas (PNG), jsPDF (PDF) |
| Backend | Vercel Serverless Functions (proxy) |
| Tooling | oxlint, custom parser/API test scripts |
| Hosting | Vercel |

## How It Works

IGNOU's servers block direct requests from the browser (CORS), so the app routes requests through its own serverless proxy:

```
Browser  ──►  /api/isms, /api/gradecard  ──►  IGNOU servers
(React)       (Vercel serverless proxy)       (HTML responses)
   ▲                                                │
   └────────  parsed & calculated result  ◄─────────┘
```

1. The user submits their enrolment number and programme code.
2. The serverless functions in `api/` forward the request to IGNOU. In development, `vite.config.js` does the same job.
3. The service layer handles requests and retries.
4. Parsers in `utils/` turn IGNOU's HTML responses into structured data.
5. The marks calculator computes per-course and overall percentages and flags failing components.
6. The UI renders the result, which can be exporte

## Getting Started

**Prerequisites:** Node.js 20.19 or newer

```bash
git clone https://github.com/Aman-20/ignou-result-checker.git
cd ignou-result-checker
npm install
npm run dev
```


## Deployment

1. Push the project to GitHub.
2. Import the repo in [Vercel](https://vercel.com) and click **Deploy**.

No environment variables are needed.

## Project Structure

```
api/                 Serverless functions (IGNOU proxy)
scripts/             Test scripts
src/
├── components/      UI components
├── config/          Footer text, contact links, notes (siteInfo.js)
├── services/        IGNOU requests and retries
└── utils/           Parsers, marks calculation, PNG/PDF export
```

## Customisation

| What | Where |
|---|---|
| Contact details, notes, fallback programme list | `src/config/siteInfo.js` |
| Pass marks | `TERM_END_PASS_MARK`, `COMPONENT_PASS_MARK` in `src/utils/calc.js` |
| Colours | CSS variables at the top of `src/index.css` |


## Disclaimer

This is an independent, unofficial project and is not affiliated with IGNOU. Percentages are **estimates** based on the 30/70 weighting. Always refer to IGNOU's official website for authoritative results.

## Contributing

Feedback and contributions are welcome. Open an issue to discuss a change, or submit a pull request.

---

*Built for IGNOU students.* ❤️