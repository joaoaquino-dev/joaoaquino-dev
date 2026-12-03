# João Aquino

**Graduando em Engenharia de Software · Back-end e Full Stack**

Construo aplicações web e ferramentas de engenharia com foco em regras de negócio, dados relacionais e segurança (PostgreSQL, SQLite, RLS e Node.js/React).

<details>
<summary><b>English</b></summary>

**Software Engineering student · Back-end and Full Stack**

I build web applications and developer tools focusing on business logic, relational databases, and security (PostgreSQL, SQLite, RLS, Node.js/React).

</details>

---

## Sobre mim

Estudo Engenharia de Software na Universidade Estácio de Sá (previsão para 2029) e resido em Brasília, DF. Atualmente sou **Estagiário de TI no DTI do INSS**.

Trabalho a partir de **requisitos**, com **regras de negócio testadas**, validação de dados e banco relacional com controle de acesso (RLS). Em vez de clones ou projetos de tutoriais, foco em resolver problemas concretos de pessoas reais.

Atualmente me aprofundando em **Java**, **Spring Boot** e **SQL**.

<details>
<summary><b>About me (English)</b></summary>

Software Engineering student at Universidade Estácio de Sá (expected 2029), based in Brasília, Brazil. Currently working as an **IT Intern at DTI, INSS**.

I work from **requirements**, with **tested business rules**, data validation, and relational databases with access control (RLS). Instead of tutorial clones, I focus on building production-grade web applications with relational databases, row-level security (RLS), and optimistic concurrency.

Currently deepening my skills in **Java**, **Spring Boot**, and **SQL**.

</details>

## Projetos em Destaque

### 1. [Pellum](https://github.com/joaoaquino-dev/pellum) — Plataforma de Gestão para Clínicas de Estética
Plataforma SaaS multi-tenant para rotina de clínicas: agendamentos, precificação por insumo, controle de estoque com lotes/validade, repasse financeiro e comissões.
- **Diferencial de Engenharia:** Isolamento estrito entre clínicas usando **PostgreSQL Row Level Security (RLS)** e RPCs transacionais no servidor (Supabase), impedindo acesso cruzado. Controle de concorrência com revisão otimista.
- **Stack:** JavaScript, HTML/CSS (mobile-first), Supabase Auth, PostgreSQL (RLS & RPCs), Netlify.
- 🔗 **Links:** [Conhecer a plataforma](https://usepellum.netlify.app/conheca/) · [Estudo de caso para recrutadores](https://github.com/joaoaquino-dev/pellum/blob/main/docs/PORTFOLIO.md) · [Repositório](https://github.com/joaoaquino-dev/pellum)

---

### 2. [Soma](https://github.com/joaoaquino-dev/soma) — Planejamento Financeiro Pessoal Mensal
Aplicação de gestão orçamentária pessoal em uso diário real há meses. Gerencia rendas fixas/variáveis, faturas de cartão com projeção de parcelas para 6 meses e transição automática entre meses.
- **Diferencial de Engenharia:** Sincronização multi-dispositivo com prevenção de conflitos via controle de versão atômico (`save_finance_month` em PL/pgSQL). Conta com **15 testes automatizados** cobrindo regras financeiras puras e salvamento assíncrono, executados em CI.
- **Stack:** React 18, Vite, Tailwind CSS, Supabase (Auth & PostgreSQL com RLS), Node Test Runner, GitHub Actions (CI/CD).
- 🔗 **Links:** [Acessar aplicação](https://joaoaquino-dev.github.io/soma/) · [Guia de regras e uso](https://github.com/joaoaquino-dev/soma/blob/main/docs/GUIA-DE-USO.md) · [Repositório](https://github.com/joaoaquino-dev/soma)

---

### 3. [Aquino Code](https://github.com/joaoaquino-dev/aquinos-hub) — App Desktop Local de IA (Claude Code + Antigravity)
Interface desktop local que reúne **Claude Code** e **Antigravity (Gemini)** em uma única janela — com projetos por pasta, aprovação granular com diff visual, painel de artefatos com preview isolado, navegador controlado pela IA e histórico em SQLite.
- **Diferencial de Engenharia:** Construído em **Node.js 22+ puro com zero dependências npm** (`node:http`, `node:sqlite`, `node:child_process`, `node:zlib`, `node:test`). Integra CLIs via protocolos estruturados (`stream-json` e ACP/JSON-RPC sobre `stdio`), inclui servidor **MCP** próprio + automação via **CDP**, proteção contra DNS rebinding/CSRF/XSS e **80 testes automatizados** rodando em CI.
- **Stack:** Node.js 22+, SQLite (`node:sqlite`), JavaScript (ES Modules), HTML/CSS, SSE, CDP/MCP, PowerShell, GitHub Actions (CI).
- 🔗 **Links:** [Repositório e arquitetura](https://github.com/joaoaquino-dev/aquinos-hub)

---

### 4. [Studio Dinha Aquino](https://github.com/joaoaquino-dev/studio-dinha-aquino) — Agendamento Online para Estúdio
Agendamento online *mobile-first* e painel administrativo para um estúdio real em uso.
- **Stack:** React, TypeScript, Vite, Tailwind CSS, Supabase.
- 🔗 **Links:** [Repositório](https://github.com/joaoaquino-dev/studio-dinha-aquino)

---

### Em construção: Java
Estou construindo uma API REST em **Java + Spring Boot** com PostgreSQL, testes automatizados e CI. O link entra aqui assim que a primeira versão estiver publicada.

---

### Outros Projetos Públicos Relevantes

| Projeto | Proposta | Stack principal | Links |
| --- | --- | --- | --- |
| **[GuaritaLog](https://github.com/joaoaquino-dev/guarita-log)** | Passagem de turno digital *mobile-first* para vigilantes patrimoniais, com checklist obrigatório e histórico de ocorrências | React 19, TypeScript, Tailwind CSS, Vite | [Demo](https://guarita-log.vercel.app) · [Código](https://github.com/joaoaquino-dev/guarita-log) |
| **[API REST de Usuários](https://github.com/joaoaquino-dev/node-express-prisma-crud)** | API REST CRUD com persistência em MongoDB via Prisma ORM e deploy em produção (+ front-end em [react-vite-crud](https://github.com/joaoaquino-dev/react-vite-crud)) | Node.js, Express, Prisma, MongoDB | [API](https://node-express-prisma-crud.onrender.com) · [Código](https://github.com/joaoaquino-dev/node-express-prisma-crud) |

---

## Competências Técnicas

| Área | Tecnologias com evidência em projetos |
|---|---|
| **Back-end & Dados** | PostgreSQL, Row Level Security (RLS), SQLite, Supabase, Node.js, Express, Prisma, APIs REST, SSE, MongoDB |
| **Front-end** | React, TypeScript, JavaScript (ES6+), Vite, Tailwind CSS, HTML5, CSS3 |
| **Qualidade & DevOps** | Testes automatizados (Node test runner), ESLint, Git, GitHub Actions (CI/CD), Vercel, Netlify, Render, GitHub Pages |
| **Em constante estudo** | Java, Spring Boot, SQL |

---

## Contato

- LinkedIn: [linkedin.com/in/joão-aquino-dev](https://www.linkedin.com/in/jo%C3%A3o-aquino-dev)
- E-mail: [joaoaquino.dev@outlook.com](mailto:joaoaquino.dev@outlook.com)
