<div align="center">

  <br />
  <img src="https://cdn.sanity.io/images/0ww2tgdo/production/cf11212c4bc4a3ecb93a7f1e5e16f7d969cd9882-2533x1407.png" alt="Project Banner" />
  <br />
  <br />

  <div>
    <img alt="React Badge" src="https://img.shields.io/badge/React-4c84f3?style=for-the-badge&logo=react&logoColor=white" />
    <img alt="Tailwind Badge" src="https://img.shields.io/badge/-Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
    <img alt="TypeScript Badge" src="https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6" />
    <img alt="Puter.js Badge" src="https://img.shields.io/badge/Puter.js-181758?style=for-the-badge&logoColor=white" />
  </div>

  <h1 align="center">🤖 AI Resume Analyzer</h1>
  <p align="center">Smart. Fast. Serverless. Empower your job hunt with AI-driven resume insights.</p>

</div>

---

## 📁 Table of Contents

1. ✨ [Introduction](#introduction)
2. 🧠 [Features](#features)
3. 🛠️ [Tech Stack](#tech-stack)
4. 🚀 [Getting Started](#getting-started)
5. 🏧 [Architecture](#architecture)
6. 📌 [Contributing](#contributing)
7. 📄 [License](#license)

---

## <a name="introduction">✨ Introduction</a>

**AI Resume Analyzer** is a full-stack, serverless web application that leverages the power of **React**, **TypeScript**, and **Puter.js** to analyze resumes and generate intelligent job-matching feedback. Whether you're applying to your first internship or leveling up your career, this tool gives you custom feedback, Applicant Tracking System (ATS) scores, and resume optimization tips — all in one slick UI.

---

## <a name="features">🧠 Features</a>

✅ **Seamless authentication**
🔐 Auth is handled entirely client-side via Puter.js—no OAuth setup, no backend headaches.

✅ **Resume Upload & Storage**
📂 Upload your CVs securely to the cloud and access them from anywhere—desktop or mobile.

✅ **AI-Powered Resume Matching**
📄✨ Enter job descriptions and get real-time feedback, match scores, and actionable insights to enhance your resume.

✅ **Modern UI/UX**
🎨 Crafted with Tailwind CSS + shadcn/ui to ensure a beautiful, responsive, and accessible experience.

✅ **Reusable Components**
🧱 Scalable architecture built on component reusability for long-term maintainability.

✅ **Cross-Device Compatibility**
📱 Works perfectly across mobile, tablet, and desktop environments.

✅ **No Backend Required**
🌐 Puter.js brings auth, storage, and AI APIs directly to your browser—zero deployment friction.

---

## <a name="tech-stack">🛠️ Tech Stack</a>

| Tech                   | Description                                                                    |
| ---------------------- | ------------------------------------------------------------------------------ |
| ⚛️ **React**           | Component-based UI library for building scalable interfaces.                   |
| 🌐 **React Router v7** | Modern routing solution for nested layouts, code-splitting, and SSR.           |
| 🧠 **Puter.js**        | A serverless SDK enabling browser-based auth, AI, file storage, and databases. |
| 🎨 **Tailwind CSS**    | Utility-first CSS for building fast and responsive layouts.                    |
| 🔵 **TypeScript**      | Static type checking to supercharge your JS development.                       |
| ⚡ **Vite**            | Lightning-fast dev server and build tool for modern apps.                      |
| 🐻 **Zustand**         | Simple, scalable state management for React without boilerplate.               |

---

## <a name="getting-started">🚀 Getting Started</a>

Clone, install, run, and you’re golden. 🌟

### 📦 Prerequisites

Ensure the following are installed:

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [Git](https://git-scm.com/)

### ⚖️ Installation

```bash
git clone https://github.com/BernieTv/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer
npm install
```

### 🏋️‍♂️ Run the App

```bash
npm run dev
```

Visit `http://localhost:5173` in your browser.

---

## <a name="architecture">🏧 Architecture</a>

The app is architected with scalability and reusability in mind:

```
📁 app
├── components/         # Reusable UI elements (e.g., Navbar, ResumeCard, ATS)
├── lib/                # Utility scripts (pdf2img, puter, etc.)
├── routes/             # Page routes (auth, resume, upload, etc.)
├── root.tsx            # Entry point for the app
├── app.css             # Global styles
├── routes.ts           # Route definitions

📁 constants/           # App-wide constants

📁 public/              # Static assets

📁 types/               # TypeScript type declarations

🔧 Dockerfile           # Docker config
```

> ⚙️ The system leverages modular design and serverless APIs for optimal performance and ease of extension.

---

## <a name="contributing">📌 Contributing</a>

Pull requests are welcome! Feel free to fork the repo and suggest improvements or bug fixes.

> To contribute:
>
> 1. Fork the repo 🍴
> 2. Create your feature branch: `git checkout -b feature/awesome`
> 3. Commit your changes: `git commit -m 'feat: add awesome'`
> 4. Push to the branch: `git push origin feature/awesome`
> 5. Open a PR 🧵

---

## <a name="license">📄 License</a>

This project is licensed under the **MIT License**
