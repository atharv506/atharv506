<p align="center">
  <img src="assets/code-stream.svg" alt="Atharv. Full-stack and AI developer." width="100%">
</p>

I build full-stack web apps and small AI tools, mostly with React, Node and Python. Right now I'm working on privacy and safety for AI: keeping personal data out of AI prompts, and keeping AI agents from acting on text they were tricked by.

## What I'm building

- **[DPDP Shield](https://github.com/atharv506/dpdp-shield)** – Masks Aadhaar, PAN, UPI IDs, phone and card numbers in English and Hinglish text before it reaches an AI model, then puts the real values back in the reply. A Python library and API, a React website and a Chrome extension for ChatGPT. [Live demo](https://dpdp-shield-demo.onrender.com/)
- **[agent-firewall](https://github.com/atharv506/agent-firewall)** – Stops prompt injection by checking the action, not the text: before an AI agent sends an email, it checks whether you asked for it and where the address came from. Django backend, a web demo with a local SMTP server, and Groq for a real model.
- **[Jobful](https://github.com/atharv506/jobfulSE)** – Upload a CV, pick skill tags and search live job listings in one place. Next.js, FastAPI, Supabase and a Groq LLM that turns a CV into a structured profile.
- **[RECON](https://github.com/atharv506/recon)** – Turns a witness's written description into a face composite. Gemini extracts facial attributes, a prompt builder shapes them and an image model draws the result. Django and React.
- **[SyncNote](https://github.com/atharv506/SyncNote)** – Notes you can share with collaborators, updated in real time. React, Express, MongoDB and Socket.IO.
- **[Student Performance Predictor](https://github.com/atharv506/student_performance_predictor)** – A random forest model that predicts a student's score from study habits, with a Django API and a React front end.

## Tech I use

- **Frontend:** React, Next.js, TypeScript, Vite, Tailwind CSS, Chrome extensions
- **Backend:** Node.js, Express, Django, FastAPI
- **Data:** MongoDB, PostgreSQL (Supabase), Prisma
- **AI and ML:** scikit-learn, pandas, Microsoft Presidio, Gemini, Groq, LangChain
- **Also:** Socket.IO, Docker, Git
