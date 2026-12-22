<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&pause=1000&color=0EA5E9&center=true&vCenter=true&width=620&lines=Senior+Full-Stack+Engineer;Building+software+with+AI+agents;Guardrails+%C2%B7+Governance+%C2%B7+Human+review;Clarity+is+kindness." alt="Senior Full-Stack Engineer · Building software with AI agents · Guardrails, governance, human review · Clarity is kindness." />
</p>

### Hi, I'm Kevin, a senior full-stack engineer based in Cali, Colombia.

I have 12 years of experience building production software, and since 2019 I've worked remotely for U.S. and Canadian companies. Today I work full stack, and I focus on how AI agents can build production software without lowering its standards. Native Spanish, professional English.

I care about software that is clear, maintainable, and accountable to the people who depend on it.

---

### How I engineer with AI

I use AI agents in client work and in my own projects, and they write much of my code. My job is to design the system, set the rules they work under, and answer for what ships.

- **Agentic AI:** I split a feature into independent tasks and run coding agents on them in parallel, each on its own branch. Recurring workflows become [written skills](https://github.com/KsCorrales/taskmaster-ai-directed/tree/master/.claude/commands) that any agent can follow, and MCP servers connect them to the tools they need.
- **AI guardrails:** instructions can be ignored, so the rules that matter run as code. In my own projects, an agent can't finish while types, lint or tests fail, can't cross the boundaries between modules, and has to ask before it searches the web.
- **AI governance:** agents work from written decisions, with a clear order for when two sources disagree. A person approves every merge and deployment, and AI-generated assets go into a provenance log.
- **AI engineering:** I build tools on top of LLM APIs, with a model chosen per task, structured outputs, prompt caching and hard spending limits.
- **AI-assisted development:** in client work I brought Cursor, Claude and Copilot into daily development, which cut boilerplate time by about 40% and shortened code review cycles.

---

### What I've delivered

- **Performance:** improved a U.S. client's platform by 70%, measured with Core Web Vitals, through SSR optimization, code splitting and smaller bundles.
- **Migrations:** helped modernize two large platforms, one of them with 60% faster load times, and led a full-stack migration that cut initial page load by 45%.
- **Real-time:** led a WebRTC video calling feature with group calls of up to 8 people, screen sharing and its own signaling server.
- **Foundations:** set up design tokens, component standards and testing guidelines for a shared design system, and brought a platform to WCAG 2.1 AA.

---

### Featured work

**Clair**: *U.S. fintech, through Curotec*<br>
Clair gives employees access to the wages they have already earned before payday. I work full stack on the internal tool its teams use to monitor every area of the business, from employers and user accounts to repayments and fraud.

- **Visibility:** I bring data from several backend services into one place, such as identity verification metrics by employer and bank-linking attempts by user, so teams don't have to piece it together.
- **Customer care:** I show what triggered each repayment and which account it came from, so agents can explain it to the user.
- **Automation:** I automated the handling of certain returned bank payments, backed by automated tests, to cut manual work.
- **AI in the workflow:** I build with AI coding agents day to day, and my changes go through pull requests.

**Trader Interactive**: *online vehicle marketplaces, through Forte Group*<br>
Senior full-stack engineer on a platform-wide frontend migration. I helped shape the component patterns, defined how the frontend consumes backend data, and started the shared design system. I also set up error monitoring with CloudWatch and tightened pull request standards to reduce recurring incidents.

**Ensemble Travel**: *travel platform, through CBTW*<br>
Led a full-stack migration and owned the system design from end to end: content flow, API contracts, caching and the patterns the team adopted. I also mentored another senior developer across the frontend and backend.

**[synaptriage](https://github.com/KsCorrales/synaptriage)**: *support ticket triage with machine learning*<br>
A full-stack app that predicts ticket priority in background jobs, so users never wait on the model. It uses a custom SDK for SynapCores with token caching, retries and typed errors.

---

### What I work with

**AI**<br>
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=claude&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgcm9sZT0iaW1nIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHRpdGxlPk9wZW5BSTwvdGl0bGU%2BPHBhdGggZD0iTTIyLjI4MTkgOS44MjExYTUuOTg0NyA1Ljk4NDcgMCAwIDAtLjUxNTctNC45MTA4IDYuMDQ2MiA2LjA0NjIgMCAwIDAtNi41MDk4LTIuOUE2LjA2NTEgNi4wNjUxIDAgMCAwIDQuOTgwNyA0LjE4MThhNS45ODQ3IDUuOTg0NyAwIDAgMC0zLjk5NzcgMi45IDYuMDQ2MiA2LjA0NjIgMCAwIDAgLjc0MjcgNy4wOTY2IDUuOTggNS45OCAwIDAgMCAuNTExIDQuOTEwNyA2LjA1MSA2LjA1MSAwIDAgMCA2LjUxNDYgMi45MDAxQTUuOTg0NyA1Ljk4NDcgMCAwIDAgMTMuMjU5OSAyNGE2LjA1NTcgNi4wNTU3IDAgMCAwIDUuNzcxOC00LjIwNTggNS45ODk0IDUuOTg5NCAwIDAgMCAzLjk5NzctMi45MDAxIDYuMDU1NyA2LjA1NTcgMCAwIDAtLjc0NzUtNy4wNzI5em0tOS4wMjIgMTIuNjA4MWE0LjQ3NTUgNC40NzU1IDAgMCAxLTIuODc2NC0xLjA0MDhsLjE0MTktLjA4MDQgNC43NzgzLTIuNzU4MmEuNzk0OC43OTQ4IDAgMCAwIC4zOTI3LS42ODEzdi02LjczNjlsMi4wMiAxLjE2ODZhLjA3MS4wNzEgMCAwIDEgLjAzOC4wNTJ2NS41ODI2YTQuNTA0IDQuNTA0IDAgMCAxLTQuNDk0NSA0LjQ5NDR6bS05LjY2MDctNC4xMjU0YTQuNDcwOCA0LjQ3MDggMCAwIDEtLjUzNDYtMy4wMTM3bC4xNDIuMDg1MiA0Ljc4MyAyLjc1ODJhLjc3MTIuNzcxMiAwIDAgMCAuNzgwNiAwbDUuODQyOC0zLjM2ODV2Mi4zMzI0YS4wODA0LjA4MDQgMCAwIDEtLjAzMzIuMDYxNUw5Ljc0IDE5Ljk1MDJhNC40OTkyIDQuNDk5MiAwIDAgMS02LjE0MDgtMS42NDY0ek0yLjM0MDggNy44OTU2YTQuNDg1IDQuNDg1IDAgMCAxIDIuMzY1NS0xLjk3MjhWMTEuNmEuNzY2NC43NjY0IDAgMCAwIC4zODc5LjY3NjVsNS44MTQ0IDMuMzU0My0yLjAyMDEgMS4xNjg1YS4wNzU3LjA3NTcgMCAwIDEtLjA3MSAwbC00LjgzMDMtMi43ODY1QTQuNTA0IDQuNTA0IDAgMCAxIDIuMzQwOCA3Ljg3MnptMTYuNTk2MyAzLjg1NThMMTMuMTAzOCA4LjM2NCAxNS4xMTkyIDcuMmEuMDc1Ny4wNzU3IDAgMCAxIC4wNzEgMGw0LjgzMDMgMi43OTEzYTQuNDk0NCA0LjQ5NDQgMCAwIDEtLjY3NjUgOC4xMDQydi01LjY3NzJhLjc5Ljc5IDAgMCAwLS40MDctLjY2N3ptMi4wMTA3LTMuMDIzMWwtLjE0Mi0uMDg1Mi00Ljc3MzUtMi43ODE4YS43NzU5Ljc3NTkgMCAwIDAtLjc4NTQgMEw5LjQwOSA5LjIyOTdWNi44OTc0YS4wNjYyLjA2NjIgMCAwIDEgLjAyODQtLjA2MTVsNC44MzAzLTIuNzg2NmE0LjQ5OTIgNC40OTkyIDAgMCAxIDYuNjgwMiA0LjY2ek04LjMwNjUgMTIuODYzbC0yLjAyLTEuMTYzOGEuMDgwNC4wODA0IDAgMCAxLS4wMzgtLjA1NjdWNi4wNzQyYTQuNDk5MiA0LjQ5OTIgMCAwIDEgNy4zNzU3LTMuNDUzN2wtLjE0Mi4wODA1TDguNzA0IDUuNDU5YS43OTQ4Ljc5NDggMCAwIDAtLjM5MjcuNjgxM3ptMS4wOTc2LTIuMzY1NGwyLjYwMi0xLjQ5OTggMi42MDY5IDEuNDk5OHYyLjk5OTRsLTIuNTk3NCAxLjQ5OTctMi42MDY3LTEuNDk5N1oiLz48L3N2Zz4%3D)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat&logo=cursor&logoColor=white)

**Frontend**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-0F0F11?style=flat&logo=angular&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=flat&logo=nuxt&logoColor=white)

**Backend and data**<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat&logo=firebase&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)

**Cloud and testing**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?style=flat&logo=cypress&logoColor=black)

---

### Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat)](https://www.linkedin.com/in/kscorrales/)

<sub><i>Clarity is kindness.</i></sub>
