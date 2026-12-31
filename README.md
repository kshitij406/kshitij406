<div align="center">

# Kshitij Jha
**CS student · backend builder · occasional diver**

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-000000?style=for-the-badge&logoColor=white)](https://kshitijj.me/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kshitij-jha2006)
[![Letterboxd](https://img.shields.io/badge/LETTERBOXD-00C030?style=for-the-badge&logo=letterboxd&logoColor=white)](https://letterboxd.com/Kxitiz_)
[![X](https://img.shields.io/badge/@kxitiz__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/kxitiz_)
[![Email](https://img.shields.io/badge/EMAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kshitij.j615@gmail.com)
[![Buy Me a Coffee](https://img.shields.io/badge/BUY%20ME%20A%20COFFEE-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=000000)](https://buymeacoffee.com/kshitijj)

</div>

---

## About Me

- Second-year Computer Science (Year in Industry) student at the University of Kent
- Two software internships, three hackathon wins as team lead, and paid client work on the side
- I build backend systems in Python, Java and SQL
- I would rather read the stored procedure than trust the ORM
- The work I'm proudest of started with noticing something small that was wrong
- I have a diving licence, which has nothing to do with software but feels worth mentioning

> My [portfolio](https://kshitijj.me/) gives each project its own page with a working demo beside the write-up: a scam checker you can paste your own message into, a coast guard patrol game, an import that loses punches until you fix its index, a Go deadlock you can untangle, and a Godot platformer that runs in the browser.

---

## Skills

<div align="center">

[![Languages & Frontend](https://skillicons.dev/icons?i=cs,ts,js,py,go,java,react,nextjs,html&perline=9)](https://skillicons.dev)
[![Tools & Backend](https://skillicons.dev/icons?i=dotnet,nodejs,docker,sqlite,git,github,githubactions,linux&perline=9)](https://skillicons.dev)

</div>

**Also:** Oracle Database and PL/SQL · SQL Server and stored procedures · Firebase · SAP HANA · Dapper · Prisma · React Native (Expo) · IIS · Tailscale · Sanity CMS

**AI tooling:** Ollama · Qwen3 · Gemma · Claude Code

---

## Experience

**Software Developer Intern, Imatic Technologies Limited, Dar es Salaam** *(Jun 2026 to Sep 2026)*

Built the attendance module for SmartERP, the company's ERP product, in Next.js
and SQL Server within a four-person team. It is now in user acceptance testing.
Designed the 8-table schema and made it multi-company, so one deployment serves
several client companies. Found that the clock-in import was silently discarding
2,478 of 14,888 real records, and fixed it with a corrected unique index. A full
month of data (49 employees, 13,487 records) now processes with no failures in
about 1.5 seconds. Also built the same 9-endpoint API in C#/.NET 8 and in Node.js
so the team could pick a stack on evidence instead of opinions.

**Software Developer Intern, CubeStone Consulting, Dar es Salaam** *(Jan 2026 to Mar 2026)*

Worked in the owner's existing fleet management REST API, in C# with Dapper
against SAP HANA (about 40 endpoints). Added bearer-token login and per-employee
permissions, then delivered the React Native app once the API was in place.

**CEO and Co-founder, Black Reef** *(2026 to now)*

A software studio in Mauritius started by the five of us who won Finnovate with
FraudLens. We build websites, mobile apps and custom software for businesses,
at a price agreed before any work starts.

**Freelance Full-Stack Developer** *(2026 to now)*

Paid client sites: [Sultan Mauritius](https://sultanmauritius.com), a bilingual
e-commerce site, and [Country Materials](https://countrymaterial.com), a
corporate site with an ERP catalogue sync. Both Next.js and Sanity CMS.

---

## Awards

| | |
| --- | --- |
| **Winner, Island Innovation Challenge 2026** | Oracle Academy hackathon. Team lead of five. Built Sunny Side Up: the database, the API and the first map. |
| **Winner, Life Powered by TECH 2026** | 24-hour mobile app hackathon in Mauritius. Team lead of five. Built the backend and live tracking for Travelio. |
| **Winner, Finnovate Hackathon 2026** | Team lead of five. Built FraudLens AI. |
| **Judge's Choice, Build with Gemma** | Team lead of five. Built BlueNet: Ocean Watch. |
| **5th of 10 finalists, Huawei Tech Arena UK 2026** | Team of two. Built an AI agent that plays a 48-month career simulation. |
| **2nd Place, Game of Code 2026** | 12-hour hackathon in Mauritius, 54 teams. Team lead of four. Built Towards Recovery, a private first check for addiction that a counsellor reviews. |
| **1st Runner-Up, Middlesex Speed Coding 2026** | 6 of 13 sequential problems, equal to the best of any team. |
| **Oracle Academy** | Database Foundations certificate. |

---

## Things I have built

| Project | Stack | What it is |
| --- | --- | --- |
| [Sunny Side Up](https://kshitijj.me/work/sunny) | Oracle Spatial, PL/SQL, ORDS | Rooftop solar calculator for Mauritius. Pick a house on a satellite map and see what panels would do for its bill, worked out inside the database from 75,025 building outlines. Won the Island Innovation Challenge 2026. |
| [FOI Request Tracker](https://github.com/kshitij406/foi_request_tracker) | Python, FastAPI, SQLite | Works out the 20-working-day legal deadline for Freedom of Information requests, skipping bank holidays in every UK nation. Status workflow, audit history, 36 tests. |
| [FraudLens AI](https://fraudlens.site) | Node.js, Next.js, Ollama | Scam checker for messages, links and emails in English, French and Kreol Morisien, with a published Chrome extension. A deterministic rule engine with about 70 signal codes owns the verdict, so the model only reads language and cannot decide outcomes alone. 631 backend tests. |
| [Travelio](https://kshitijj.me/work/travelio) | Flutter, Firebase | Crowdsourced bus tracking for Mauritius, built in 24 hours. I built the backend and live tracking. Won Life Powered by TECH 2026. |
| [BlueNet: Ocean Watch](https://kshitijj.me/work/bluenet) | Gemma, function calling | Illegal fishing triage for Mauritius's 2.3 million square kilometres of sea, patrolled by three boats. Code flags vessels that go dark, and a Gemma agent investigates and ranks the cases. |
| [TCP](https://github.com/kshitij406/TCP) | Go | A concurrent chat server on raw TCP. Goroutine per client, mutex-guarded state. Most of the value came from debugging deadlocks and map races by reasoning through the model. |
| [FleetManagementApi](https://github.com/kshitij406/FleetManagementApi) | C#, .NET 8, Dapper, MySQL | A public MySQL rebuild of the CubeStone fleet API: 25 endpoints, Controller, Service and Repository layers, xUnit and Moq tests. |
| [capital.com-metal-trading-bot](https://github.com/kshitij406/capital.com-metal-trading-bot) | Python | Metals CFD bot. EMA crossover with RSI confirmation and ATR stops, stopping criteria fixed in advance so I could not move them later. |
| [polymarket-weather-bot](https://github.com/kshitij406/polymarket-weather-bot) | Python | Blends weather ensembles into one distribution and only logs a prediction when its edge over the market is large enough. Scores its own calibration. |
| [career-bot](https://github.com/kshitij406/career-bot) | Python, GitHub Actions | Scans public ATS APIs and job-alert emails every 6 hours, scores new placement roles against my CV with an LLM, and posts the strong matches to Discord. Never auto-applies. |
| [VendingMachine](https://github.com/kshitij406/VendingMachine) | Python | Tkinter GUI over a multithreaded socket server and SQLite. The brief asked for far less than this. |
| [RecordStore](https://github.com/kshitij406/RecordStore) | JS, XSLT | A record store where scraped data becomes XML and XSLT does the work a framework would normally hide. |

---

## Education

- **University of Kent**, BSc (Hons) Computer Science with a Year in Industry *(2026 to 2029)*
- **Middlesex University Mauritius**, BSc Computer Science (Systems Engineering), Year 1 *(2025 to 2026)*. First in every graded module.
- **Middlesex University Mauritius**, a year of BSc Psychology

---

## Currently

- Second year of BSc Computer Science at the University of Kent
- Looking for a 12-month placement from summer 2027, in software engineering, consulting or technology

---

## GitHub Stats

<div align="center">

![GitHub Streak](https://streak-stats.demolab.com?user=kshitij406&theme=dark&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=ffffff)

</div>
