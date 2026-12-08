# 🚀 Awesome Browser-Based Code Viewer

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Browser-Based Code Viewer - Zero-Install Web IDEs, Instant GitHub1s Readers, Wasm Sandboxes, and AI Codebase Explorers" width="100%" />
</p>

## 🌐 Top Browser-Based Code Viewer & Web IDE Ecosystem

<div align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</div>

---

> 🌟 **The definitive curated directory of browser-based code viewers, zero-install Web IDEs, WebAssembly (Wasm) in-browser runtimes, cloud development environments (CDEs), semantic code search engines, and AI repository documentation explorers.** Whether you need **instant repository reading (`1s` / `.dev`)**, **cross-repo code search**, **self-hosted VS Code servers**, or **AI codebase wikis**, this guide covers the complete ecosystem.

---

## 📌 Overview

As developers review pull requests, explore unfamiliar open-source repositories, and prototype in the browser without local clones or environment setup, **Browser-Based Code Viewers & Web IDEs** have transformed static source trees into instant, interactive, VS Code-grade reading and execution workspaces.

This repository tracks the end-to-end browser-based code viewing and web IDE stack:

- ☁️ **SaaS / Hosted Platforms**: Instant URL-swap code readers (**github.dev**, **VS Code for the Web**, **GitHub Codespaces**), WebAssembly/MicroVM browser sandboxes (**StackBlitz**, **CodeSandbox**, **Replit**), enterprise code search & intelligence (**Sourcegraph**), and AI repository wiki/architecture explorers (**DeepWiki by Cognition**).

- 🛠️ **Open-Source GitHub Projects**: Instant `1s` repository viewers (**GitHub1s**, **GitLab1s**), self-hosted VS Code & cloud IDE servers (**code-server**, **OpenVSCode Server**, **Eclipse Theia**, **Gitpod / OpenVSX**), web code editors (**Monaco Editor**, **CodeMirror 6**, **Ace**), self-hosted code search & cross-referencing engines (**Zoekt**, **OpenGrok**, **Livegrep**, **Gitea**, **Forgejo**), and open AI repo wiki generators (**DeepWiki-Open**, **Gitingest**, **Repomix**).

- 📑 **Web Runtime & Code Intelligence Standards**: Open web technologies (`WebAssembly / WASI`, `WebContainers`, `Language Server Protocol (LSP)`, `Tree-sitter`, `SCIP / LSIF`) enabling zero-latency symbol navigation, syntax highlighting, and in-browser execution.

---

## 📑 Table of Contents

- [💡 What is a Browser-Based Code Viewer?](#-what-is-a-browser-based-code-viewer)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is a Browser-Based Code Viewer?



| Category / Layer | Execution & Rendering Model | Primary Focus |
|:---|:---|:---|
| **Instant URL-Swap Readers (`1s` / `.dev`)** | Client-Side GitHub/GitLab API + Monaco/VS Code Web | ⚡ Replacing `.com` with `.dev` or `1s.com` in any repository URL to browse file trees, search symbols, and review PRs in under a second with zero compute cost. |
| **Wasm & Cloud Sandbox Web IDEs** | WebContainers (Browser Wasm) or Cloud MicroVMs | 🚀 Booting full Node.js, Python, or Docker development environments directly inside a browser tab for live previews and collaborative coding. |
| **Semantic Code Search & AI Repo Wikis** | Trigram Indexing (`Zoekt`), `SCIP`, & LLM AST Parsing | 🔍 Navigating cross-repository symbol definitions (`Sourcegraph`, `OpenGrok`) or generating interactive architecture diagrams and docs (`DeepWiki`). |

---

## 📊 Sector Overview & Market Dynamics

> The cloud development environment (CDE) and browser-based code intelligence market exceeds **$3 billion** annually and is rapidly converging with **AI-assisted code comprehension**. Instant zero-compute readers (**github.dev**, **VS Code for the Web**, **GitHub1s**) have made pressing `.` on any GitHub repository standard developer muscle memory, while **StackBlitz** (creator of **Bolt.new** and **WebContainers**), **Replit**, **CodeSandbox**, **Sourcegraph**, and **DeepWiki** lead interactive execution, enterprise code search, and automated codebase understanding.

---

## ☁️ SaaS / Hosted Platforms


Below is a detailed comparison of commercial hosted browser-based code viewers, Web IDEs, and codebase intelligence platforms. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Architecture & Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[VS Code for the Web (`vscode.dev`)](https://vscode.dev)** | **~$3.1T+ Parent Market Cap** (NASDAQ: MSFT; $245B+ Microsoft annual revenue) | 🔷 Zero-install browser edition of Visual Studio Code opening local folders, GitHub repos, and Azure Repos directly in the browser with Web extensions. | 100% client-side browser runtime; no server-side terminal or compute | **$0/month** (Completely free web application hosted by Microsoft) | **Permanent Free Forever** (Unlimited client-side file and repo viewing/editing) |
| **[github.dev](https://github.dev)** | **~$3.1T+ Parent Market Cap** (Microsoft subsidiary; $2B+ GitHub ARR) | 🐙 Instant browser-based editor triggered by pressing `.` on any GitHub repository or PR, providing full VS Code UI, multi-file search, and Git commits. | Client-side VS Code Web hooked directly to GitHub REST/GraphQL APIs | **$0/month** (Free for all GitHub repositories and users) | **Permanent Free Forever** (Unlimited instant repo browsing and lightweight commits) |
| **[GitHub Codespaces](https://github.com)** | **~$3.1T+ Parent Market Cap** (Microsoft subsidiary; $2B+ GitHub ARR) | ☁️ Full cloud-hosted development environments backed by Docker containers and devcontainers, accessible via browser VS Code or local desktop IDEs. | Cloud Linux VMs (2-core to 32-core) with full terminal, ports, and GPU options | **Pay-as-you-go** (**$0.18/hour** for 2-core, **$0.36/hour** for 4-core + **$0.07/GB-mo** storage) | **Permanent Free Tier** (120 core-hours/month + 15GB storage free for personal accounts) |
| **[DeepWiki (Cognition)](https://deepwiki.com)** | **$4B+ Valuation** ($400M+ raised; creators of Devin) | 🧠 AI-powered repository explorer generating interactive documentation, architecture diagrams, and conversational Q&A for any public GitHub repo (`://deepwiki.com`). | Automated AST/codebase indexing + LLM documentation & Mermaid diagram synthesis | **$0/month** for public GitHub repositories; private repo indexing via **Devin** (starts at **$20/month** Core) | **Permanent Free Tier** (Unlimited free AI wikis & chat for public GitHub repositories) |
| **[Sourcegraph](https://sourcegraph.com)** | **$2.6B Valuation** ($225M+ raised, Series D unicorn) | 🔍 Enterprise code intelligence platform providing lightning-fast regex/structural code search across millions of repositories, `SCIP` symbol navigation, and **Cody** AI. | Distributed Zoekt trigram indexers + SCIP precise code intelligence | **~$49/user/month** (Enterprise Search; self-hosted & cloud) | **Free public code search** at `sourcegraph.com` + free open-source search engine (`Zoekt`) |
| **[Replit](https://replit.com)** | **$1.16B+ Valuation** ($220M+ raised, Series B+ unicorn) | 🟠 Browser-based collaborative IDE and AI software creation platform (**Replit Agent**) supporting 50+ languages, instant cloud deployments, and multiplayer editing. | Cloud Nix containers with Nix package manager, PostgreSQL, and live hosting | **$0/month** (Starter); **$25/month** ($20/mo billed annually for Replit Core with AI credits) | **Permanent Free Tier** (Public workspaces, basic compute, and limited Replit Agent trial) |
| **[StackBlitz](https://stackblitz.com)** | **~$700M+ Valuation** ($105M+ raised; creators of **Bolt.new**) | ⚡ Instant full-stack Web IDE powered by **WebContainers**—running Node.js, Vite, Next.js, and npm completely inside the browser via WebAssembly in milliseconds. | In-browser WebAssembly OS (**WebContainers**) with zero server latency | **$0/month** (Personal free tier); **$20/month** (Pro with private projects & higher limits) | **Permanent Free Tier** (Unlimited public projects & instant GitHub repo imports) |


---

## 🛠️ Open-Source GitHub Projects

### 🏆 Top Open-Source Repositories (Ranked by Stars)

Below are the leading open-source browser-based code viewers, self-hosted web IDEs, web code editors, code search engines, and AI repository documentation tools, **sorted by GitHub_Stars (descending)**:

| Rank | Repository | Category | Description |
|:---:|:---|:---|:---|
| 1 | **[coder/code-server](https://github.com/coder/code-server)** [![GitHub_Stars](https://img.shields.io/github/stars/coder/code-server?style=social&color=white)](https://github.com/coder/code-server/stargazers) | Self-Hosted Web IDE | Run VS Code on any remote machine and access it through a browser. |
| 2 | **[go-gitea/gitea](https://github.com/go-gitea/gitea)** [![GitHub_Stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social&color=white)](https://github.com/go-gitea/gitea/stargazers) | Self-Hosted Git & Code Viewer | Painless self-hosted all-in-one software development service with Git hosting, code review, and web repository browsing. |
| 3 | **[microsoft/monaco-editor](https://github.com/microsoft/monaco-editor)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/monaco-editor?style=social&color=white)](https://github.com/microsoft/monaco-editor/stargazers) | Web Code Editor | The browser-based code editor that powers VS Code, featuring IntelliSense, diffing, and syntax highlighting. |
| 4 | **[yamadashy/repomix](https://github.com/yamadashy/repomix)** [![GitHub_Stars](https://img.shields.io/github/stars/yamadashy/repomix?style=social&color=white)](https://github.com/yamadashy/repomix/stargazers) | AI Repo Explorer | Packs an entire repository into a single, AI-friendly file for feeding codebases to Large Language Models. |
| 5 | **[ajaxorg/ace](https://github.com/ajaxorg/ace)** [![GitHub_Stars](https://img.shields.io/github/stars/ajaxorg/ace?style=social&color=white)](https://github.com/ajaxorg/ace/stargazers) | Web Code Editor | High-performance embeddable code editor written in JavaScript (Ajax.org Cloud9 Editor). |
| 6 | **[conwnet/github1s](https://github.com/conwnet/github1s)** [![GitHub_Stars](https://img.shields.io/github/stars/conwnet/github1s?style=social&color=white)](https://github.com/conwnet/github1s/stargazers) | Instant `1s` Viewer | One second to read GitHub code with VS Code in the browser by changing `github.com` to `github1s.com`. |
| 7 | **[eclipse-theia/theia](https://github.com/eclipse-theia/theia)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-theia/theia?style=social&color=white)](https://github.com/eclipse-theia/theia/stargazers) | Cloud & Desktop IDE Platform | Open-source platform for building custom cloud and desktop IDEs and tools, including Theia AI. |
| 8 | **[AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)** [![GitHub_Stars](https://img.shields.io/github/stars/AsyncFuncAI/deepwiki-open?style=social&color=white)](https://github.com/AsyncFuncAI/deepwiki-open/stargazers) | AI Repo Wiki | Open-source AI-powered wiki generator for GitHub, GitLab, and Bitbucket repositories. |
| 9 | **[stackblitz/bolt.new](https://github.com/stackblitz/bolt.new)** [![GitHub_Stars](https://img.shields.io/github/stars/stackblitz/bolt.new?style=social&color=white)](https://github.com/stackblitz/bolt.new/stargazers) | AI Web IDE (WebContainers) | Prompt, run, edit, and deploy full-stack web applications directly in the browser via WebContainers. |
| 10 | **[coderamp-labs/gitingest](https://github.com/coderamp-labs/gitingest)** [![GitHub_Stars](https://img.shields.io/github/stars/coderamp-labs/gitingest?style=social&color=white)](https://github.com/coderamp-labs/gitingest/stargazers) | AI Repo Explorer | Replace `hub` with `ingest` in any GitHub URL to get a prompt-friendly extract of a codebase. |
| 11 | **[gitpod-io/gitpod](https://github.com/gitpod-io/gitpod)** [![GitHub_Stars](https://img.shields.io/github/stars/gitpod-io/gitpod?style=social&color=white)](https://github.com/gitpod-io/gitpod/stargazers) | Cloud Dev Environments | Developer platform for on-demand, automated cloud development environments. |
| 12 | **[codesandbox/codesandbox-client](https://github.com/codesandbox/codesandbox-client)** [![GitHub_Stars](https://img.shields.io/github/stars/codesandbox/codesandbox-client?style=social&color=white)](https://github.com/codesandbox/codesandbox-client/stargazers) | Browser Sandbox IDE | Online IDE and client-side bundler for rapid web development in the browser. |
| 13 | **[codemirror/dev](https://github.com/codemirror/dev)** [![GitHub_Stars](https://img.shields.io/github/stars/codemirror/dev?style=social&color=white)](https://github.com/codemirror/dev/stargazers) | Web Code Editor | Extensible, modular in-browser code editor (CodeMirror 6) built for mobile and desktop web apps. |
| 14 | **[gitpod-io/openvscode-server](https://github.com/gitpod-io/openvscode-server)** [![GitHub_Stars](https://img.shields.io/github/stars/gitpod-io/openvscode-server?style=social&color=white)](https://github.com/gitpod-io/openvscode-server/stargazers) | Self-Hosted Web IDE | Run upstream VS Code on a remote machine with access through a modern web browser from anywhere. |
| 15 | **[oracle/opengrok](https://github.com/oracle/opengrok)** [![GitHub_Stars](https://img.shields.io/github/stars/oracle/opengrok?style=social&color=white)](https://github.com/oracle/opengrok/stargazers) | Code Search & Cross-Ref | Fast and usable source code search and cross-reference engine written in Java. |
| 16 | **[livegrep/livegrep](https://github.com/livegrep/livegrep)** [![GitHub_Stars](https://img.shields.io/github/stars/livegrep/livegrep?style=social&color=white)](https://github.com/livegrep/livegrep/stargazers) | Code Search | Interactive regex source code search engine powering `livegrep.com`. |
| 17 | **[sourcegraph/zoekt](https://github.com/sourcegraph/zoekt)** [![GitHub_Stars](https://img.shields.io/github/stars/sourcegraph/zoekt?style=social&color=white)](https://github.com/sourcegraph/zoekt/stargazers) | Code Search | Fast trigram-based code search engine used by Sourcegraph. |
| 18 | **[surrealdb/surrealist](https://github.com/surrealdb/surrealist)** [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealist?style=social&color=white)](https://github.com/surrealdb/surrealist/stargazers) | Browser Query & Schema Viewer | Visual browser-based workbench and code/query editor for SurrealDB. |
| 19 | **[judge0/ide](https://github.com/judge0/ide)** [![GitHub_Stars](https://img.shields.io/github/stars/judge0/ide?style=social&color=white)](https://github.com/judge0/ide/stargazers) | Online Code Editor & Runner | Simple, free, and open-source online code editor and execution environment powered by Judge0. |
| 20 | **[sveltejs/svelte-repl](https://github.com/sveltejs/svelte-repl)** [![GitHub_Stars](https://img.shields.io/github/stars/sveltejs/svelte-repl?style=social&color=white)](https://github.com/sveltejs/svelte-repl/stargazers) | In-Browser REPL | The interactive in-browser `<Repl>` code editor and compiler component used on the Svelte website. |

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Browser-Based-Code-Viewer&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Browser-Based-Code-Viewer&type=date&legend=top-left)

---

## 💖 Support

🙏 **Thank you for exploring Awesome Browser-Based Code Viewer!** Maintaining and curating this directory takes time and effort. If you found this list helpful:

- ⭐ **Star** this repository to help others discover it!
- 🍴 **Fork** it to customize or contribute your favorite tools.
- 📣 **Share** it with your team, friends, and developer communities.
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing curation and open-source work!

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Feel free to open a pull request to add new browser-based code viewers, Web IDEs, or open-source tools, or open an issue to suggest updates.

---

## ⚖️ Disclaimer

This repository is a curated community resource. All trademarks, logos, and product names belong to their respective owners.
