![Akansh Tiwary — Backend engineering and applied AI](./assets/profile/architecture.svg)

I’m a final-year Computer Science and Engineering student at Lovely Professional University. I build full-stack applications with a focus on how a request crosses services, how a transfer reaches the ledger, and how an AI answer can be grounded in source material.

I also led HackWithVertos, a 36-hour hackathon with 700+ participants, and co-invented a patented IoT cushion for respiratory monitoring.

## Technical expertise

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./Skills_Animation_Dark.gif">
    <img src="./Skills_Animation_White.gif" width="370" alt="A rotating sphere of technology logos">
  </picture>
</p>

| Area | Technologies and practices |
| --- | --- |
| Languages | C++, Python, JavaScript, TypeScript, C |
| Backend & architecture | Node.js, Express, REST APIs, microservices, JWT authentication |
| AI & agent workflows | LangChain, retrieval-augmented generation, multi-agent systems and multi-LLM orchestration (exploring) |
| Databases & messaging | MongoDB, Redis, BullMQ, RabbitMQ |
| DevOps & cloud | Docker, Jenkins |
| Frontend | React |
| Tools & platforms | Git, GitHub, Postman, Netlify, Vercel |

## Featured projects

### [ServiQ · Local services marketplace](https://github.com/AkanshtTiwary/ServiQ-Local-Services-Marketplace)

A marketplace in development for customers and local service professionals. An Express gateway routes requests to authentication, profile and booking services. The mail service consumes RabbitMQ messages so the authentication service can hand off one-time-password delivery.

**Built with** TypeScript, Express, MongoDB, RabbitMQ and React. [Explore the gateway and services →](https://github.com/AkanshtTiwary/ServiQ-Local-Services-Marketplace/tree/HEAD/serviq-backend/services)

### [Backend Ledger · Double-entry accounting API](https://github.com/AkanshtTiwary/Backend-Ledger)

An accounting prototype that models a transfer as a debit to the sender and an equal credit to the recipient. The controller writes the entries in one MongoDB transaction and looks up repeat requests by idempotency key. The account model calculates balances from credits minus debits.

**Built with** JavaScript, Node.js, Express and Mongoose. [Read the transfer controller →](https://github.com/AkanshtTiwary/Backend-Ledger/blob/HEAD/src/controllers/transaction.controller.js)

**Also built** [FreakyTravellers](https://github.com/AkanshtTiwary/FreakyTravellers), a budget-aware trip planner with route optimization and Razorpay integration.

## GitHub activity

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AkanshtTiwary/AkanshtTiwary/refs/heads/output/stats-dark.svg"><img src="https://raw.githubusercontent.com/AkanshtTiwary/AkanshtTiwary/refs/heads/output/stats-light.svg" width="350" alt="GitHub contribution statistics"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AkanshtTiwary/AkanshtTiwary/refs/heads/output/top-langs-dark.svg"><img src="https://raw.githubusercontent.com/AkanshtTiwary/AkanshtTiwary/refs/heads/output/top-langs-light.svg" width="350" alt="Top languages in my public repositories by code size"></picture>
</p>

[Contribution calendar](https://github.com/AkanshtTiwary?tab=overview) · [Public repositories](https://github.com/AkanshtTiwary?tab=repositories)

## Currently exploring

My [PDF question-answering project](https://github.com/AkanshtTiwary/RAG-Based-Mini-PDF-Question-Answering-Chatbot) retrieves relevant passages before asking a model to answer. I’m familiar with LangGraph and am exploring how agents can share that context and decide which model to call next.

## Connect

[Email](mailto:akanshtiwary2k05@gmail.com) · [LinkedIn](https://www.linkedin.com/in/akansh-tiwary2526) · [Portfolio](https://portfolio-omega-sepia-67.vercel.app)
