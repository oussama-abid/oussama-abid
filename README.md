<h1 align="center">Oussama Ben Abid</h1>

<p align="center">
  <b>Full-stack developer · Java &amp; Spring Boot · TypeScript · Python</b><br>
  Computer Science Master's student (Software Engineering) at Hochschule Bremen
</p>

<p align="center">
  <a href="https://oussama-ben-abid.me"><img src="https://img.shields.io/badge/Portfolio-oussama--ben--abid.me-0A66C2?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/oussama-ben-abid/"><img src="https://img.shields.io/badge/LinkedIn-Oussama%20Ben%20Abid-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:oussamaabid52@gmail.com"><img src="https://img.shields.io/badge/Email-oussamaabid52%40gmail.com-555555?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I build web applications end to end: data models and REST APIs, event-driven backends, modern frontends, automated tests, CI/CD and deployment. My main stack is **Java with Spring Boot**, **TypeScript with Angular, React and Next.js**, and **Python with FastAPI**, and I enjoy integrating large language models into real applications.

- 🔭 **Currently building** [ShipFlow](https://github.com/oussama-abid/shipflow), an event-driven logistics system with Spring Boot microservices and RabbitMQ
- 🎓 **Next step:** my master's thesis, starting this winter
- 💼 **Open to** working student or part-time roles in software development, in Bremen or remote

## Projects

### 🚚 [ShipFlow](https://github.com/oussama-abid/shipflow) · in progress

Event-driven logistics platform with three Spring Boot microservices. Every status change of a shipment travels reliably through RabbitMQ to the services that need it.

- **Reliable events:** transactional outbox with publisher confirms, so a saved change never loses its event
- **Idempotent consumers and fan-out:** one event reaches a tracking and a notification service, each with its own database; redelivered events are skipped
- **Live and traceable:** timeline changes are pushed with Server-Sent Events, and one correlation ID follows a request through all services
- **Tested and automated:** integration tests against real PostgreSQL and RabbitMQ with Testcontainers, and CI for every service

`Java 25` `Spring Boot 4` `PostgreSQL` `Flyway` `RabbitMQ` `Testcontainers` `Docker` `GitHub Actions`

### 📚 [StudyMind](https://github.com/oussama-abid/studymind) · [live demo](https://studymind-neon.vercel.app)

AI study assistant that answers questions strictly from uploaded lecture material, with page citations.

- **Retrieval-augmented generation** with vector search in PostgreSQL (pgvector)
- **React chat interface** with a PDF viewer for the lecture material
- **Response time reduced from 40 s to 0.6 s** by benchmarking LLM providers
- **CI/CD with 110 automated tests**, deployed to Azure and Vercel

`Python` `FastAPI` `React` `TypeScript` `PostgreSQL` `pgvector` `Docker`

### 📦 [Alashi](https://alashi.online) · live in production

Core system of a cross-border shipping and e-commerce platform, built as a freelancer and still in daily use.

- **Admin dashboard** to manage shipments
- **Shipment tracking** with automated WhatsApp notifications through the Twilio API
- **Invoicing** built into the platform
- Requirements gathered and delivered step by step together with the client

`Laravel` `PHP` `Vue.js` `MySQL` `Twilio API`

### 🏠 [Living Smarter](https://github.com/oussama-abid/living-smarter) · research prototype

Voice assistant for smart homes, built as the prototype for a research paper.

- **Agent orchestrator** based on Google Gemini that turns natural-language commands into device actions through tool calling
- **Voice input** with speech-to-text
- **100 % intent recognition** in 36 test cases, covered by automated tests

`Python` `Google Gemini API` `pytest` `Docker`

### 🩺 [MediBooker](https://github.com/oussama-abid/MediBooker) · [API](https://github.com/oussama-abid/MediBooker-ApI) · team project

Online appointment booking for medical practices.

- **Booking flow with a calendar** in the Angular frontend
- **Admin area** for patients, staff and appointments
- **Real-time updates** over WebSockets when appointments change
- **Node.js API** with data model, JWT authentication and appointment endpoints

`Angular` `TypeScript` `Node.js` `Express` `MySQL` `Socket.IO`

### 🗺️ [Dayventure](https://github.com/oussama-abid/MCI-Nearby-Activity-Finder) · team project

Mobile app that recommends activities nearby, based on location, live weather and group.

- **Interactive map** with activity markers and marker clustering
- **Recommendations** that adapt to the weather and the group
- My part: the app interface and the map in Flutter

`Flutter` `Dart` `Next.js` `Supabase`

### 🎓 [Thesis library](https://github.com/oussama-abid/Intuitiv-Interactiv) · bachelor project

Digital library for theses, built during my bachelor final project at Intuitiv Groupe.

- **Web app** in Vue.js and **mobile app** in Flutter on top of one **Laravel REST API**
- **Approval workflow** for submitted theses

`Laravel` `PHP` `Vue.js` `Flutter` `MySQL`

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,ts,js,angular,react,nextjs,vue,flutter,postgres,mysql,rabbitmq,docker,githubactions,azure,linux&perline=9" alt="Tech stack icons">
</p>

| Area | Technologies |
|---|---|
| **Backend** | Java, Spring Boot, Spring Data JPA, Python, FastAPI, Node.js, Express, Laravel, REST APIs |
| **Messaging** | RabbitMQ, transactional outbox, idempotent consumers, Server-Sent Events |
| **Frontend and mobile** | TypeScript, Angular, React, Next.js, Vue.js, Tailwind CSS, Flutter |
| **Data** | PostgreSQL, Flyway, pgvector, MySQL, Supabase |
| **AI** | Retrieval-augmented generation, vector search, multi-agent systems, tool calling |
| **Testing and DevOps** | JUnit, Testcontainers, pytest, Vitest, Docker, GitHub Actions, Azure, Vercel, Linux |
| **Ways of working** | Scrum, Kanban, pull requests and code reviews, architecture decision records |

## GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=oussama-abid&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=default" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=oussama-abid&layout=compact&langs_count=8&hide_border=true&theme=default" alt="Top languages">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=oussama-abid&hide_border=true&theme=default" alt="GitHub streak">
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=oussama-abid&hide_border=true&area=true&theme=minimal" alt="Contribution graph">
</p>

## Languages

Arabic (native) · German (C1) · French (C1) · English

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=oussama-abid&style=flat-square&color=0A66C2&label=Profile+views" alt="Profile views">
</p>
