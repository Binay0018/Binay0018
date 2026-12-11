<h1 align="center">Hi 👋, I'm Binay Kumar Pal</h1>

<h3 align="center">Full Stack Developer · AI/ML · Blockchain · System Design</h3>
<p align="center"><i>Final-year B.Tech CSE (IoT &amp; Cyber Security) · Mumbai, India</i></p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&pause=1000&color=6366F1&center=true&vCenter=true&width=600&lines=Full+Stack+Developer+(MERN);Designing+scalable+systems;Building+AI+%2B+Blockchain+solutions;Open+to+fresher+SDE+%2F+Full+Stack+roles" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/binay-kumar-pal-000426269/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:YOUR_EMAIL@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=Binay0018&label=Profile+views&color=6366f1&style=flat" alt="Profile views" />
  <img src="https://img.shields.io/badge/Status-Open%20to%20Work-22c55e?style=flat" />
</p>

---

## 🧑‍💻 About Me

```js
const binay = {
  role: "Full Stack Developer (Fresher)",
  education: "B.Tech CSE — IoT & Cyber Security",
  location: "Mumbai, India 🇮🇳",
  stack: ["React", "Node.js", "Express", "MongoDB", "PostgreSQL"],
  exploring: ["System Design", "Real-time Systems", "AI Agents", "Solidity"],
  currentlyBuilding: "LinkedIn Clone — scalable social platform",
  funFact: "I draw the architecture diagram before writing the first line of code",
};
```

- 🔭 Building production-style full-stack apps with a focus on **scalability, security, and clean architecture**
- 🧠 Integrating **LLMs (Gemini)** and **ML models** into real products
- ⛓️ Writing and testing **Solidity** smart contracts with Hardhat
- 🎯 Looking for **fresher Full Stack / SDE roles**

---

## 🏗️ System Design

I treat every project as a system, not just a codebase. Here's the high-level architecture behind my **LinkedIn Clone**:

```mermaid
flowchart LR
    U[👤 Client<br/>React + Vite] -->|HTTPS| LB[⚖️ Nginx<br/>Load Balancer]
    U <-->|WebSocket| WS[🔔 Socket.io<br/>Notification Service]

    LB --> API1[🟢 Node/Express<br/>API Server 1]
    LB --> API2[🟢 Node/Express<br/>API Server 2]

    API1 & API2 --> AUTH[🔐 JWT Auth<br/>Middleware]
    API1 & API2 --> CACHE[(⚡ Redis<br/>Cache + Sessions)]
    API1 & API2 --> DB[(🍃 MongoDB<br/>Users · Posts · Connections)]
    API1 & API2 --> CDN[☁️ Cloud Storage<br/>Images / Media]

    API1 & API2 -->|publish events| Q[📨 Message Queue]
    Q --> WS
```

### Design decisions

| Concern | Approach | Why |
|---------|----------|-----|
| **Scalability** | Stateless API servers behind a load balancer | Scale horizontally by adding instances |
| **Performance** | Redis caching for feeds & profiles | Cuts repeated DB reads on hot data |
| **Real-time** | WebSockets (Socket.io) for notifications | Push updates instead of polling |
| **Decoupling** | Event queue between API and notifications | Slow consumers don't block requests |
| **Security** | JWT auth, bcrypt hashing, rate limiting, input validation | Protects against brute force & injection |
| **Data modelling** | Indexed MongoDB collections, paginated feeds | Fast queries as data grows |
| **Media** | Files in cloud storage, only URLs in DB | Keeps the database lean |

### Concepts I work with

<p>
  <img src="https://img.shields.io/badge/Load_Balancing-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Caching-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Horizontal_Scaling-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Message_Queues-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Rate_Limiting-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Database_Indexing-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Sharding_%26_Replication-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/CAP_Theorem-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/REST_API_Design-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/WebSockets-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/Microservices-6366F1?style=flat-square" />
</p>

---

## 🛠️ Tech Stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white" />
</p>

**Frontend**
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
</p>

**Backend & Real-time**
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
</p>

**Databases & Caching**
<p>
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
</p>

**AI / ML & Blockchain**
<p>
  <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/Ethereum-3C3C3D?style=for-the-badge&logo=ethereum&logoColor=white" />
  <img src="https://img.shields.io/badge/Hardhat-FFF100?style=for-the-badge&logo=hardhat&logoColor=black" />
</p>

**DevOps & Tools**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white" />
</p>

---

## 🔥 Featured Projects

| Project | What it does | Architecture highlights | Tech | Status |
|---------|--------------|-------------------------|------|--------|
| 🔗 **[LinkedIn Clone](https://github.com/Binay0018)** | Social platform with auth, feed, connections & live notifications | REST API + WebSockets, cached feeds, paginated queries | React, Node.js, MongoDB, Socket.io, JWT | 🚧 Building |
| 🛡️ **[SHEild](https://github.com/Binay0018)** | Women-safety app with AI threat detection & blockchain-verified alerts | ML inference service + on-chain alert log for tamper-proof records | React, Node.js, Solidity, ML | ✅ Live |
| ✈️ **[AI Trip Planner](https://github.com/Binay0018)** | Personalised travel itineraries generated by AI | Prompt-structured LLM output → JSON → UI, Firebase persistence | React, Gemini API, Firebase | ✅ Live |
| 🌾 **[Agri AI](https://github.com/Binay0018)** | Crop disease detection & yield prediction | Flask model-serving API, separate training & inference pipelines | Flask, Python, scikit-learn | ✅ Live |
| 💪 **[FlexFit](https://github.com/Binay0018)** | Smart workout & diet recommendations | Rule + profile based recommendation engine | React, Node.js, MongoDB | ✅ Live |

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Binay0018&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="165" />
  <img src="https://streak-stats.demolab.com?user=Binay0018&theme=tokyonight&hide_border=true" height="165" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Binay0018&layout=compact&theme=tokyonight&hide_border=true" height="140" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Binay0018&theme=tokyo-night&hide_border=true&area=true" width="95%" />
</p>

---

## 🏆 Achievements & Certifications

- 🥇 **Finalist** — Smart India Hackathon (SIH) 2024
- 🤖 **Machine Learning Specialization** — Andrew Ng (DeepLearning.AI / Stanford)
- 🔐 **Cybersecurity Fundamentals** — IBM / Coursera
- ⛓️ **Blockchain Developer Bootcamp** — Ethereum & Solidity

---

## 🌱 Currently

- 📚 Learning: **System Design** (HLD + LLD), Redis, Docker, SQL deep-dive
- 🛠️ Building: LinkedIn Clone with real-time notifications
- 🤝 Open to: Full Stack internships & fresher roles, open-source collaboration

---

<p align="center">⭐ If you find my projects useful, consider giving them a star — it keeps me motivated! 🚀</p>
