<h1 align="center">Hi, I'm Ömer 👋</h1>

<p align="center">
  <b>Software Developer</b> · Ankara, Turkey<br>
  I build open-source developer tools for web performance and offline AI.
</p>

<p align="center">
  <a href="https://omerozkilic.github.io"><img src="https://img.shields.io/badge/Website-omerozkilic.github.io-222?style=flat-square&logo=githubpages&logoColor=white" alt="Website"></a>
  <!-- <a href="https://www.linkedin.com/in/YOUR-LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a> -->
  <!-- <a href="mailto:you@example.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a> -->
</p>

---

### About me

- 🛠️ I make tools that answer the questions developers actually ask, with no API keys, no accounts and deterministic output
- ⚡ Working on **[usertax](https://github.com/omerozkilic/usertax)**: what a pull request costs your users on web and mobile
- 📚 Working on **[Citewell](https://github.com/omerozkilic/citewell)**: an offline, citation-grounded RAG server for AI assistants
- 🇹🇷 Interested in Turkish-language search and NLP
- 🤝 Contributions welcome: both projects have issues labelled *help wanted*

### Projects

#### ⚡ [usertax](https://github.com/omerozkilic/usertax)

Measures what a pull request costs the people who use your app (JavaScript per route, Lighthouse metrics, React Native bundles and APK/AAB/IPA size) and explains **why** it changed. It matches the lockfile diff against source maps, so the PR comment names the dependency that added the bytes, not just that the bundle grew.

- Works with Vite, Next.js, Astro, SvelteKit, Nuxt, React Router, webpack, Rspack, Expo and bare React Native
- Budgets that fail the check, plus Lighthouse changes judged against measured noise
- Ships as a CLI (`npx @usertax/cli`), an MCP server for coding agents, and **[usertax-action](https://github.com/omerozkilic/usertax-action)**, a fork-safe GitHub Action on the Marketplace

`TypeScript` `Node.js` `GitHub Actions` `MCP` `React Native`

#### 📚 [Citewell](https://github.com/omerozkilic/citewell)

An offline document memory server for AI assistants (Claude Desktop, Claude Code, Cursor) built on MCP. Each passage it returns carries its file, page and a verbatim quote, so every answer can be checked against its source.

- Hybrid search (pgvector + PostgreSQL full-text, fused with RRF) and an optional reranker
- Proper Turkish support: stemming, correct İ/ı casing, and search without Turkish characters
- Fully local: no API key, one `docker compose up`, PostgreSQL as the only dependency

`Python` `FastAPI` `PostgreSQL` `pgvector` `MCP` `Docker`

### Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

### GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=omerozkilic&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=omerozkilic&layout=compact&hide_border=true&theme=transparent" alt="Top languages">
</p>
