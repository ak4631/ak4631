# Akash Tiwari

**Full-stack developer · Native applications · Real-time systems · Applied AI**

I build booking platforms, native utilities, real-time applications, and AI-assisted tools across web, mobile, and desktop. My work focuses on the systems behind the interface: tenant access, payment workflows, device communication, shared state, and document retrieval.

Open to collaborating on full-stack applications, developer tools, and applied AI projects.

## 🌐 Socials

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?logo=vercel&logoColor=white)](https://aktiwari.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akash-tiwari-0a3a12259/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:akashstiwari444@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/ak4631)
[![Additional projects](https://img.shields.io/badge/Additional_projects-181717?logo=github&logoColor=white)](https://github.com/tiwariboss32-bot)

---

## Selected engineering projects

### [Readify India — Multi-Tenant Booking Platform](https://github.com/ak4631/readify-india-multitenant)

A booking and administration platform connecting customer workflows with partner and platform operations.

- Enforces role permissions and partner-scoped access on the server, including checks against current account and partner status.
- Handles reservation checkout, payment verification, duplicate payment events, expiry, and refunds using PostgreSQL transactions and explicit payment states.
- Supports a separately deployable Node.js backend for the Next.js portal and companion mobile app, with Docker packaging and AWS ECS/RDS deployment documentation.
- Includes unit and integration tests for tenant boundaries, payment transitions, and backend transport.

**Stack:** TypeScript, Next.js, Node.js, Prisma, PostgreSQL, Supabase Auth, Razorpay, Docker

[Companion React Native app](https://github.com/ak4631/application-readify)

### [ShareApp — File Transfer Between macOS and Android](https://github.com/ak4631/shareapp-mac-droid)

A native application for sending files in either direction over a shared Wi-Fi network.

- Pairs the macOS menu-bar app and Android client through a QR-code workflow.
- Implements local network transfer services and chunked AES-GCM file encryption with transfer progress reporting.
- Includes Android protocol tests for byte-preserving round trips, tampered frames, truncated input, and empty files, plus build scripts for both platforms.

**Stack:** Swift, Kotlin, Apple Network framework, CryptoKit, Android cryptography APIs

### [Snaplink — Messaging and Calling Backend](https://github.com/tiwariboss32-bot/snaplink-backend)

A TypeScript backend combining persistent messaging with real-time call signaling.

- Provides authenticated message APIs with participant-specific checks for read status, reactions, replies, and deletion.
- Uses authenticated Socket.IO connections to relay call events and WebRTC offers, answers, and ICE candidates across user sessions.
- Integrates push notifications for messages and incoming calls, backed by a relational data model and Prisma migrations.

**Stack:** TypeScript, Node.js, Express, Socket.IO, Prisma, PostgreSQL, Firebase Admin

### [Audio Room Sync — Shared Listening Rooms](https://github.com/tiwariboss32-bot/audio-room-sync)

A collaborative listening application with shared playback state, track queues, and participant updates.

- Subscribes to room, participant, and queue changes through Supabase Realtime.
- Reconstructs playback position from shared timestamps and periodically corrects local playback drift.
- Combines optimistic playback controls with database-backed room state and a shared track catalog.

**Stack:** TypeScript, React, TanStack Start, Supabase, PostgreSQL, browser audio APIs

### [Goal Navigator — AI-Assisted Planning](https://github.com/tiwariboss32-bot/goal-navigator)

A goal-planning application that turns a conversation into a structured plan of tasks, milestones, and resources.

- Streams AI responses through Supabase Edge Functions, with support for Gemini and OpenAI-compatible provider endpoints.
- Defines a structured plan format for downstream task and milestone workflows.
- Includes application flows for goal tracking, subscriptions, checkout, and reminders.

**Stack:** TypeScript, React, Vite, Supabase, Edge Functions, Gemini SDK

## Open-source contributions

I also contribute to open-source projects exploring AI agents and financial research.

| Project | Focus | My fork |
| --- | --- | --- |
| [AI Hedge Fund](https://github.com/virattt/ai-hedge-fund) | An agent-based system for financial analysis, investment research, and backtesting | [ak4631/ai-hedge-fund](https://github.com/ak4631/ai-hedge-fund) |
| [Dexter](https://github.com/virattt/dexter) | An autonomous agent for in-depth financial research | [ak4631/dexter](https://github.com/ak4631/dexter) |

## Retrieval research

Two focused implementations explore different approaches to document retrieval. Both expose search through MCP tools.

| Project | Approach | Implementation |
| --- | --- | --- |
| [Traditional RAG](https://github.com/ak4631/traditional-rag) | Embedding-based retrieval | Sentence Transformers, ChromaDB queries, ranked results, and a configurable similarity threshold |
| [Vectorless RAG](https://github.com/ak4631/vectorless-rag) | LLM-guided document-tree retrieval | Selects section IDs from a compressed tree, resolves matching nodes, and generates an answer from those sections |

## Technologies I work with

| Area | Technologies |
| --- | --- |
| Web applications | TypeScript, JavaScript, React, Next.js, Tailwind CSS |
| Backend and data | Node.js, Express, Prisma, PostgreSQL, Supabase, Socket.IO |
| Mobile and desktop | React Native, Swift, Kotlin |
| AI and retrieval | Python, Sentence Transformers, ChromaDB, Gemini SDK, MCP |
| Development tools | Git, GitLab, Docker, Postman, Bash, Linux |

<details>
<summary>Additional languages, libraries, and tools explored</summary>

C, C++, PHP, R, PowerShell, HTML, CSS, TypeORM, NumPy, Pandas, Matplotlib, scikit-learn, and Selenium.

</details>

## 📊 GitHub stats

[![Akash Tiwari's public GitHub statistics](https://github-readme-stats.vercel.app/api?username=ak4631&theme=github_dark&hide_border=true&show_icons=true&include_all_commits=true)](https://github.com/ak4631?tab=overview)
[![Most used languages in Akash Tiwari's public repositories](https://github-readme-stats.vercel.app/api/top-langs/?username=ak4631&theme=github_dark&hide_border=true&layout=compact)](https://github.com/ak4631?tab=repositories)

<details>
<summary>Contribution streak</summary>

[![Akash Tiwari's GitHub contribution streak](https://streak-stats.demolab.com/?user=ak4631&theme=github-dark-blue&hide_border=true)](https://github.com/ak4631?tab=overview)

</details>

## Problem solving

I also practice algorithms and data structures alongside application development.

[LeetCode](https://leetcode.com/efgh37716/) · [Code360](https://www.naukri.com/code360/profile/e9290fc8-fb89-4ec8-b29b-45d2a427841d) · [GeeksforGeeks](https://www.geeksforgeeks.org/user/efgh3gr3w/) · [CodeChef](https://www.codechef.com/users/akash_463)

---

Explore more on my [portfolio](https://aktiwari.vercel.app). Have a project to discuss? [Connect on LinkedIn](https://www.linkedin.com/in/akash-tiwari-0a3a12259/) or [send me an email](mailto:akashstiwari444@gmail.com).
