<div align="center">

<img src="https://raw.githubusercontent.com/Tyago-santos/ia_study/main/frontend/public/gnosis-mark.svg" width="130" alt="Logo do Gnosis IA"/>

# Gnosis IA

### Transforme qualquer material de estudo em resumos, flashcards, quizzes e mapas mentais — com a ajuda da inteligência artificial.

[![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=for-the-badge&logo=typescript&logoColor=3178C6)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-0D1117?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-0D1117?style=for-the-badge&logo=nodedotjs&logoColor=339933)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-0D1117?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0D1117?style=for-the-badge&logo=postgresql&logoColor=4169E1)](https://www.postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-0D1117?style=for-the-badge&logo=prisma&logoColor=2496ED)](https://www.prisma.io/)
[![Expo](https://img.shields.io/badge/Expo-0D1117?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![Gemini](https://img.shields.io/badge/Gemini-0D1117?style=for-the-badge&logo=googlegemini&logoColor=4285F4)](https://ai.google.dev/)
[![Docker](https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&logo=docker&logoColor=2496ED)](https://www.docker.com/)
[![Vitest](https://img.shields.io/badge/Vitest-0D1117?style=for-the-badge&logo=vitest&logoColor=FCC72B)](https://vitest.dev/)

**🌐 Site** · **📱 App celular** · **🧠 IA** · **🔌 MCP** — um projeto, quatro partes que trabalham juntas.

</div>

---

## 📑 Índice

| | |
|---|---|
| [🎯 O que é o Gnosis IA](#user-content-o-que-e) | [⚙️ Backend](#user-content-backend) |
| [✨ O que dá para fazer](#user-content-recursos) | [🌐 Frontend web](#user-content-frontend) |
| [🧩 Como funciona](#user-content-como-funciona) | [📱 Mobile](#user-content-mobile) |
| [🧠 A inteligência artificial](#user-content-ia) | [🔌 MCP](#user-content-mcp) |
| [🚀 Como rodar](#user-content-como-rodar) | [🛠️ Tecnologias usadas](#user-content-stack) |
| [☁️ Deploy](#user-content-deploy) | [📁 Estrutura do projeto](#user-content-estrutura) |

---

<a id="o-que-e"></a>

## 🎯 O que é o Gnosis IA

Pense nele como **uma mochila inteligente para estudar**. Você guarda seus assuntos, joga um PDF ou um texto, e a mochila prepara o material: resume, cria flashcards, monta um quiz, desenha um mapa mental e ainda acompanha quanto tempo você estudou.

A ideia é simples: **você não precisa mais perder tempo organizando o estudo — você só estuda.**

O projeto resolve três problemas comuns:

| Problema | Como o Gnosis ajuda |
|---|---|
| "Tenho muito material e não sei por onde começar" | A IA transforma o conteúdo em resumo e mapa mental |
| "Esqueço o que li na semana passada" | Flashcards com **repetição espaçada** (1, 3 e 7 dias) |
| "Não sei se estou evoluindo" | Estatísticas, gráficos, sequência de dias e metas semanais |

> 💡 **Em uma frase:** o Gnosis IA junta organização, repetição inteligente e um tutor de IA no mesmo lugar — no computador ou no celular.

---

<a id="recursos"></a>

## ✨ O que dá para fazer

| Recurso | O que faz, em palavras simples |
|---|---|
| 📚 **Biblioteca** | Cadastre matérias e tópicos — como prateleiras de uma estante |
| 📄 **Resumos** | Cole um texto ou envie um PDF e receba um resumo em tópicos |
| 🃏 **Flashcards** | Cartões de pergunta/resposta que voltam no momento certo para você não esquecer |
| 🎯 **Quizzes** | A IA cria perguntas sobre o seu material e corrige suas respostas |
| 🧠 **Mapas mentais** | Desenho automático das ideias principais e como elas se ligam |
| ⏱️ **Pomodoro** | Cronômetro de foco com pausas programadas |
| 🗓️ **Planner semanal** | Monte sua semana arrastando blocos de estudo para cada dia |
| 📊 **Estatísticas** | Veja tempo estudado, acertos, gráficos e dias seguidos |
| 💬 **Chat com IA** | Converse com um tutor que lembra do que você já estudou |
| 🎤 **Voz** | Fale em vez de digitar — seu áudio é transcrito pela IA |
| 🔔 **Lembretes** | O app avisa quando é hora de revisar |

**Roteiro típico:** matéria → resumo → flashcards → quiz → estatísticas. 🔁

---

<a id="como-funciona"></a>

## 🧩 Como funciona (visão geral)

```mermaid
flowchart TB
    voce(["👤 Você"])

    subgraph clientes["📱 O que você usa"]
        web["🌐 Site no navegador"]
        app["📱 App no celular"]
    end

    subgraph bastidores["⚙️ O que acontece nos bastidores"]
        api["🔐 Backend<br/>organiza tudo e cuida do login"]
        db[("💾 PostgreSQL<br/>guarda matérias, cards e conversas")]
        gemini["🧠 Gemini<br/>a inteligência artificial"]
        mcp["🔌 MCP<br/>ferramentas para outros agentes de IA"]
    end

    voce --> web
    voce --> app
    web -->|pedido| api
    app -->|pedido| api
    api -->|salva e lê| db
    api -->|faz a pergunta| gemini
    gemini -->|devolve a resposta| api
    api -->|mostra na tela| web
    api -->|mostra na tela| app
    mcp -->|usa as mesmas ferramentas| api
```

**Traduzindo o desenho:** você clique em "gerar flashcards" no site ou no app. O pedido vai até o **backend**, que confere se é você, pergunta ao **Gemini** e guarda o resultado no **banco de dados**. Depois a resposta volta para a tela. O backend é como um **garçom**: ele leva seu pedido à cozinha (a IA) e traz o prato pronto.

---

<a id="ia"></a>

## 🧠 A inteligência artificial (o "cérebro")

O Gnosis usa o **Google Gemini 2.5 Flash**. Aqui está o cuidado mais importante: **a chave da IA fica só no backend**, nunca no site ou no app. Assim ninguém consegue roubar ela e usar por sua conta.

### O que a IA faz por você

- **Conversa (chat):** responde perguntas e lembra das conversas anteriores, que ficam salvas.
- **Geração estruturada:** em vez de devolver um texto solto, ela devolve um "formato pronto" — por exemplo, 6 a 10 flashcards, 3 a 5 ramos do mapa mental ou 4 a 6 questões do quiz.
- **Leitura de PDF:** extrai o texto do arquivo e usa como base para o estudo.
- **Transcrição de voz:** transforma o que você falou em texto.
- **Busca na internet:** quando a pergunta precisa de informação atual, ela pode pesquisar na web.
- **Agente no celular:** no app, a IA pode consultar suas próprias matérias e progresso antes de responder (como se ela "olhasse sua estante" antes de falar).

<details>
<summary>🔍 Detalhe técnico: como a IA "não inventa" o formato (clique para abrir)</summary>

O backend envia ao Gemini um **responseSchema** — um molde com os campos obrigatórios. A resposta volta em JSON e ainda passa por uma validação **Zod**. Se vier fora do molde, é descartada. Quando uma chave da IA atinge o limite de uso (erro 403/429), o sistema troca automaticamente para outra chave e tenta de novo, com espera de 3 a 15 segundos. Isso está em `backend/src/modules/ai/services/gemini.service.ts`.

</details>

---

<a id="backend"></a>

## ⚙️ Backend (a "cozinha")

É o servidor que faz o trabalho pesado. Ele expõe **67 rotas** (endpoints) — como 67 "botões" que o site e o app podem apertar.

| O que ele cuida | Como funciona |
|---|---|
| 🔐 **Login** | Senha criptografada com bcrypt; token JWT com validade de 1 dia; no site, o token vai num cookie protegido; no app, fica num cofre seguro |
| 🗄️ **Dados** | **Prisma** conversa com o **PostgreSQL**. São 13 "tabelas" (usuários, matérias, tópicos, resumos, flashcards, quizzes, mapas mentais, conversas, sessões de estudo, plano, agenda e atividades) |
| 🧩 **Organização** | Cada assunto tem sua própria pasta com 5 partes: rota → controlador → serviço → repositório → validação |
| ✅ **Segurança** | Tudo exige login (exceto login/cadastro e o `/health`); cada usuário só vê o que é seu |
| 🚨 **Erros** | Respostas padronizadas: 400 para dado inválido, 404 para "não encontrado", 500 para problema interno |

> 🩺 **Health check:** `GET /health` responde `200` — é o "estou vivo" usado pelo Render.

<details>
<summary>🔍 Detalhe técnico: os grupos de rotas (clique para abrir)</summary>

`/auth`, `/users`, `/mind-maps`, `/resumes`, `/subjects`, `/topics`, `/ai`, `/study-sessions`, `/flashcards`, `/quizzes`, `/planner`, `/schedule`, `/conversations`, `/activities`. A lista completa de implementação está nos arquivos `backend/src/modules/*/router/index.ts`. ⚠️ O arquivo `backend/API_ROUTES.md` está **desatualizado** (fala em `/api` e outras rotas antigas) — use o código como fonte da verdade.

</details>

---

<a id="frontend"></a>

## 🌐 Frontend web (a "vitrine")

É o site que você abre no navegador. Feito em **React 19 + Vite**, com aparência moderna e três temas (claro, escuro e leitura).

| Parte | O que você vê |
|---|---|
| 📊 **Dashboard** | Cartões de estatísticas, gráficos, sequência de dias e o planejador semanal arrastável |
| 📚 **Biblioteca** | Matérias e tópicos organizados por cor e ícone |
| 🃏 **Flashcards / Quiz / Resumos / Mapas mentais** | Cada recurso com sua própria tela, criação e revisão |
| 💬 **IA** | Chat com histórico de conversas e atalhos de perguntas rápidas |
| ⏱️ **Pomodoro** | Timer com configuração e som de aviso |
| 🔍 **Busca global** | Encontra matérias, cards e quizzes rapidamente |
| ⚙️ **Perfil e configurações** | Meta semanal, tema e preferências |

**Detalhes que fazem diferença:** o planejador usa arrastar-e-soltar (`@dnd-kit`), os mapas mentais usam `React Flow`, os gráficos usam `Recharts`, e o site salva o login e o tema no navegador (`Zustand`). Toda comunicação com o backend passa por um único cliente (`axios`/`fetch` em `shared/services/api.ts`).

---

<a id="mobile"></a>

## 📱 Mobile (o app do bolso)

É o mesmo Gnosis IA, mas no celular. Feito com **Expo 58 + React Native**, usando **expo-router** (a navegação é definida pelos arquivos da pasta `src/app`).

| Tela | O que faz |
|---|---|
| 🏠 Dashboard, 📚 Biblioteca, 🃏 Flashcards, 🎯 Quiz | Mesmos recursos do site |
| 📄 Resumos, 🧠 Mapas mentais, 🗓️ Cronograma | Study kit completo na palma da mão |
| 📊 Estatísticas, 👤 Perfil, ⚙️ Configurações | Acompanhamento e ajustes |
| 💬 IA | Chat com voz, anexos e agente que consulta suas matérias |

**Recursos nativos:**
- 🎤 Gravação de voz e transcrição pela IA (`expo-audio`, permissão `RECORD_AUDIO`)
- 🔊 Leitura em voz alta dos resumos (`expo-speech`, em português)
- 🔔 Notificações e alarmes exatos para revisar (`expo-notifications`, `withExactAlarms`)
- 🔐 Token salvo no cofre do celular (`expo-secure-store`)
- 📴 **Funciona offline:** os dados ficam em cópia local (`AsyncStorage`) e uma fila sincroniza quando volta a internet

> 📦 Para gerar o APK/IPA, o projeto usa **EAS Build** (Expo Application Services), com perfis de desenvolvimento, preview e produção.

---

<a id="mcp"></a>

## 🔌 MCP (a "tomada universal")

O **Model Context Protocol** é um padrão que permite outros agentes de IA (como assistentes que você já usa) conversarem com o Gnosis. É como uma tomada: qualquer aparelho compatível consegue ligar.

- Expõe **67 ferramentas** em 14 grupos: matérias, tópicos, resumos, mapas mentais, flashcards, quizzes, plano, agenda, conversas, atividades, sessões de estudo, usuários e IA.
- Roda como servidor **HTTP stateless**, protegido por token Bearer.
- As sessões são criptografadas com **AES-256-GCM** e guardadas no PostgreSQL.
- Tem dois perfis: `core` (essencial) e `full` (tudo).
- URL de produção: `https://estudy-ia-mcp.onrender.com/mcp`.

---

<a id="como-rodar"></a>

## 🚀 Como rodar

### Antes de começar

| Requisito | Versão recomendada | Para que serve |
|---|---|---|
| Node.js | 22 ou superior | Rodar backend, site e MCP |
| npm | qualquer versão recente | Instalar as dependências |
| Docker + Docker Compose | recente | Subir o PostgreSQL sem instalar na máquina |
| Chave do Gemini | conta no Google AI Studio | Habilitar os recursos de IA |

> ⚠️ Sem a chave do Gemini o projeto roda normalmente, mas os recursos de IA não funcionam.

### Opção 1 — Docker (mais rápido)

```bash
git clone https://github.com/Tyago-santos/ia_study.git
cd ia_study

cp .env.example .env
# Edite o .env com POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB,
# JWT_SECRET e COOKIE_SECRET (os dois últimos são obrigatórios)

docker compose up --build
```

Isso sobe o **PostgreSQL** e o **backend**. ⚠️ O `docker-compose.yml` não repassa `GEMINI_API_KEY` — para usar IA, siga a Opção 2 ou adicione a variável ao serviço `backend` no compose.

### Opção 2 — Local (recomendado para usar IA)

**1. Banco de dados** (em um terminal):

```bash
cd ia_study
docker compose up -d postgres
```

**2. Backend** (outro terminal):

```bash
cd backend
npm install
cp .env.example .env
# Preencha: DATABASE_URL, JWT_SECRET, COOKIE_SECRET e GEMINI_API_KEY
npx prisma generate
npx prisma migrate deploy
npm run dev
```

**3. Site** (outro terminal):

```bash
cd frontend
npm install
cp .env.example .env
# VITE_API_URL=http://localhost:3002
npm run dev
```

**4. App celular** (outro terminal):

```bash
cd mobile
npm install
npx expo start
# Escaneie o QR Code com o Expo Go ou pressione a para abrir no Android
```

**5. Servidor MCP** (opcional):

```bash
cd mcp
npm install
cp .env.example .env
# Ajuste BACKEND_URL (dev usa http://localhost:3002)
npm run dev
```

### Portas usadas

| Serviço | Porta | Onde configurar |
|---|---|---|
| Backend (dev) | `3002` | `backend/.env` |
| Site (Vite) | `5173` | padrão do Vite |
| MCP | `3000` | `mcp/.env` |
| PostgreSQL | `5432` | `.env` da raiz |

### Variáveis de ambiente (nomes)

| Parte | Variáveis |
|---|---|
| Raiz (Docker) | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_PORT`, `BACKEND_PORT`, `JWT_SECRET`, `COOKIE_SECRET` |
| Backend | `PORT`, `JWT_SECRET`, `COOKIE_SECRET`, `DATABASE_URL`, `DIRECT_URL`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `FRONTEND_URL` |
| Site | `VITE_API_URL` |
| Mobile | `EXPO_PUBLIC_API_URL` |
| MCP | `BACKEND_URL`, `DATABASE_URL`, `MCP_ACCESS_TOKEN`, `MCP_SESSION_SECRET`, `MCP_PUBLIC_HOST`, `PORT`, `MCP_TOOL_PROFILE`, `MCP_SESSION_TTL_HOURS`, `NODE_ENV` |

---

<a id="deploy"></a>

## ☁️ Deploy

| Parte | Onde roda | Como |
|---|---|---|
| 🌐 Site | **Vercel** | `frontend/vercel.json` (rewrite SPA) |
| ⚙️ Backend | **Render** | `render.yaml` (container Docker + health check) |
| 🔌 MCP | **Render** | `render.yaml` (container Docker) |
| 📱 App | **Expo EAS** | `mobile/eas.json` (builds + atualizações OTA) |

---

<a id="testes"></a>

## 🧪 Testes

```bash
# Backend
cd backend && npm run test:run

# MCP
cd mcp && npm run test:run && npm run typecheck

# Site
cd frontend && npm run lint

# App
cd mobile && npm run lint
```

Hoje há testes automatizados no backend e no MCP (Vitest). Site e app têm lint, mas ainda sem suíte de testes.

---

<a id="stack"></a>

## 🛠️ Tecnologias usadas

| Parte | Stack |
|---|---|
| ⚙️ Backend | Node.js · Express 5 · TypeScript · Prisma 7 · PostgreSQL · JWT · bcrypt · Zod · Gemini · pdf-parse · Vitest |
| 🌐 Web | React 19 · Vite · TanStack Router/Query · Zustand · Tailwind 4 · React Flow · dnd-kit · Recharts · Zod |
| 📱 Mobile | Expo SDK 58 · React Native · Expo Router · TanStack Query · Zustand · AsyncStorage · Secure Store · styled-components |
| 🔌 MCP | MCP SDK v2 · Express · PostgreSQL (sessões cifradas) · Vitest |
| ☁️ Infra | Docker · Docker Compose · Render · Vercel · EAS |

---

<a id="estrutura"></a>

## 📁 Estrutura do projeto

```text
ia_study/
├── backend/        API REST, Prisma, migrações e integração com Gemini
├── frontend/       Site React (features por assunto)
├── mobile/         App Expo (telas por arquivo + recursos nativos)
├── mcp/            Servidor MCP com 67 ferramentas
├── docker-compose.yml   PostgreSQL + backend
├── render.yaml     Deploy do backend e do MCP
└── .specs-kit/     Especificações e plano do produto
```

Dentro de `backend`, `frontend` e `mobile`, o código é organizado por **funcionalidade** — cada pasta (`ai`, `flashcards`, `quiz`, `dashboard`...) tem seus próprios componentes, hooks, serviços e validações. Isso facilita mexer em uma parte sem quebrar as outras.

---

<a id="notas"></a>

## 📝 Notas importantes

- 📌 `backend/API_ROUTES.md`, `frontend/PRODUCT.md` e `mobile/README.md` são documentos **mais antigos** — descrevem parte do projeto como se ainda fosse mock/placeholder. O código atual é a fonte confiável.
- 📌 `docker-compose.yml` não inclui a chave do Gemini; use `backend/.env` para recursos de IA.
- 📌 Ainda não há pipeline de CI/CD configurado no repositório.

---

<div align="center">

Feito com ☕, 💚 e muita vontade de aprender por **Tiago Santos**

[![GitHub](https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tyago-santos)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tiago-santos-b10165376/)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-tiago-kjf4.onrender.com)

⭐ Se o projeto te ajudou, deixe uma estrela no repositório!

</div>
