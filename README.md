# Pedro Henrique Torisu Lemos

Desenvolvedor Full Stack com foco em back-end. Trabalho principalmente com Node.js, TypeScript e React, e uso Python (FastAPI) e Java (Spring Boot) em projetos de back-end, incluindo aplicações com IA generativa e RAG. Desde 2023 desenvolvo sistemas web para clientes como freelancer e mantenho o Amillan, um SaaS de planejamento de viagens com IA, com apps na App Store e na Play Store.

📍 Ouro Branco, MG · remoto, híbrido ou presencial

**Busco oportunidades como:** Desenvolvedor Full Stack, Desenvolvedor Back-end ou Engenheiro de Software (Júnior/Pleno).

## Experiência

- **Desenvolvedor Full Stack, Amillan** (mar/2026 - atual): produto SaaS próprio em produção, na web e em apps iOS e Android. Arquitetura, APIs em Node.js/TypeScript, React, PostgreSQL/PostGIS, integração com LLMs, pagamentos com Stripe e CI/CD.
- **Desenvolvedor Full Stack Freelancer** (abr/2023 - atual): sistemas web para clientes. Refatoração full stack do sistema de uma indústria B2B (React + SQL Server para Next.js, Node.js e Supabase), com suporte contínuo desde jan/2025.
- **Estagiário em Desenvolvimento de Software, dti digital** (abr/2022 - abr/2023): software interno de controle de fluxo de projetos na Power Platform, APIs REST em Node.js e TypeScript, otimização de consultas em SQL Server e CI/CD com Docker.
- **Linked - Empresa Júnior da UFSJ** (ago/2019 - jan/2022)
  - **Diretor de Projetos** (jan/2021 - jan/2022): coordenação de 32 projetos web com equipes de até 6 desenvolvedores.
  - **Desenvolvedor Front-end, Setor de Projetos** (ago/2019 - jan/2021): sites e sistemas web com React, JavaScript, HTML e CSS.

## Tecnologias

**Utilizadas em projetos**

- **Back-end:** Node.js, TypeScript, Express, Zod, Python, FastAPI, Celery, Java, Spring Boot
- **Front-end:** React, Next.js, Vite, Angular, JavaScript
- **Bancos de dados:** PostgreSQL, PostGIS, Prisma, Supabase, SQL Server, MySQL, Redis, pgvector
- **Migrações:** Flyway, Alembic
- **Testes:** Vitest, Jest, Supertest, Pytest, JUnit/MockMvc, Testcontainers, k6
- **DevOps:** Docker, GitHub Actions (CI/CD), Vercel
- **IA:** Gemini (Vertex AI), DeepSeek, OpenAI API, RAG, embeddings e orquestração entre provedores de LLM com fallback
- **Power Platform:** Power Apps, Power Automate, Power BI

**Também conheço:** NestJS, Fastify, Drizzle ORM, MongoDB

**Em estudo:** AWS Lambda

**Uso acadêmico:** Django

## Projetos em destaque

**[Amillan](https://amillan.com.br)**

SaaS de planejamento de viagens que gera roteiros a partir de descrições em linguagem natural, em produção na web e em apps iOS e Android (Capacitor). React, Node.js e PostgreSQL/PostGIS, rotas com OSRM e pagamentos com Stripe. Na fase inicial, a geração alternava entre dois provedores de LLM (Gemini e DeepSeek) com fallback automático; hoje roda no Gemini (Vertex AI), com validação das respostas e cerca de 5.900 testes automatizados.

**[RIdar](https://github.com/PedroHTLemos/ridar)** · [demo](https://ridar-demo.vercel.app)

Assistente RAG que responde perguntas sobre releases trimestrais de empresas da B3 (WEG, Magalu, Itaú e Petrobras), citando documento e página, e recusa quando a informação não está na base. FastAPI, PostgreSQL com pgvector, embeddings do Gemini, geração com DeepSeek e front-end em React. Avaliação versionada com 40 perguntas: 26 de 26 respostas com o valor certo citado e 14 de 14 recusas com o motivo certo. A busca híbrida foi medida e não adotada, por ganhar só 1 item. Demo pública com limite por IP e teto de orçamento, 483 testes no back-end e 95 no front-end no GitHub Actions.

**[Orkest](https://github.com/PedroHTLemos/task-manager-api)** · [demo](https://orkest-demo.vercel.app)

Gerenciador de tarefas por equipe com Kanban, workspaces e permissões por papel (ADMIN/MEMBER). Node.js, Express, TypeScript, Prisma e PostgreSQL no back-end, React e TanStack Query no front-end. JWT com rotação de refresh token e fila de renovação para requisições concorrentes. API preparada para ficar pública, com CORS por lista de origens, validação com Zod, rate limit no login e cadastro fechado. 118 testes na API, a maior parte de integração contra PostgreSQL real, e 41 no front-end, rodando no GitHub Actions. Demo na Vercel com banco no Neon e reset diário.

**[API de Pedidos e Estoque](https://github.com/PedroHTLemos/api-pedidos-estoque-spring)**

Sistema de pedidos com baixa de estoque atômica sob concorrência e estorno no cancelamento. Java 17, Spring Boot, Spring Security (JWT), MySQL, Flyway e Angular. Um teste de concorrência com 20 threads expôs um deadlock no InnoDB, corrigido pela ordem de aquisição dos locks. 120 testes no back-end com Testcontainers e 40 no front-end, rodando no GitHub Actions.

**[AsyncTask Hub](https://github.com/PedroHTLemos/async-task-hub)**

Processamento assíncrono com FastAPI, Celery, Redis e PostgreSQL. Idempotência por índice único parcial, retries com backoff exponencial, Dead Letter Queue com reprocessamento administrativo e degradação controlada com o Redis fora do ar (503 de 97 s para ~6 s). 94 testes, sendo 7 de integração com Testcontainers, e CI com 4 jobs.

**[API Gateway com Rate Limiting e Cache](https://github.com/PedroHTLemos/api-gateway-rate-limit-cache)**

Gateway em FastAPI e Redis com rate limiting (Fixed Window e Sliding Window), limites por tier de API key e cache-aside com lock contra cache stampede. Operações atômicas no Redis com scripts Lua, falhas da origem mapeadas para 502/504 e 41 testes automatizados (incluindo concorrência) rodando no GitHub Actions. Nos testes de carga com k6, o cache responde cerca de 40× mais rápido que a origem (p95 de ~11 ms em HIT contra ~469 ms em MISS, mediana de 3 execuções).

**[Site institucional B2B](https://www.jwell.com.br)** (freelance)

Refatoração full stack com Next.js, Node.js e Supabase, conteúdo em 3 idiomas e painel administrativo.

## Formação

Bacharelado em Ciência da Computação, UFSJ (2018 - colação prevista para dez/2026)

## Links

- LinkedIn: [linkedin.com/in/pedrotorisulemos](https://linkedin.com/in/pedrotorisulemos)
- Portfólio: [pedrotorisu.com.br](https://pedrotorisu.com.br)
