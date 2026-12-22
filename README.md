# João Aquino

**Graduando em Engenharia de Software · Back-end e Full Stack**

Construo aplicações web e ferramentas de engenharia com foco em regras de negócio, dados relacionais e segurança.

[LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-aquino-dev) · [joaoaquino.dev@outlook.com](mailto:joaoaquino.dev@outlook.com) · Brasília, DF

---

## Sobre mim

Estudante de Engenharia de Software na Universidade Estácio de Sá (previsão para 2029) e **Estagiário de TI no INSS**, onde lidero a **revisão de código** e o processo de desenvolvimento de um sistema web interno de gestão de contratos, em equipe de três pessoas.

Trabalho a partir de **requisitos**, com regras de negócio testadas, validação de dados no servidor e banco relacional com controle de acesso. Meus projetos partem de problemas concretos de pessoas reais e estão publicados.

Disponível para oportunidades de **estágio e nível júnior** em back-end ou full stack.

<details>
<summary><b>About me (English)</b></summary>

**Software Engineering student · Back-end and Full Stack**

Software Engineering student at Universidade Estácio de Sá (expected 2029) and **IT Intern at INSS**, Brazil's social security agency, where I lead **code review** and the development process of an internal contract management system, in a team of three.

I work from **requirements**, with tested business rules, server-side data validation, and relational databases with access control. My projects solve concrete problems for real people and are publicly available.

Open to **internship and junior** opportunities in back-end or full stack development.

</details>

## Projetos em Destaque

### 1. [Pellum](https://github.com/joaoaquino-dev/pellum) | Plataforma de Gestão para Clínicas de Estética
Plataforma SaaS multi-tenant em fase de testes, voltada à rotina de clínicas: agendamentos, precificação por insumo, controle de estoque com lotes/validade, repasse financeiro e comissões.
- **Diferencial de Engenharia:** Isolamento estrito entre clínicas usando **PostgreSQL Row Level Security (RLS)** e RPCs transacionais no servidor (Supabase), impedindo acesso cruzado. Controle de concorrência com revisão otimista.
- **Stack:** JavaScript, HTML/CSS (mobile-first), Supabase Auth, PostgreSQL (RLS & RPCs), Netlify.
- **Links:** [Conhecer a plataforma](https://usepellum.netlify.app/conheca/) · [Estudo de caso para recrutadores](https://github.com/joaoaquino-dev/pellum/blob/main/docs/PORTFOLIO.md) · [Repositório](https://github.com/joaoaquino-dev/pellum)

---

### 2. [Soma](https://github.com/joaoaquino-dev/soma) | Planejamento Financeiro Pessoal Mensal
Aplicação de gestão orçamentária pessoal em uso diário real há meses. Gerencia rendas fixas/variáveis, faturas de cartão com projeção de parcelas para 6 meses e transição automática entre meses, com lançamento de gastos por foto ou texto via API do Gemini.
- **Diferencial de Engenharia:** Sincronização multi-dispositivo com prevenção de conflitos via controle de versão atômico (`save_finance_month` em PL/pgSQL). Regras financeiras e salvamento cobertos por testes automatizados em CI.
- **Stack:** React 18, Vite, Tailwind CSS, Supabase (Auth & PostgreSQL com RLS), Node Test Runner, GitHub Actions (CI/CD).
- **Links:** [Acessar aplicação](https://joaoaquino-dev.github.io/soma/) · [Guia de regras e uso](https://github.com/joaoaquino-dev/soma/blob/main/docs/GUIA-DE-USO.md) · [Repositório](https://github.com/joaoaquino-dev/soma)

---

### 3. [Aquino Code](https://github.com/joaoaquino-dev/aquinos-hub) | App Desktop Local de IA
Aplicação local para Windows que reúne **Claude Code**, **Antigravity (Gemini)** e **Codex (ChatGPT)** em uma única interface, com projetos por pasta, memória compartilhada entre as IAs, aprovação de alterações com diff visual e navegador integrado.
- **Diferencial de Engenharia:** Construído em **Node.js puro, com zero dependências npm**. Integra os CLIs por protocolos estruturados (`stream-json` e JSON-RPC sobre `stdio`), com servidor **MCP** próprio, automação de navegador via **CDP** e mais de **130 testes automatizados** em CI.
- **Stack:** Node.js 22+, SQLite, JavaScript (ES Modules), HTML/CSS, SSE, MCP, CDP, PowerShell, GitHub Actions.
- **Links:** [Repositório e arquitetura](https://github.com/joaoaquino-dev/aquinos-hub)

---

### 4. [Studio Dinha Aquino](https://github.com/joaoaquino-dev/studio-dinha-aquino) | Agendamento Online para Estúdio de Beleza
Agendamento *mobile-first* e painel administrativo de um estúdio real. A cliente escolhe os procedimentos e o horário e paga o sinal com Pix Copia e Cola.
- **Diferencial de Engenharia:** Validação das reservas no servidor, com proteção contra dois agendamentos no mesmo horário. Testes automatizados com Vitest em CI.
- **Stack:** React 19, TypeScript, Vite, Tailwind CSS, Supabase, Vitest, GitHub Actions.
- **Links:** [Acessar aplicação](https://studio-dinha-aquino.vercel.app) · [Repositório](https://github.com/joaoaquino-dev/studio-dinha-aquino)

---

### Em desenvolvimento: [Radar de Licitações](https://github.com/joaoaquino-dev/radar-licitacoes)
Serviço back-end em **Java 21 e Spring Boot** para monitorar licitações públicas pela API oficial do PNCP. A ingestão de dados está em desenvolvimento; busca e alertas são as próximas fases.
- **Stack:** Java 21, Spring Boot, PostgreSQL, Flyway, Testcontainers, Docker, GitHub Actions.
- **Links:** [Repositório](https://github.com/joaoaquino-dev/radar-licitacoes)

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
| **Qualidade & DevOps** | Testes automatizados (Node test runner, Vitest), ESLint, Git, GitHub Actions (CI/CD), Docker, Vercel, Netlify, Render, GitHub Pages |
| **Desenvolvimento com IA** | Claude Code, Antigravity, Codex, SDD (Spec Driven Development) |
| **Em aprendizado, com uso em projetos** | PHP e Laravel (INSS), Java e Spring Boot (Radar de Licitações) |

---

## Contato

- LinkedIn: [linkedin.com/in/joão-aquino-dev](https://www.linkedin.com/in/jo%C3%A3o-aquino-dev)
- E-mail: [joaoaquino.dev@outlook.com](mailto:joaoaquino.dev@outlook.com)
