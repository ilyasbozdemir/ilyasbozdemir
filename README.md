<h1 align="center">Hi there, I'm İlyas Bozdemir 👋</h1>
<h3 align="center">Full Stack Developer · Desktop & Extension Engineer · AI-Integrated Systems · Self-Hosted Infra · Software Architect</h3>

<br/>

<p align="center">
  <a href="mailto:bozdemir.ib70@gmail.com">
    <img src="https://img.shields.io/badge/-Email-c14438?logo=Gmail&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/bozdemir-ilyas/">
    <img src="https://img.shields.io/badge/-LinkedIn-0072b1?logo=linkedin&logoColor=white" />
  </a>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=ilyasBozdemir" />
</p>

---

### 🧑‍💻 About Me

- 🔭 I build **full-stack web apps**, **cross-platform desktop apps** (Electron, WinForms), **browser extensions**, and **self-hosted backend infrastructure**
- 🤖 I integrate **LLMs and AI APIs** directly into applications — from code-driven pipelines to AI-powered admin panels that operate autonomously
- ⚙️ I design and operate my own **auth services**, **file storage layers**, **realtime modules**, and **per-project isolated instances** — rather than relying on third-party BaaS platforms
- 🏛️ I apply layered architectural patterns (Onion, Clean, Hexagonal) and design patterns (CQRS, Event Sourcing, Repository, Mediator, and more) across all my projects
- 🧠 I use **each language for what it's best at** — and when needed, I compile languages like Rust or C/C++ to **WebAssembly** to run them inside the JS/TS ecosystem or Node.js runtime at near-native speed
- 📚 I genuinely enjoy **learning new languages** — picking up a new language is something I do for fun, not just necessity; every language teaches a different way to think about problems
- 🛠️ I work across the full spectrum: from pixel-perfect UI and embedded tracking scripts to Kubernetes clusters

---

### 🚀 Core Competencies

#### 🌐 Frontend
![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black&style=flat-square)
![Next.js](https://img.shields.io/badge/-Next.js-000?logo=nextdotjs&logoColor=white&style=flat-square)
![Vue](https://img.shields.io/badge/-Vue.js-4FC08D?logo=vuedotjs&logoColor=white&style=flat-square)
![Preact](https://img.shields.io/badge/-Preact-673AB8?logo=preact&logoColor=white&style=flat-square)
![Svelte](https://img.shields.io/badge/-Svelte-FF3E00?logo=svelte&logoColor=white&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![Redux](https://img.shields.io/badge/-Redux-764ABC?logo=redux&logoColor=white&style=flat-square)
![Sass](https://img.shields.io/badge/-Sass-CC6699?logo=sass&logoColor=white&style=flat-square)

#### 🖥️ Desktop
![Electron](https://img.shields.io/badge/-Electron-47848F?logo=electron&logoColor=white&style=flat-square)
![WinForms](https://img.shields.io/badge/-WinForms-512BD4?logo=dotnet&logoColor=white&style=flat-square)
![React Native](https://img.shields.io/badge/-React_Native-61DAFB?logo=react&logoColor=black&style=flat-square)

#### 🏛️ Architecture & Design Patterns
> I design systems with maintainability and scalability in mind from day one:

**Architectural Styles**
- 🧅 **Onion Architecture** — domain-centric layering, dependency inversion at every boundary
- 🧼 **Clean Architecture** — use-case driven, framework-independent core
- 🔷 **Hexagonal Architecture (Ports & Adapters)** — pluggable infrastructure, testable domain
- 🧱 **Layered Architecture** — structured separation of presentation, business, and data layers
- 🔀 **Microservices** — independently deployable services, per-service databases
- 🌐 **Modular Monolith** — monorepo-scale apps structured as independently evolvable bounded contexts before splitting

**Code Quality & Craft**
- ✍️ **Clean Code** — readable, intention-revealing code where naming, structure, and responsibility boundaries are first-class concerns; code that communicates clearly without needing explanation
- 📏 **SOLID principles** — Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion; applied consistently at every layer, not just cited
- 🚫 **DRY / YAGNI / KISS** — no premature abstractions, no redundant logic, no complexity that doesn't earn its place
- 🔁 **Refactoring discipline** — continuous improvement without changing behavior; treating legacy codebases as opportunities rather than obstacles
- 🧪 **Test-driven mindset** — tests as a design tool that forces clean interfaces and honest boundaries

**Platform-Agnostic Architecture & Shared Core**
> When a system needs to run across multiple platforms — web, desktop, mobile, API — I don't write separate logic for each. I design a **shared core engine** that runs on the server or as a portable module, and each platform connects to it through the most natural interface available:

- 🏛️ **Single source of truth** — business logic, validation rules, and domain models live in one place; no duplication across platforms
- 🔌 **Core exposed as API** — the engine runs server-side or as a local service; web, desktop (Electron/WinForms), and mobile clients each talk to it through HTTP, WebSocket, IPC, or gRPC — whichever fits the platform
- 📱 **Platform-optimized clients** — each client is thin and speaks the platform's native language: React/Next.js for web, Electron + native IPC for desktop, React Native for mobile — but none of them own the logic
- 🔄 **Shared types & contracts** — TypeScript interfaces, protobuf schemas, or OpenAPI specs shared across all clients so a change in the core propagates everywhere without drift
- ⚙️ **Runtime portability** — core modules can be compiled to WASM for in-browser execution, packaged as a native addon for Node.js, or run as a standalone binary; the interface stays the same regardless
- 🧩 **Adapter pattern at platform boundaries** — each platform integration is an adapter, not a fork; swapping or adding a new platform means writing one adapter, not rewriting the system

**Design Patterns**
- 📨 **CQRS** — separate read/write models for complex domains
- 📋 **Event Sourcing** — state derived from an immutable event log
- 🗃️ **Repository Pattern** — abstracted data access, swappable storage backends
- 📣 **Mediator / MediatR** — decoupled request/response pipeline
- 🏭 **Factory & Abstract Factory** — controlled object creation
- 🎭 **Decorator & Strategy** — runtime behavior composition
- 👀 **Observer / Event-Driven** — loose coupling through domain events
- 🔌 **Dependency Injection** — IoC containers across .NET, Node.js, NestJS
- 🔒 **Specification Pattern** — composable, reusable business rule encapsulation
- 🗺️ **Saga Pattern** — distributed transaction management across microservices
- 🔁 **Outbox Pattern** — reliable event publishing with guaranteed at-least-once delivery

**What these patterns enable me to build:**
- 📦 **Replaceable infrastructure** — swap DB, queue, storage provider without touching business logic
- 🔄 **Zero-downtime migrations** — evolve schemas and services independently
- 🧪 **Fully testable cores** — unit test domain logic without any framework or DB dependency
- 🏢 **Multi-tenant SaaS platforms** — isolated data layers, per-tenant config, shared codebase
- 🔍 **Full audit trails** — every state change traceable via event log
- ⚡ **High-throughput read models** — denormalized projections optimized for query performance

#### 🔧 Backend
![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=nodedotjs&logoColor=white&style=flat-square)
![NestJS](https://img.shields.io/badge/-NestJS-E0234E?logo=nestjs&logoColor=white&style=flat-square)
![Express](https://img.shields.io/badge/-Express-000?logo=express&logoColor=white&style=flat-square)
![.NET Core](https://img.shields.io/badge/-.NET_Core-512BD4?logo=dotnet&logoColor=white&style=flat-square)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white&style=flat-square)
![Rust](https://img.shields.io/badge/-Rust-000?logo=rust&logoColor=white&style=flat-square)
![Elixir](https://img.shields.io/badge/-Elixir-4B275F?logo=elixir&logoColor=white&style=flat-square)
![Erlang](https://img.shields.io/badge/-Erlang-A90533?logo=erlang&logoColor=white&style=flat-square)
![GraphQL](https://img.shields.io/badge/-GraphQL-E10098?logo=graphql&logoColor=white&style=flat-square)

#### 🏗️ Platform Engineering & Multi-Tenant SaaS Infrastructure
> I have hands-on experience designing and operating the kind of infrastructure that powers developer platforms and BaaS products — built from scratch, self-hosted, and production-grade:

- 🔐 **Auth layer** — custom authentication service with JWT, OAuth2, session management, role-based access control; isolated per tenant
- 📦 **Storage layer** — self-hosted object storage with S3-compatible APIs, per-tenant bucket isolation, access policy enforcement
- ⚡ **Realtime layer** — WebSocket / pub-sub infrastructure for live data sync across clients, scoped per project instance
- ⚙️ **Edge functions** — lightweight, stateless compute units deployed close to the client; used for auth hooks, webhooks, request transformation, and low-latency custom logic without spinning up a full backend
- 🧩 **Per-tenant instance model** — each customer or project receives its own isolated stack: dedicated database, storage bucket, auth namespace, and runtime config — no shared state between tenants
- 🔌 **Modular service composition** — services are independently deployable and replaceable; a project can opt into only the modules it needs
- 📡 **Internal API gateway** — unified entry point routing traffic to the correct tenant's services, with rate limiting, auth validation, and observability built in
- 🏢 **SaaS platform architecture** — the full stack required to offer infrastructure-as-a-service to end users: provisioning, isolation, billing hooks, usage metering, and tenant lifecycle management

#### 🗄️ Databases & Messaging
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=flat-square)
![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white&style=flat-square)
![Redis](https://img.shields.io/badge/-Redis-DC382D?logo=redis&logoColor=white&style=flat-square)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?logo=mysql&logoColor=white&style=flat-square)
![MSSQL](https://img.shields.io/badge/-SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white&style=flat-square)
![CockroachDB](https://img.shields.io/badge/-CockroachDB-6933FF?logo=cockroachlabs&logoColor=white&style=flat-square)
![Kafka](https://img.shields.io/badge/-Kafka-231F20?logo=apachekafka&logoColor=white&style=flat-square)
![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?logo=rabbitmq&logoColor=white&style=flat-square)
![Elasticsearch](https://img.shields.io/badge/-Elasticsearch-005571?logo=elasticsearch&logoColor=white&style=flat-square)

#### ☁️ DevOps, Cloud & Infrastructure

**Containerization & Orchestration**
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white&style=flat-square)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?logo=kubernetes&logoColor=white&style=flat-square)
![Vagrant](https://img.shields.io/badge/-Vagrant-1868F2?logo=vagrant&logoColor=white&style=flat-square)

**Reverse Proxy, SSL & Routing**
![Nginx](https://img.shields.io/badge/-Nginx-009639?logo=nginx&logoColor=white&style=flat-square)
![Traefik](https://img.shields.io/badge/-Traefik-24A1C1?logo=traefikproxy&logoColor=white&style=flat-square)
![Certbot](https://img.shields.io/badge/-Certbot%20%2F%20Let's%20Encrypt-003A70?logo=letsencrypt&logoColor=white&style=flat-square)

**Self-Hosted PaaS & Deployment Platforms**
> I self-host deployment platforms instead of relying on managed PaaS — full control over infra, zero vendor lock-in:

- 🚀 **Dokploy** — self-hosted Heroku/Render alternative, Docker & Compose deployments
- 🐳 **Portainer** — container management UI for Docker & Kubernetes environments
- 🔁 **Watchtower** — automated container update & redeployment pipelines
- 🌐 **Coolify / Caprover** style self-hosted app platforms for isolated project deployments

**CI/CD**
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?logo=githubactions&logoColor=white&style=flat-square)
![Jenkins](https://img.shields.io/badge/-Jenkins-D24939?logo=jenkins&logoColor=white&style=flat-square)
![CircleCI](https://img.shields.io/badge/-CircleCI-343434?logo=circleci&logoColor=white&style=flat-square)
![Travis CI](https://img.shields.io/badge/-Travis_CI-3EAAAF?logo=travisci&logoColor=white&style=flat-square)

**Cloud Providers**
![AWS](https://img.shields.io/badge/-AWS-232F3E?logo=amazonaws&logoColor=white&style=flat-square)
![GCP](https://img.shields.io/badge/-GCP-4285F4?logo=googlecloud&logoColor=white&style=flat-square)
![Azure](https://img.shields.io/badge/-Azure-0078D4?logo=microsoftazure&logoColor=white&style=flat-square)
![Firebase](https://img.shields.io/badge/-Firebase-FFCA28?logo=firebase&logoColor=black&style=flat-square)

**Monitoring & Observability**
![Grafana](https://img.shields.io/badge/-Grafana-F46800?logo=grafana&logoColor=white&style=flat-square)
![Elasticsearch](https://img.shields.io/badge/-Elasticsearch-005571?logo=elasticsearch&logoColor=white&style=flat-square)

#### 🛠️ Tooling, Runtimes & Build Ecosystem
> I stay current with the modern JavaScript/TypeScript tooling landscape and adopt faster alternatives as they mature:

**Package Managers**
![pnpm](https://img.shields.io/badge/-pnpm-F69220?logo=pnpm&logoColor=white&style=flat-square)
![npm](https://img.shields.io/badge/-npm-CB3837?logo=npm&logoColor=white&style=flat-square)
![Yarn](https://img.shields.io/badge/-Yarn-2C8EBB?logo=yarn&logoColor=white&style=flat-square)

**Runtimes & Engines**
![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=nodedotjs&logoColor=white&style=flat-square)
![Bun](https://img.shields.io/badge/-Bun-000?logo=bun&logoColor=white&style=flat-square)
![Deno](https://img.shields.io/badge/-Deno-000?logo=deno&logoColor=white&style=flat-square)

**Build Tools & Bundlers**
![Vite](https://img.shields.io/badge/-Vite-646CFF?logo=vite&logoColor=white&style=flat-square)
![Webpack](https://img.shields.io/badge/-Webpack-8DD6F9?logo=webpack&logoColor=black&style=flat-square)
![Turbopack](https://img.shields.io/badge/-Turbopack-000?logo=vercel&logoColor=white&style=flat-square)
![esbuild](https://img.shields.io/badge/-esbuild-FFCF00?logo=esbuild&logoColor=black&style=flat-square)
![Babel](https://img.shields.io/badge/-Babel-F9DC3E?logo=babel&logoColor=black&style=flat-square)
![SWC](https://img.shields.io/badge/-SWC-000?logo=swc&logoColor=white&style=flat-square)

**Monorepo & Workspace Tools**
![Turborepo](https://img.shields.io/badge/-Turborepo-EF4444?logo=turborepo&logoColor=white&style=flat-square)
![Nx](https://img.shields.io/badge/-Nx-143055?logo=nx&logoColor=white&style=flat-square)

- 🏎️ **pnpm** is my default — strict dependency resolution, disk-efficient, monorepo workspace support out of the box
- ⚡ **Bun** for projects where raw runtime speed matters — also doubles as a bundler, test runner, and package manager in one
- 🔧 **Vite / esbuild / SWC** over Webpack wherever possible — faster dev feedback loops and leaner production bundles
- 📦 **Turborepo / Nx** for monorepo orchestration — incremental builds, task caching, shared packages across web and desktop targets

#### 🧪 Testing
![Jest](https://img.shields.io/badge/-Jest-C21325?logo=jest&logoColor=white&style=flat-square)
![Cypress](https://img.shields.io/badge/-Cypress-17202C?logo=cypress&logoColor=white&style=flat-square)
![Selenium](https://img.shields.io/badge/-Selenium-43B02A?logo=selenium&logoColor=white&style=flat-square)

---

#### 💬 Languages & Runtimes

> I pick the right tool for the job — and I'm comfortable going deep in whichever language a problem demands:

![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![C#](https://img.shields.io/badge/-C%23-239120?logo=csharp&logoColor=white&style=flat-square)
![Java](https://img.shields.io/badge/-Java-007396?logo=openjdk&logoColor=white&style=flat-square)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white&style=flat-square)
![PHP](https://img.shields.io/badge/-PHP-777BB4?logo=php&logoColor=white&style=flat-square)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white&style=flat-square)
![Rust](https://img.shields.io/badge/-Rust-000?logo=rust&logoColor=white&style=flat-square)
![C](https://img.shields.io/badge/-C-A8B9CC?logo=c&logoColor=black&style=flat-square)
![C++](https://img.shields.io/badge/-C++-00599C?logo=cplusplus&logoColor=white&style=flat-square)
![Elixir](https://img.shields.io/badge/-Elixir-4B275F?logo=elixir&logoColor=white&style=flat-square)
![Erlang](https://img.shields.io/badge/-Erlang-A90533?logo=erlang&logoColor=white&style=flat-square)
![Bash](https://img.shields.io/badge/-Bash-4EAA25?logo=gnubash&logoColor=white&style=flat-square)
![WebAssembly](https://img.shields.io/badge/-WebAssembly-654FF0?logo=webassembly&logoColor=white&style=flat-square)

**Cross-runtime & polyglot capabilities:**
- ⚡ **WebAssembly (WASM)** — compile systems-level code (Rust, C, C++) to portable binary modules and execute them inside the browser, Node.js, or edge runtimes; used where JavaScript's performance ceiling is a constraint, not a choice
- 🔗 **Native Node.js addons** — expose performance-critical Rust or C++ logic as first-class npm packages via `napi-rs` or `node-gyp`, keeping the JS/TS developer experience intact
- 🧵 **Concurrency across paradigms** — threads & ownership (Rust/C++), async/await (JS, C#), actor model (Erlang/Elixir), goroutines & channels (Go); I choose the model that fits the problem, not the other way around
- 🌍 **Language-agnostic contracts** — regardless of what a backend is written in, I design clean HTTP/gRPC/WebSocket interfaces that any client can consume without coupling to the implementation
- 📚 **Deliberate language acquisition** — learning a new language is something I do with genuine interest; each one introduces different constraints and trade-offs that permanently improve how I think about architecture and system design

---

#### 🤖 AI Integration & LLM-Powered Systems
> I don't just use AI tools — I build systems that are **controlled and orchestrated through code**:

- 🧠 **LLM API Integration** — OpenAI, Anthropic, Ollama (local), and custom model endpoints wired into application logic
- 🔁 **AI Pipelines** — multi-step prompt chains, retrieval-augmented generation (RAG), context management across sessions
- 📋 **AI-Powered Admin Panels** — dashboards that autonomously collect, summarize, and act on data using language models
- 🗂️ **Content Aggregation + Summarization** — pipelines that pull articles, links, or documents from multiple sources and produce structured AI summaries
- 🧩 **Code-Driven AI Orchestration** — zero "no-code" wrappers; everything is implemented as first-class application logic
- 📊 **Structured Output Extraction** — parsing LLM responses into typed data models for downstream processing
- 🔍 **Semantic Search** — vector embeddings + similarity search for intelligent content retrieval

---

#### 🧩 Browser Extension Development
> I build browser extensions (Chrome, Edge, Firefox) that go beyond simple UI tweaks:

- 🔐 **Authenticated Extensions** — extensions that log into platforms on behalf of the user and interact with pages in session context
- 🕸️ **Web Scraping & Data Collection** — extensions that browse pages, extract structured content (links, articles, metadata), and push to a centralized backend
- 📡 **Extension ↔ App Bridge** — native messaging between browser extensions and local desktop apps or backend APIs
- 🧠 **AI-Augmented Extensions** — collected data is processed through LLM pipelines (summarization, classification, tagging) inside the extension or server-side
- 📦 **Content Injection** — injecting custom UI, logic, or tracking code into third-party pages via content scripts
- ⚙️ **Background Service Workers** — long-running jobs, scheduled scraping, push notification handlers

---

#### 📡 Tracking, Embedding & Third-Party Integrations
> I implement client-side data collection and embed third-party capabilities into any platform:

- 🔢 **Pixel & Event Tracking** — custom tracking pixels (similar to Meta Pixel, Google Tag) embedded in any web surface for analytics and conversion events
- 🧲 **Embeddable Widgets** — self-contained JS snippets that can be dropped into any third-party page (chat widgets, form collectors, live feed embeds)
- 🏷️ **Tag Management** — dynamic script injection, GTM-style tag firing based on user behavior and page context
- 🔗 **Webhook & Postback Systems** — server-to-server event delivery for tracking conversions and syncing data across platforms
- 📊 **Analytics Pipelines** — raw event ingestion → enrichment → dashboard, built entirely in-house without relying on GA or similar SaaS

---

<details>
<summary>📊 GitHub Stats</summary>
<br/>
<img src="https://github-readme-stats.vercel.app/api?username=ilyasBozdemir&show_icons=true&theme=merko"/>
</details>

<details>
<summary>💬 Most Used Languages</summary>
<br/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ilyasBozdemir&layout=compact"/>
</details>

<details>
<summary>🏆 Profile Trophy</summary>
<br/>
<img src="https://github-profile-trophy.vercel.app/?username=ilyasbozdemir" alt="ilyasbozdemir"/>
</details>

<details>
<summary>🔥 Streak Stats</summary>
<br/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=ilyasbozdemir"/>
</details>
