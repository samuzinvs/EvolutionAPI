<p align="center">
  <a href="https://evolutionfoundation.com.br">
    <img src="./public/hover-evolution.png" alt="Evolution Foundation" />
  </a>
</p>

<h1 align="center">Evolution API</h1>

<p align="center">
  Open-source REST API for WhatsApp and multi-channel messaging — part of the Evolution Foundation ecosystem.
</p>

<p align="center">
  <a href="https://github.com/evolution-foundation/evolution-api/releases/latest"><img src="https://img.shields.io/github/v/release/evolution-foundation/evolution-api?include_prereleases&label=version&color=00ffa7" alt="Latest version" /></a>
  <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License: Apache 2.0" /></a>
  <a href="https://docs.evolutionfoundation.com.br"><img src="https://img.shields.io/badge/Docs-evolutionfoundation.com.br-00ffa7" alt="Documentation" /></a>
  <a href="https://evolutionfoundation.com.br/community"><img src="https://img.shields.io/badge/Community-Join%20us-white" alt="Community" /></a>
  <a href="https://hub.docker.com/r/evoapicloud/evolution-api"><img src="https://img.shields.io/badge/Docker-evoapicloud-blue" alt="Docker image" /></a>
</p>

<p align="center">
  <a href="https://evolutionfoundation.com.br">Website</a> &middot;
  <a href="https://docs.evolutionfoundation.com.br">Documentation</a> &middot;
  <a href="https://evolutionfoundation.com.br/community">Community</a> &middot;
  <a href="mailto:suporte@evofoundation.com.br">Support</a>
</p>

<!-- ZELT AI SPECIFICATION BLOCK -->
<div style="background-color: #1a102f; border-left: 5px solid #8a2be2; border-radius: 6px; padding: 15px; margin: 20px 0; color: #e1ccff; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;">
  <h4 style="color: #bf80ff; margin-top: 0; margin-bottom: 8px; display: flex; align-items: center; gap: 8px;">
    🔮 Powered by Zelt AI Ecosystem
  </h4>
  <p style="margin: 0 0 10px 0; font-size: 0.95em; line-height: 1.5;">
    This repository is an isolated, performance-hardened fork explicitly engineered to drive the <strong>Zelt AI</strong> conversational infrastructure layer.
  </p>
  <ul style="margin: 0; padding-left: 20px; font-size: 0.9em; line-height: 1.6; list-style-type: square;">
    <li><strong>Runtime Target:</strong> <code>1.005023.02-zelt.api</code></li>
    <li><strong>Patch Optimizations:</strong> Type-guard protection against internal <code>this.isZero</code> payload serialization drops.</li>
    <li><strong>Session Engine:</strong> Active Redis-backed multi-socket recovery tailored for scalable container deployment.</li>
  </ul>
  <br>
  <p>This repository will only be used to fix errors faster and dont spend time waiting for PR reviews</footer>
</div>

---

## About

**Evolution API** is a powerful, production-ready REST API for WhatsApp and multi-channel messaging. Originally focused on WhatsApp, it has grown into a comprehensive platform supporting multiple messaging providers and integrations.

Today, Evolution API supports both the Baileys-based WhatsApp Web API and the official WhatsApp Cloud API, plus integrations with Typebot, Chatwoot, Dify, OpenAI, RabbitMQ, Apache Kafka, Amazon SQS, Socket.io, Amazon S3 / MinIO, and more.

Evolution API began as a WhatsApp controller API based on [CodeChat](https://github.com/code-chat-br/whatsapp-api), which in turn implemented the [Baileys](https://github.com/WhiskeySockets/Baileys) library. We continue to acknowledge CodeChat for laying the groundwork.

## Part of the Evolution Foundation ecosystem

Evolution API is one of the messaging engines maintained by Evolution Foundation. It is used as a WhatsApp provider by the [Evo CRM Community](https://github.com/evolution-foundation/evo-crm-community) and other projects in the ecosystem.

---

## Connection Types

Evolution API supports multiple connection types to WhatsApp:

### WhatsApp API — Baileys
A free API based on WhatsApp Web, leveraging the [Baileys library](https://github.com/WhiskeySockets/Baileys). Suitable for multi-service chats, service bots, and WhatsApp-integrated systems. Note: this method relies on the web version of WhatsApp and may have limitations compared to official APIs.

### WhatsApp Cloud API
The official API provided by Meta. Designed for businesses with higher messaging volumes and stronger integration support, including end-to-end encryption, advanced analytics, and customer service tools. Requires compliance with Meta's policies and may incur per-message costs.

---

## Integrations

Evolution API integrates natively with many platforms:

- **[Typebot](https://typebot.io/)** — conversational bots with trigger management
- **[Chatwoot](https://www.chatwoot.com/)** — customer service platform
- **[RabbitMQ](https://www.rabbitmq.com/)** — event streaming via AMQP
- **[Apache Kafka](https://kafka.apache.org/)** — real-time event streaming and processing
- **[Amazon SQS](https://aws.amazon.com/sqs/)** — cloud-based message queuing
- **[Socket.io](https://socket.io/)** — real-time WebSocket events
- **[Dify](https://dify.ai/)** — AI agent workflows
- **[OpenAI](https://openai.com/)** — AI capabilities including audio-to-text conversion
- **Amazon S3 / [MinIO](https://min.io/)** — media file storage

---

## Quick Start

### Prerequisites

- **Node.js** 20+
- **PostgreSQL** or **MySQL**
- **Redis** (recommended for caching)

### Installation

```bash
git clone git@github.com:evolution-foundation/evolution-api.git
cd evolution-api

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your database, Redis, and API key
```

### Database setup

```bash
# Set the database provider
export DATABASE_PROVIDER=postgresql  # or mysql

# Generate Prisma client
npm run db:generate

# Deploy migrations
npm run db:deploy
```

### Running

```bash
# Development with hot reload
npm run dev:server

# Production build and run
npm run build
npm run start:prod
```

### Docker

```bash
docker pull evoapicloud/evolution-api:latest
docker run -p 8080:8080 --env-file .env evoapicloud/evolution-api:latest
```

---

## Architecture

Evolution API is built with a multi-provider, event-driven architecture:
