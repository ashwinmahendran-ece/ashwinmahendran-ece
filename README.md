<div align="center">

<img src="./assets/header.svg" width="100%" alt="Ashwin Mahendran, Java Backend Developer">

<img src="./assets/typing.svg" alt="Building REST APIs with Spring Boot, handling concurrent bookings, exploring queues and caching">

</div>

I’m a 2026 Electronics and Communication Engineering graduate, trained in Java full-stack development and focused on the backend. I like the problems that appear when requests collide or services fail: **concurrency, idempotency, retries and async processing**.

📍 Bengaluru · Open to backend and software engineering roles

## Featured projects

### 🎟️ [SeatPulse](https://github.com/ashwinmahendran-ece/SeatPulse): event ticketing built to prevent double booking

`Java 21` `Spring Boot 3.5` `MySQL` `Redis` `RabbitMQ` `React + TypeScript` · [Live demo](https://seat-pulse.vercel.app)

- **Contention:** JPA optimistic locking (`@Version`), with conflicting updates returned as `409`
- **Expiring holds:** unpaid seats are released through RabbitMQ TTL and dead-letter queues
- **Safety:** idempotent payment verification with Razorpay, and per-user rate limiting on seat holds
- **Performance and auth:** Redis-cached seat maps and JWT logout through a token blacklist

### 🪝 [HookRelay](https://github.com/ashwinmahendran-ece/HookRelay): webhook delivery engine *(in development)*

`Java 21` `Spring Boot` `Spring Data JPA` `MySQL`

- Fans out each event into a delivery job per subscribed endpoint
- Signs payloads with HMAC-SHA256
- Retries transient failures with capped exponential backoff and jitter
- Designed around worker leases and a dead-letter state

### 🧩 [Java DSA Patterns](https://github.com/ashwinmahendran-ece/java-dsa-patterns)

Java solutions organised by problem-solving pattern, including two pointers and linked lists.

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,mysql,redis,rabbitmq&theme=dark" alt="Java, Spring, Hibernate, MySQL, Redis, RabbitMQ">

<img src="https://skillicons.dev/icons?i=js,html,css,react,git,github,idea,postman&perline=8&theme=dark" alt="JavaScript, HTML, CSS, React, Git, GitHub, IntelliJ IDEA, Postman">

</div>

| Area | Skills |
|---|---|
| **Languages** | Java, SQL, JavaScript |
| **Backend** | Core and Advanced Java, Spring Boot, Spring Data JPA, Hibernate, REST APIs, JWT, JDBC |
| **Data and systems** | MySQL, Redis, RabbitMQ, caching, rate limiting, connection pooling, background workers, async processing |
| **Frontend** | HTML, CSS, JavaScript, React (beginner) |
| **Tools** | Git, GitHub, IntelliJ IDEA, Postman, MySQL Workbench |

## GitHub activity

<div align="center">

<img src="./assets/generated/stats.svg" width="420" alt="GitHub activity totals">
<img src="./assets/generated/streak.svg" width="420" alt="Contribution streak">
<img src="./assets/generated/languages.svg" width="420" alt="Most used programming languages">
<img src="./assets/generated/activity.svg" width="100%" alt="Weekly contributions over the past year">

</div>

## Let’s connect

Find my work on [GitHub](https://github.com/ashwinmahendran-ece?tab=repositories). For questions about a project, open an issue on its repository.

<img src="./assets/footer.svg" width="100%" alt="Thanks for visiting">