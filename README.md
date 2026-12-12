# Hi, I'm David 👋

**Junior Backend Developer · Python** (Flask · FastAPI · PostgreSQL · REST APIs)
📍 Sacramento area, CA · ✅ U.S. Work Authorized (EAD) · 🟢 Open to work: remote, hybrid or on-site

I'm a career changer building real, deployed, tested projects while I look for my first developer role. Before tech, I spent years in sales at telecom companies in Peru, so I'm used to understanding users, communicating clearly and focusing on results.

**What I focus on:** REST APIs with Flask and FastAPI · relational databases in PostgreSQL, MySQL and SQLite · SQL transactions and data modeling · input validation and error handling · authentication (bcrypt + JWT) · automated tests with pytest and CI on GitHub Actions · Git workflow with pull requests and code reviews.

📄 **[Download my resume (PDF)](https://portfolio-bay-nine-59.vercel.app/cv.pdf)** · 💼 [LinkedIn](https://www.linkedin.com/in/jdavidjimenez)

---

## 🛠️ Tech Stack

**Backend**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy%20%2F%20SQLModel-D71F00?style=flat&logo=sqlalchemy&logoColor=white)

**Testing & tools**
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

**Front end (working knowledge)**
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

---

## ⭐ Featured: SacHealth OS

🔗 **[Live Demo](https://sachealth-os.onrender.com)** · [API Docs](https://sachealth-os.onrender.com/docs) · [Code](https://github.com/coderblockch/sachealth-os)

Full-stack HealthTech prototype: a rule-based clinical triage engine (CDSS) plus a bed-management dashboard, designed around ER bottlenecks. Staff sign in (bcrypt-hashed passwords, JWT) to update beds; one FastAPI service serves both the REST API and the Tailwind/JavaScript dashboard. **43 pytest tests**, GitHub Actions CI and CodeQL on every pull request.
**Stack:** Python, FastAPI, SQLModel (SQLite, PostgreSQL-ready), JWT, pytest, JavaScript, Tailwind CSS, Render
**Try it:** `demo@sachealth.dev` / `sachealth-demo` (public demo account, fake data). The free instance may take up to a minute to wake up.

---

## 🚧 In Progress

### 🚗 Car Rental API (Flask + PostgreSQL)
Backend for a car rental company, built from scratch: a PostgreSQL schema with users, cars and a rentals cross table, seed data for 100 records, and SQL scripts for every business operation. Renting and returning a car run inside **transactions**, so the rental and the car's status never get out of sync. Next step: a Flask REST API with filters on every column.
**Stack:** Python, Flask, PostgreSQL, SQL transactions
🔗 [Code](https://github.com/coderblockch/duad-exercises/tree/car-rental/flask/car-rental)

### 🛒 MerCart
Grocery delivery backend for Latin America, starting in Santa Marta, Colombia. Stores publish products with price and stock; customers fill a cart and place orders; *mercateros* deliver them (v2). Currently designing the PostgreSQL data model.
**Stack:** Python, Flask, PostgreSQL
🔗 [Code](https://github.com/coderblockch/mercart)

---

## 🚀 More Projects

### ✅ Task Manager REST API (Flask)
Full CRUD API with JSON storage and strict input validation. Code review found edge cases like `null` values, text ids, booleans passing as integers and negative ids; all of them now return `400 Bad Request` instead of a `500` or corrupted data.
**Stack:** Python, Flask, REST, curl/Postman
🔗 [Code](https://github.com/coderblockch/duad-exercises/tree/myproject/flask/task-crud)

### 💰 Finance Tracker
Multi-user personal finance web app: register and sign in, record income and expenses by category, and see your balance, recent activity, and monthly/category summaries with a chart. Server-rendered with Flask and Jinja2, SQLite via SQLAlchemy, hashed passwords, and **19 pytest tests**.
**Stack:** Python, Flask, SQLite (SQLAlchemy), pytest, HTML/CSS, Chart.js
🔗 [Live Demo](https://finance-tracker-kln2.onrender.com) · [Code](https://github.com/coderblockch/finance-tracker-flask)

### 📊 Crypto Dashboard
Live cryptocurrency price dashboard with user accounts (Firebase Auth), price-history charts, USD/EUR switch, and 60-second auto-refresh.
**Stack:** JavaScript (ES modules), CoinGecko REST API, Chart.js, Firebase Auth & Firestore, HTML/CSS
🔗 [Live Demo](https://coderblockch.github.io/crypto-dashboard/) · [Code](https://github.com/coderblockch/crypto-dashboard)

### 💼 Portfolio
My personal developer portfolio, built with the Next.js App Router and TypeScript.
**Stack:** Next.js, TypeScript, React, Tailwind CSS
🔗 [Live Site](https://portfolio-bay-nine-59.vercel.app) · [Code](https://github.com/coderblockch/portfolio)

### 🎓 DUAD Bootcamp Exercises (Lyfter)
My bootcamp coursework, reviewed by senior developers through pull requests: Python fundamentals, OOP, data structures (stack, deque, binary tree), Big O analysis, 31 `unittest` tests, HTTP/API fundamentals with Postman, SQL (MySQL, SQLite, PostgreSQL, PL/pgSQL transactions) and Flask REST APIs.
**Stack:** Python, Flask, SQL (PostgreSQL, MySQL, SQLite), unittest, Postman
🔗 [Code](https://github.com/coderblockch/duad-exercises)

### 🧩 Earlier front-end projects
[QuipuCash](https://github.com/coderblockch/QuipuCash) (crypto news and prices with Chart.js) · [JavaScript Mini Projects](https://github.com/coderblockch/javascript-mini-projects) (to-do list, weather app, number game)

---

## 📈 GitHub Stats

![David's GitHub Stats](https://github-readme-stats.vercel.app/api?username=coderblockch&show_icons=true&theme=default&hide_border=true&count_private=true)

---

## 📫 Contact

- 📧 [jdavidjimenezq@gmail.com](mailto:jdavidjimenezq@gmail.com)
- 💼 [linkedin.com/in/jdavidjimenez](https://www.linkedin.com/in/jdavidjimenez)
- 🌐 [Portfolio](https://portfolio-bay-nine-59.vercel.app)
- 📄 [Resume (PDF)](https://portfolio-bay-nine-59.vercel.app/cv.pdf)
- 🗣️ Spanish (native) · English (intermediate, improving daily)

*Looking for a junior backend or internship role. Let's build something together.*
