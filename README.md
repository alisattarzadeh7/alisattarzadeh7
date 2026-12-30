# ![Ali Sattarzadeh · Lead Frontend Engineer](./profile-header.svg)

[![Portfolio](./assets/badges/portfolio.svg)](https://my-personal-portfolio-theta-lime.vercel.app/) [![LinkedIn](./assets/badges/linkedin.svg)](https://www.linkedin.com/in/ali-sattarzadeh-3078151a1) [![Stack Overflow](./assets/badges/stackoverflow.svg)](https://stackoverflow.com/users/11434567/ali-sattarzadeh) [![Email](./assets/badges/gmail.svg)](mailto:alisattarzadeh71@gmail.com)

**Frontend architecture · AI engineering · Growth engineering · Web performance**

I’m Ali, a **Lead Frontend Engineer at Alibaba Travels** with 8+ years in software engineering. I lead frontend strategy across **5 product teams**, mentor **20+ engineers** and still write production code. I built the platform behind six independent apps and established an AI workflow that **ten teams** use.

Mashhad, Iran · Open to international roles and relocation · [Résumé (PDF)](https://my-personal-portfolio-theta-lime.vercel.app/ali-sattarzadeh-cv.pdf)

[![6 independently deployable apps](./assets/badges/apps.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/microfrontend-architecture/) [![About 10 million requests a day](./assets/badges/requests.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/microfrontend-architecture/#results) [![Deployments take 5 minutes, down from 30](./assets/badges/deployments.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/microfrontend-architecture/#shipping-six-apps) [![93% lower P99 server response time](./assets/badges/latency.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/microfrontend-architecture/#results)<br>
[![31 A/B experiments](./assets/badges/experiments.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/experimentation/) [![Homepage experiments contributed to a 2 percentage point increase in conversion](./assets/badges/conversion.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/experimentation/#results) [![78% lower mobile p75 INP on one production landing page](./assets/badges/responsiveness.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/web-performance/) [![10 teams use my AI workflow](./assets/badges/workflow.svg)](https://my-personal-portfolio-theta-lime.vercel.app/work/ai-agent-workflow/)

## Frontend architecture and system design

I designed and led the migration from a frontend monolith to **six independently deployable micro-apps**. Five teams can now release changes on their own schedules. The [Astro and Fastify platform](https://my-personal-portfolio-theta-lime.vercel.app/work/microfrontend-architecture/) I built composes pages on the server and handles shared authentication, analytics and feature flags. It serves **about 10 million requests a day**.

I also built its CI/CD pipelines and Kubernetes infrastructure. Deployments went from **30 minutes to 5**. Rendering optimization and caching cut P99 server response time from **3,000 ms to 197 ms**.

**Can a team roll back its app while the rest of the platform stays on the latest release?** That’s how I test whether two parts of a system can really ship independently.

I also built the [React design system](https://my-personal-portfolio-theta-lime.vercel.app/work/design-system/) from scratch. All five teams adopted its accessible components. They can share a keyboard navigation fix in a date picker and still own the booking flows that use it.

## AI engineering

**[An AI workflow for ten teams](https://my-personal-portfolio-theta-lime.vercel.app/work/ai-agent-workflow/)**<br>
I established a spec-driven workflow for coding agents and wrote custom skills for Claude Code and Codex. **Ten teams** adopted it. I estimate that development became about **40% faster**, and creating event schemas is now automated.

**[Triage for production errors](https://my-personal-portfolio-theta-lime.vercel.app/work/error-triage-agent/)**<br>
I built an agent with LangGraph and LangChain that picks up errors from Sentry and Kibana. Jev decides which tool to call, a RAG service supplies project context, and a self-hosted Qwen model drafts a likely fix. The result arrives in Microsoft Teams, where an engineer decides what to do with it.

**[Engineering knowledge platform](https://my-personal-portfolio-theta-lime.vercel.app/work/ai-developer-platform/)**<br>
I built a retrieval-augmented generation (RAG) system for **50+ technical staff** with Python, FastEmbed, Qdrant, FastAPI and MCP. It gives coding assistants and the triage agent the same engineering guides and repository context.

## Growth and experimentation

Our conversion rate rose by **2 percentage points**, with homepage experiments contributing to that increase. I worked with product teams to define hypotheses, choose success metrics and analyze the results.

I designed and built the [self-hosted GrowthBook platform](https://my-personal-portfolio-theta-lime.vercel.app/work/experimentation/) that all five teams adopted. It supports **31 A/B experiments** and **29 feature flags**, including audience targeting and progressive rollouts. I synchronized server and browser evaluation across all six apps so travelers see the same variant when React takes over.

## Web performance

I led [Core Web Vitals improvements](https://my-personal-portfolio-theta-lime.vercel.app/work/web-performance/) on the homepage and landing pages. I worked on image delivery, code splitting and React hydration to get the search form on screen sooner and keep the browser ready for the first tap.

These measurements compare mobile performance at the 75th percentile on **one production landing page**.

| Metric | Before → After | Drop |
| :--- | ---: | ---: |
| LCP | 4.6 s → **1.5 s** | 67% |
| INP | 822 ms → **180 ms** | 78% |
| CLS | 0.33 → **0.00** | 100% |

<sub>Chrome on phones · June 14–July 11 and November 8–December 5, 2026</sub>

On other key pages, CLS started between **0.61 and 1.04** and also fell to **0**.

## More engineering work

**[Offline sales management](https://my-personal-portfolio-theta-lime.vercel.app/work/offline-sales/)**<br>
I owned the frontend architecture, UI and UX design, and development of a sales platform in Vue 3, TypeScript and Pinia. Staff can search orders, filter real-time dashboards and process payments with role-based access.

<details>
<summary><strong>Travel discovery and multilingual landing pages</strong></summary>

I built a server-rendered homepage in React 19 and TanStack Start, combining product APIs with Strapi content for flights, hotels and trains. For multilingual landing pages, I built reusable Astro and React components so editors could assemble pages in a CMS.

</details>

## Public work

My work at employers stays in private repositories. These are open to read.

- **[SSR Microfrontend Architecture](https://github.com/alisattarzadeh7/ssr-microfront-architecture)** · A demo of the shell pattern. Astro and Fastify compose independently deployed React and Vue apps into one server-rendered page.
- **[Stack Overflow](https://stackoverflow.com/users/11434567/ali-sattarzadeh)** · 216 answers, 81 of them accepted, with about 192k people reached. Mostly React, JavaScript and TypeScript.

## Leadership and experience

**Alibaba Travels** · June 2023 – Present<br>
I joined as a Senior Frontend Developer and was promoted to **Lead Frontend Engineer** in October 2024. I set engineering standards, oversee hiring and technical interviews, evaluate performance and make promotion decisions. I work with engineers individually on career plans.

**Hotelian.com** · Senior Frontend Developer · April 2022 – April 2023<br>
I built hotel search, reservations and payment flows for travelers and agencies with React, Next.js, TypeScript, Redux and Zustand. I also worked on booking management, reporting and access controls for administrators.

**Satrex** · Senior Full Stack Developer · September 2018 – March 2022<br>
Two other engineers and I designed the Laravel backend and relational database schema for a cryptocurrency exchange. With React, Redux Toolkit and Laravel, I built trading and wallet workflows, interactive market charts and an Ionic mobile app with two-factor authentication.

**Islamic Azad University** · Bachelor of Science in Computer Engineering – Software Engineering · 2016 – 2020

## Technical skills

- **Platform engineering** · React, TypeScript, Next.js, Astro, Vue, Nuxt, server-side rendering and monorepos
- **AI engineering** · LangGraph, LangChain, Jev, RAG, MCP, Qdrant, Claude Code, Codex and spec-driven development
- **State and data** · TanStack Query, Redux Toolkit, Zustand, Pinia and GraphQL
- **Product and performance** · GrowthBook, feature flags, A/B testing, real user monitoring and Core Web Vitals
- **UI engineering** · Storybook, Tailwind CSS, HeroUI, CSS variables, Framer Motion and Apache ECharts
- **Backend and infrastructure** · Node.js, Fastify, NestJS, Python, FastAPI, Laravel, Redis, Docker, Kubernetes and GitLab CI/CD
- **Testing and observability** · Playwright, Cypress, Vitest, Sentry, Grafana and Kibana

## GitLab contributions

[![GitLab activity in a private company repository from December to December](./assets/gitlab-contributions.png)](./assets/gitlab-contributions.png)

<sub>Issues, merge requests, pushes and comments in a private company repository.</sub>

## Let’s connect

I’m interested in international roles in **frontend leadership and platform engineering**.

[Portfolio](https://my-personal-portfolio-theta-lime.vercel.app/) · [Repositories](https://github.com/alisattarzadeh7?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/ali-sattarzadeh-3078151a1) · [Stack Overflow](https://stackoverflow.com/users/11434567/ali-sattarzadeh) · [alisattarzadeh71@gmail.com](mailto:alisattarzadeh71@gmail.com)
