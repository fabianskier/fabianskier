## 👋 About me
 
I build the part of software that **can't afford to fail**: moving money.
 
For 10+ years I've worked on payment and insurance systems in Paraguay and the US. My focus is backends where a duplicate request, a slow dependency, or a lost message has real consequences, so I design for **idempotency, retries, and graceful failure** from day one.
 
I'm also an early adopter of **AI-assisted, specification-driven development**: I write the spec and acceptance criteria first, let AI agents help with code, tests and docs, and **review every change as a human**.
 
## 🏗️ Selected work
 
> Most of my work is for employers, so the code is private. Here is what I built, and the thinking behind it.
 
| Project | What it does | Stack |
|---|---|---|
| **Payments API Hub** | One REST entry point for a platform processing **~2.4M transactions/month**. Each product (QR, payment links, online payments, checkout) is exposed as *product + action + workflow*, so new products plug in **without touching the core**. | Java · Spring Boot · Kong · DynamoDB · New Relic |
| **Webhook notification service** | Reliable delivery of payment events: exponential-backoff retries for **up to 24 h**, a full audit trail of every attempt, manual resend, and per-merchant payload filters. | AWS Lambda · Step Functions · SQS · EventBridge · DynamoDB |
| **Cross-border QR payments** | QR integrations for **Argentina, Bolivia, Colombia and Peru**, built with hexagonal architecture. | Java · Spring Boot |
| **Insurance data pipeline** | Ingests data from many formats into one system, driven by a **DSL built with Elixir metaprogramming**. Includes a React + TypeScript frontend over GraphQL. | Elixir · GenStage · Phoenix · React · Absinthe |
 
### 🔍 How a webhook delivery works (simplified)
 
```mermaid
flowchart LR
    A[Payment event] --> B{Merchant rules:<br/>send this payload?}
    B -- no --> X[Skip + audit]
    B -- yes --> C[Deliver to merchant]
    C -- 2xx --> D[(Audit: delivered)]
    C -- fail --> E[Wait: exponential backoff]
    E --> F{Still inside<br/>retry window?}
    F -- yes --> C
    F -- no --> G[(Audit: gave up)]
    G -. manual resend .-> C
```
 
Every attempt is recorded, so support can always answer: *"Did the merchant get this event, and when?"*
 
## 🧰 Tech stack
 
<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white">
  <img alt="Elixir" src="https://img.shields.io/badge/Elixir-4B275F?logo=elixir&logoColor=white">
  <img alt="Phoenix" src="https://img.shields.io/badge/Phoenix-FD4F00?logo=phoenixframework&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
  <img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?logo=graphql&logoColor=white">
  <img alt="Ruby on Rails" src="https://img.shields.io/badge/Rails-CC0000?logo=rubyonrails&logoColor=white">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white">
</p>
<p>
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E">
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="DynamoDB" src="https://img.shields.io/badge/DynamoDB-4053D6?logo=amazondynamodb&logoColor=white">
  <img alt="Kong" src="https://img.shields.io/badge/Kong-003459?logo=kong&logoColor=white">
</p>
<b>Architecture:</b> microservices · event-driven systems · hexagonal architecture · idempotency · circuit breaker & bulkhead · observability
 
## 🤖 How I work with AI
 
1. **Spec first**: clear requirements and acceptance criteria before any code.
2. **Agent assists**: AI helps generate code, tests and documentation.
3. **Human reviews everything**: nothing ships without my review.
## 🌎 Languages
 
Spanish (native) · Guaraní (native) · English (professional working proficiency)
 
## 📫 Let's talk
 
If you're building something in **payments, fintech or distributed systems**, I'd love to hear about it.
Reach me on [LinkedIn](https://www.linkedin.com/in/fabianskier/).
 
