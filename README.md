# Midas Core — JPMorgan Chase Advanced Software Engineering Forage

<img width="1108" height="786" alt="image" src="https://github.com/user-attachments/assets/913b5278-b22d-4aff-a79b-15047e84cae9" />

A simplified banking transaction system built with Spring Boot, Kafka, H2, and Java Persistence API(JPA). The application processes transactions through a Kafka message queue, validates them against business rules, integrates with an external Incentive API, persists records to a database, and exposes REST endpoints for balance retrieval.

> [!NOTE]
> I used Claude AI occasionally to help explain concepts and assist with some implementation/debugging parts of the project. However, this README reflects my own understanding of the architecture, workflow, and technologies used throughout.

---

## 1. Quick Start
 
### Set JAVA_HOME
 
**PowerShell:**
```powershell
$env:JAVA_HOME = "C:\Path\To\Your\Java17"
```
 
**Command Prompt:**
```cmd
set JAVA_HOME=C:\Path\To\Your\Java17
```
 
**Mac/Linux:**
```bash
export JAVA_HOME=/path/to/java17
```
 
### Start the Incentive API (required for Tasks 4–5)
 
```bash
java -jar .\services\transaction-incentive-api.jar
```
 
### Run Tests (in a separate terminal)
 
```bash
.\mvnw.cmd test -Dtest=TaskFiveTests
```
 
---

## 2. Tech Stack

- **Java 17** + **Spring Boot 3.2.5**
- **Apache Kafka** (embedded via Spring Kafka Test) for asynchronous message processing
- **H2** in-memory database with **Spring Data JPA** / Hibernate ORM
- **RestTemplate** for external API integration
- **Maven** (wrapper) for build management

---

## 3. System Architecture

<img width="833" height="771" alt="image" src="https://github.com/user-attachments/assets/73f1b3ea-5928-4675-995e-394a488d2646" />

---

## 4. Task Breakdown

| Task | Objective | What I Built |
|------|-----------|-------------|
| **1** | Set up the Spring Boot project with all required dependencies | Added 7 Maven dependencies — Spring Data JPA, Spring Web, Spring Kafka, H2, and test libraries |
| **2** | Integrate Kafka so Midas Core can receive incoming transactions from a message queue | `KafkaListener` component that subscribes to the `trader-updates` topic and deserializes JSON messages into `Transaction` objects |
| **3** | Add a database layer to validate and persist transactions, enforcing business rules (sender/recipient exist, sufficient balance) | `TransactionRecord` entity with `@ManyToOne` relationships, `TransactionRepository`, and validation logic in `DatabaseConduit` |
| **4** | Connect to an external Incentive API that returns bonus amounts for valid transactions | `Incentive` POJO, `RestTemplateConfig` bean, and incentive integration in `DatabaseConduit` — recipient gets the bonus, sender doesn't lose it |
| **5** | Expose a REST endpoint so users can query their account balance | `BalanceController` with `GET /balance?userId=X` on port 33400 |

---

## 5. User POV — Transaction Flow

<p align="center">
<img width="510" height="752" alt="image" src="https://github.com/user-attachments/assets/3d53870b-90b0-4fa4-8451-86e653e38247" />
</p>

---

## 6. Challenges Faced

### 1. Kafka SerializationException (Task 2)
Kafka kept throwing a `ClassCastException` and I couldn't figure out why at first. Turns out Spring Boot defaults to `StringSerializer`, but the producer was sending `Transaction` objects. Had to configure `JsonSerializer` / `JsonDeserializer` and add `spring.json.trusted.packages` in `application.yml`.

### 2. Kafka Consumer Missing All Messages (Task 2)
Even after fixing serialization, the consumer got zero messages. The issue was `auto.offset.reset` defaulting to `latest`, so the consumer only looks for new messages after it connects. But the test producer had already sent all 22 messages by then. Changing it to `earliest` so it replays from the start fixed it.

---

## 7. Main Takeaways

This project taught me way more about backend engineering than my previous full-stack projects did.
 
**Kafka** — I didn't know about message queues or how they were used before this. After implementing the Kafka consumer and debugging issues like consumer offsets and serialization, I got a much better feel for how message queues work and why they're useful for decoupling services.
 
**H2 & JPA** — H2 is a lightweight in-memory database that runs inside the application (no external setup needed), and JPA is a framework that lets you interact with the database using Java objects instead of writing raw SQL. This gave me a good idea of how databases and ORM work in Spring Boot. Writing `@ManyToOne` relationships and using `CrudRepository` showed me how JPA handles the SQL under the hood, and I liked how you can swap from H2 to PostgreSQL just by changing a config line — no Java code changes needed.

**Architectural decisions** — Task 5 had an interesting discussion about whether to add the balance endpoint to Midas Core or spin up a new service. A separate service would be cleaner since Midas Core's main job is processing transactions, not serving user queries. But the feature was small enough that the extra deployment overhead wasn't worth it. The decision was to keep it in Midas Core for now, and split it out later if more endpoints are needed. Made me appreciate that there isn't always a "correct" architecture — it depends on context, and "good enough now, refactor later" is a valid choice.

Overall, the most useful thing was just seeing how all these pieces (Kafka, database, external API, REST endpoint) connect in a real pipeline.

---
