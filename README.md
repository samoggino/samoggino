<h1 align="center">Hi, I'm Samoggino 👋</h1>

<p align="center">
  <b>Computer Science MSc student @ University of Bologna</b><br>
  DuxShell plugin author · Self-hosting &amp; Linux enthusiast 🐧
</p>

---

I graduated in **Information Science for Management** at the University of Bologna and I'm now in the second
year of my master's degree there. I like building tools I use every day, such as the two launcher plugins
below, and analysing networks and data to see what structure is really there. Outside university I self-host
my own services and spend too much time tweaking my Linux desktop and my Obsidian vault.

## ⭐ My DuxShell plugins

Two launcher plugins I designed and maintain for [DuxShell](https://duxlabs.dev/) (formerly
[DankMaterialShell](https://github.com/AvengeMedia/DankMaterialShell)), a Quickshell-based desktop shell for
Wayland. Both are written in **QML** and published in the shell's **official plugin registry**, so anyone can
install them from inside the shell.

> 🇮🇹 *A note for Italian readers: yes, I know how "Dux" sounds in Italian. I didn't choose the name: I was
> already using the shell, and writing plugins for it, back when it was still called DankMaterialShell.*

<table>
<tr>
<td width="50%" valign="top">

### [dankObsidian](https://github.com/Samoggino/dankObsidian) <img align="absmiddle" src="https://img.shields.io/github/stars/Samoggino/dankObsidian?style=flat&logo=obsidian&logoColor=white&labelColor=7C3AED" alt="stars">

Open your **Obsidian** vaults from the launcher.

- Vault list updated live: no shell reload when you add or remove a vault
- Custom icon for each vault (Material Symbols picker, emoji or icon theme)
- Hide vaults, open a vault's folder, custom trigger or always-active mode
- Works with both native and **Flatpak** Obsidian

</td>
<td width="50%" valign="top">

### [dankGithub](https://github.com/Samoggino/dankGithub) <img align="absmiddle" src="https://img.shields.io/github/stars/Samoggino/dankGithub?style=flat&logo=github&logoColor=white&labelColor=181717" alt="stars">

All your **GitHub** repositories in the launcher, **optionally including private ones**.

- Owned, collaborator and organization repositories, plus any public repo you pin by hand
- Multi-word search, sorted by latest activity
- Context menu: issues, pull requests, copy URL or SSH clone URL
- Token stored encrypted in the **system keyring**; cached list, so it answers instantly and works offline

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

Accepted in the registry with [PR #130](https://github.com/duxlabs-dev/dux-plugin-registry/pull/130)

<img src="https://raw.githubusercontent.com/Samoggino/dankObsidian/main/screenshot.png" alt="dankObsidian screenshot">

</td>
<td width="50%" align="center" valign="top">

Accepted in the registry with [PR #1203](https://github.com/duxlabs-dev/dux-plugin-registry/pull/1203)

<img src="https://raw.githubusercontent.com/Samoggino/dankGithub/main/screenshot.png" alt="dankGithub screenshot">

</td>
</tr>
</table>

## ⚙️ Systems & algorithms

The courses I consider the core of my background: how programs run, how to make them fast, and how to make
many machines work together.

- **Algorithms & Data Structures** · *BSc* · [exam exercises](https://github.com/Samoggino/algoritmi)<br>
  Complexity analysis, trees and graphs, shortest paths with Dijkstra on a binary heap, dynamic programming
  with memoization, Huffman codes. Exercises in **Java**.
- **Operating Systems + Lab** · *BSc* 🐧<br>
  Processes and threads, concurrency and synchronisation, scheduling, memory management, file systems.
  Practised every day since then, as a full-time Linux user.
- **Parallel Computing** · *MSc* 🚧<br>
  Shared-memory parallelism with **OpenMP** (loop scheduling, reductions), message passing with **MPI** and
  GPU programming with **CUDA**, run as batch jobs on **SLURM** clusters, with speed-up and efficiency
  measurements. In **C**.
- **Distributed Systems** · *MSc* 🚧<br>
  Peer-to-peer architectures without a central coordinator; consensus under crash failures (FloodSet),
  commit–reveal protocols, replication with backup nodes, at-least-once delivery with idempotent,
  deduplicated commands; fault-injection testing; **gRPC** and Protocol Buffers.

## 🎓 Education

**MSc, University of Bologna** · *2025 – present*
Artificial Intelligence, Natural Language Processing, Distributed Systems, Parallel Computing, Social Network
Analysis, Computer Graphics, Computational Imaging, Blockchain, Cybersecurity, Quantum Computing,
Decision Making with Constraint Programming.

**BSc in Information Science for Management, University of Bologna** · *2020 – 2025*
Thesis: *Oltre i blocchi*, a topological analysis of Bitcoin's **Lightning Network**
([PDF](https://github.com/samoggino/tesi/blob/main/simone_samoggia_tesi.pdf) · [slides](https://github.com/samoggino/tesi/blob/main/simone_samoggia_presentazione_tesi.pdf) · [code](https://github.com/Samoggino/tesi)).

## 💼 Experience

**Software Developer Intern, Gruppo Finmatica S.p.A.** · Bologna · *Autumn 2024*
- Compared open and closed LLMs, and running them locally versus in the cloud, for a healthcare
  document-assistant chatbot. Chose **Mistral**, run locally for privacy and cost reasons.
- Built the chatbot web app with **React**, **Next.js** and **TypeScript**, containerised with **Docker** and
  deployed to a company server for testing.
- Refactored an existing **Java/Gradle** service and added REST endpoints for client access to documents.
- Wrote **export-LDAP**, a **Java** REST controller that replaced an Oracle **PL/SQL** user-export
  procedure.

## 🚀 Selected projects

👥 = team project · 🚧 = work in progress

### Data & network science

| Project | What it is | Stack |
|---|---|---|
| [**Eurovision SNA**](https://github.com/Samoggino/social-network-analysis) 👥 | Jury and televote voting networks for 2016–2026 (20 directed weighted graphs). Reciprocity, triads, temporal persistence, communities and homophily, compared against MCMC null models with Holm correction, plus a predictive model of the televote. | Python, Gephi, LaTeX |
| [**Lightning Network topology**](https://github.com/Samoggino/tesi) | BSc thesis: whether the Lightning Network graph is scale-free or small-world, and how centralised it is (degree distribution, clustering, centrality, comparison with random graphs). [📄 Thesis](https://github.com/samoggino/tesi/blob/main/simone_samoggia_tesi.pdf) · [📊 Slides](https://github.com/samoggino/tesi/blob/main/simone_samoggia_presentazione_tesi.pdf) (in Italian). | Python, Cytoscape, Gephi |
| [**Obesity prediction**](https://github.com/Samoggino/obesity-prediction) | Statistics project: data cleaning, exploratory analysis, regression, and classification with logistic regression and SVM tuned by grid search. | Python, scikit-learn, statsmodels |

### Apps, web & graphics

| Project | What it is | Stack |
|---|---|---|
| [**P.E.D.R.O.**](https://github.com/Samoggino/PEDRO) 👥 | Android app that records physical activity, with automatic activity recognition, notifications, charts and a calendar view. MVVM architecture. | Kotlin, Jetpack Compose |
| [**Intermit**](https://github.com/Samoggino/Intermit) 🚧 | Android intermittent-fasting tracker with history and custom fasting plans; signed APK in Releases. | Kotlin, Compose, Room, Material 3 |
| [**QueryDB**](https://github.com/Samoggino/QueryDB) | Platform where teachers create SQL exercises and tests and students solve them and get graded, with rankings and messages. | PHP, MySQL, MongoDB |
| [**CardMaster**](https://github.com/serranoandre/CardMaster_progettoSWENG) 👥 | Web app to manage and trade collectible cards: collections, wishlists, decks and trade offers. Built with issues and PRs, in a 4-person team. | Java, GWT, Maven, JUnit |
| [**Squealer**](https://github.com/tommiquinta/Squealer) 👥 | A Twitter-like social network built for the Web Technologies course. | Next.js, React, Supabase, Tailwind |
| [**McQueen**](https://github.com/Samoggino/mcqueen-CG) 🚧 | Interactive 3D scene in raw **WebGL**: a car split into parts in Blender and loaded from OBJ, with textures, lighting, a Blender-style orbit camera and a control panel to lift the car and spin the wheels. | JavaScript, WebGL, GLSL, Blender |
| [**SPACCA**](https://github.com/Samoggino/SPACCA) 👥 | Desktop card game with multiplayer matches and an admin area. | Java, JavaFX |
| [**The Weeknd fan page**](https://github.com/Samoggino/TheWeeknd) | Unofficial fan site for the Digital Humanities exam, [live on GitHub Pages](https://samoggino.github.io/TheWeeknd/). | HTML, CSS |

## 🧠 What I know

- **LLMs in software**: some hands-on experience self-hosting open-weight models (Mistral, Qwen) with
  **Ollama** and **LM Studio**; using the model only to propose structured, validated JSON and leaving the
  decisions to deterministic code; prompting compared with fine-tuning.
- **Network & data science**: graph metrics (centrality, clustering, reciprocity, triads, communities,
  homophily), null models with MCMC edge swaps, multiple-testing correction, bootstrap confidence intervals.
- **Full-stack development**: REST APIs, **React**/**TypeScript**
  frontends, relational and document databases, multi-service setups with **Docker Compose**.
- **Self-hosting & Linux**: running services with Docker Compose, private networking and HTTPS with
  **Tailscale**, network-wide DNS filtering, **btrfs** snapshots and incremental backups; dotfiles kept in
  git across machines. Daily driver: CachyOS + Hyprland + DankMaterialShell + fish.

## 🛠️ Tech stack

**Languages**
<img align="absmiddle" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
<img align="absmiddle" src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" alt="Java">
<img align="absmiddle" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
<img align="absmiddle" src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black" alt="C">
<img align="absmiddle" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
<img align="absmiddle" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
<img align="absmiddle" src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white" alt="PHP">
<img align="absmiddle" src="https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white" alt="SQL">
<img align="absmiddle" src="https://img.shields.io/badge/QML-41CD52?logo=qt&logoColor=white" alt="QML">
<img align="absmiddle" src="https://img.shields.io/badge/Shell-4EAA25?logo=gnubash&logoColor=white" alt="Bash">
<img align="absmiddle" src="https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white" alt="LaTeX">

**Frameworks & libraries**
<img align="absmiddle" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
<img align="absmiddle" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
<img align="absmiddle" src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img align="absmiddle" src="https://img.shields.io/badge/gRPC-244c5a?logo=grpc&logoColor=white" alt="gRPC">
<img align="absmiddle" src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
<img align="absmiddle" src="https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black" alt="Hugging Face">
<img align="absmiddle" src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img align="absmiddle" src="https://img.shields.io/badge/OpenMP_%2F_MPI-555555" alt="OpenMP / MPI">
<img align="absmiddle" src="https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white" alt="CUDA">
<img align="absmiddle" src="https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white" alt="WebGL">

**Data & tools**
<img align="absmiddle" src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
<img align="absmiddle" src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
<img align="absmiddle" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
<img align="absmiddle" src="https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white" alt="Ollama">
<img align="absmiddle" src="https://img.shields.io/badge/LM_Studio-4338CA" alt="LM Studio">
<img align="absmiddle" src="https://img.shields.io/badge/Gephi-2C2C2C" alt="Gephi">
<img align="absmiddle" src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git">
<img align="absmiddle" src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black" alt="Linux">
<img align="absmiddle" src="https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white" alt="Tailscale">

## 🌍 Languages

🇮🇹 Italian · 🇬🇧 English

## 📫 Contact

[![Email](https://img.shields.io/badge/Email-btc195%40protonmail.com-6D4AFF?logo=protonmail&logoColor=white)](mailto:btc195@protonmail.com)
<!-- TODO: add LinkedIn if you want it here
[<img align="absmiddle" src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn">](https://www.linkedin.com/in/...)
-->
