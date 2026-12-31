# Hi, I'm Fabián 🇵🇾

**Senior software engineer. I build AI agents with the same care I give to payment systems.**

For 10+ years I've worked on payment and insurance systems in Paraguay and the US, where a duplicate request or a lost message has real consequences. Now I bring those habits to AI: **the model proposes, the code decides, and a person approves what matters.**

[LinkedIn](https://www.linkedin.com/in/fabianskier/) · Asunción, Paraguay · Spanish and Guaraní (native), English (professional)

## Featured: Sales Agent

<a href="https://fabianskier.github.io/sales-agent/en/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fabianskier/sales-agent/main/site/public/capturas/pendiente-dark.png">
    <img src="https://raw.githubusercontent.com/fabianskier/sales-agent/main/site/public/capturas/pendiente-light.png" alt="Sales Agent: a chat in Spanish on the left and the priced order, waiting for confirmation, on the right">
  </picture>
</a>

Shops order by chat, in everyday Spanish. The agent finds the products and prepares the order, but prices, stock and permissions always come from tested code, and nothing is ordered until a person presses Confirm. It is a demo with invented data.

- **Agent loop written by hand**, with no agent framework, on the Claude API.
- **Measured, not guessed:** 26 of 30 on conversations never used to tune it. The target was 90%, and the docs explain what failed.
- **Cheap to run:** USD 0.00075 per message on average, with a daily spending limit.

Python · FastAPI · PostgreSQL · React · Claude · Langfuse

**[Watch the two-minute video and read the docs](https://fabianskier.github.io/sales-agent/en/)** · [Code](https://github.com/fabianskier/sales-agent)

## More projects

| Project | What it does | Built with |
|---|---|---|
| **[perfect-fit](https://github.com/fabianskier/perfect-fit)** | Step-by-step tutorial, in English and Spanish, to build a RAG and find out why it fails: how to measure answers, trace each step and catch what the model adds on its own. | Python · Ollama · Langfuse |
| **[subtitulos](https://github.com/fabianskier/subtitulos)** | Chrome extension that changes the English captions of video lessons to Spanish, a little ahead of the video, with a model that runs locally. | JavaScript · Chrome Extensions · Ollama |
| **[courier](https://github.com/fabianskier/courier)** | Delivers webhooks reliably: retries, signatures and a record of every attempt. Its MCP server lets an AI agent find out why a delivery failed. | Elixir · Phoenix · PostgreSQL · React · MCP |
| **[smelt](https://github.com/fabianskier/smelt)** | Gives a coding task to Claude Code in an isolated workspace, runs fixed checks on the result, and asks a person before merging. | Elixir · Claude Code · OpenSpec |
| **[dealhound](https://github.com/fabianskier/dealhound)** | Terminal agent that looks for the cheapest way to buy in Paraguay, with a model that runs locally. A learning project, in progress. | TypeScript · Ollama |

## Selected work for employers

The code is private, so here is what I built.

| System | What it does | Built with |
|---|---|---|
| **Payments API Hub** | One entry point for a platform with **~2.4M transactions a month**. New products plug in without touching the core. | Java · Spring Boot · Kong · DynamoDB |
| **Webhook notifications** | Delivers payment events with retries for up to 24 hours, a full audit trail and manual resend. | AWS Lambda · Step Functions · SQS · EventBridge |
| **Cross-border QR payments** | QR integrations for Argentina, Bolivia, Colombia and Peru. | Java · Spring Boot |
| **Insurance data pipeline** | Brings data from many formats into one system, through a small language built with Elixir metaprogramming. | Elixir · GenStage · GraphQL · React |

## What I work with

- **AI:** agents, RAG, tool calling, evals, MCP, Claude API, Langfuse
- **Backend:** Java, Spring Boot, Elixir, Phoenix, Python, FastAPI, Ruby on Rails
- **Frontend:** TypeScript, React, GraphQL
- **Data and cloud:** PostgreSQL, DynamoDB, Kafka, AWS, Kubernetes, Docker

## Let's talk

If you want to take an AI integration to production, or you work on payments and distributed systems, write to me on [LinkedIn](https://www.linkedin.com/in/fabianskier/).
