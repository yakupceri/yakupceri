<img src="./assets/banner.svg" alt="Yakup Çeri, AI-Assisted Software Developer" width="100%">

<p align="center">
  <a href="https://www.linkedin.com/in/yakupceri/"><img src="https://img.shields.io/badge/LinkedIn-yakupceri-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://ciftlikcepte.com"><img src="https://img.shields.io/badge/Live-ciftlikcepte.com-0F766E?style=flat-square" alt="ciftlikcepte.com"></a>
  <a href="https://chromewebstore.google.com/detail/glhogfbfbjifiihgffjpjgijkjplebkl"><img src="https://img.shields.io/badge/Chrome_Web_Store-CineVocab-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="CineVocab on the Chrome Web Store"></a>
</p>

I build live products with **Claude Code**. Claude Code writes the code; I design the product, split the work across custom sub-agents and skills, have the result checked by tests and reviewer agents, and ship it. When something breaks, I find and fix it through agents built for the job. My foundation is Java/Spring Boot and SQL projects I wrote by hand.

**Open to roles in İzmir, İstanbul or remote.** · [Türkçe özet ↓](#türkçe-özet)

## 🚀 What I have shipped

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ciftlikcepte.com"><img src="./assets/ciftlik-cepte.jpg" alt="Çiftlik Cepte: the landing page with the phone panel and the AI assistant (demo data)" width="100%"></a>
      <h3>Çiftlik Cepte</h3>
      <p>A phone-first management system for dairy farms. <b>Live, with 8 active users.</b></p>
      <ul>
        <li>Herd, milk, pregnancy, feed and ration, expense and revenue in one panel</li>
        <li>Claude API chat assistant: turns a farmer's sentence into records, writes nothing without approval, sends no financial data to the model</li>
        <li>Multi-farm setup with data isolation, roles, PDF reports, push notifications and daily backups</li>
        <li>14 custom sub-agents, 13 skills, 2,000+ test cases</li>
      </ul>
      <p><a href="https://ciftlikcepte.com">ciftlikcepte.com</a> · private code, product only</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/yakupceri/cinevocab-app"><img src="./assets/cinevocab.png" alt="CineVocab: word-by-word subtitle translation" width="100%"></a>
      <h3>CineVocab</h3>
      <p>Learn a language from the shows you already watch. <b>Live on the Chrome Web Store.</b></p>
      <ul>
        <li>Translates Prime Video, YouTube and Udemy subtitles word by word</li>
        <li>Saved words become quizzes and live duels over WebSocket</li>
        <li>FastAPI + PostgreSQL backend: 32 tables, 135 endpoints</li>
        <li>6-language interface, admin panel, 12 custom sub-agents</li>
      </ul>
      <p><a href="https://github.com/yakupceri/cinevocab-app">Code</a> · <a href="https://cinevocab.up.railway.app">Web app</a> · <a href="https://chromewebstore.google.com/detail/glhogfbfbjifiihgffjpjgijkjplebkl">Chrome Web Store</a></p>
    </td>
  </tr>
</table>

## 🤖 How I build with AI

```mermaid
flowchart LR
    A["💡 Idea"] --> B["📐 Design<br/>rules in CLAUDE.md"]
    B --> C["🧩 Split<br/>sub-agents + skills"]
    C --> D["⚙️ Claude Code<br/>writes the code"]
    D --> E["🔍 Verify<br/>tests + reviewer agents"]
    E -->|issue found| C
    E --> F["🚀 Ship<br/>Railway · Cloudflare · Chrome Web Store"]
```

- **Design:** I decide what the product does and write the project rules every agent follows.
- **Split:** each job gets its own agent: design, security review, database changes, calculation checks, release checks.
- **Verify:** automated tests, static analysis, security scans and reviewer agents check the work before it goes out.
- **Ship:** I release and keep the product live.

## 🛠️ Hand-written foundation

**[Computer Sales System](https://github.com/yakupceri/computer-sales-system-spring-boot)**: a Spring Boot REST API I wrote myself. One endpoint filters, pages and sorts across 10 resources with JPA Specification; orders run in one transaction with row locks. 28 JUnit/MockMvc tests (added with help from Claude Code) run on GitHub Actions.

**[Computer Store](https://github.com/yakupceri/computer-store-sqlserver-db)**: a SQL Server sales database in 3NF with constraints, transactions, triggers, functions and reporting views.

## 🧰 Tech

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,postgres,java,spring,mysql,js,html,css,githubactions,git,cloudflare&theme=dark" alt="Python, FastAPI, PostgreSQL, Java, Spring, MySQL, JavaScript, HTML, CSS, GitHub Actions, Git, Cloudflare">
</p>

**AI tools:** Claude Code (sub-agents, skills, hooks, CLAUDE.md) · Claude API (tool use) · **Also:** SQLAlchemy, Hibernate/JPA, WebSocket, SQL Server, Chrome Extension (MV3), pytest, JUnit, Railway

## 📍 Background

| | | |
|---|---|---|
| **Çiftlik Cepte** | Founder and Product Developer | Nov 2026 – now |
| **Onur Enerji** | Backend Developer (Intern) · Spring Boot, JPA Specification | Jul – Aug 2025 |
| **Eldor Corporation** | IT Staff (Intern) · SQL, network devices | Jan – Feb 2025 |
| **İzmir University of Economics** | Computer Programming (Associate Degree) | 2023 – 2025 |

---

<details>
<summary><b>🇹🇷 Türkçe özet</b></summary>

<h3 id="türkçe-özet">Yapay Zekâ Destekli Yazılım Geliştirici</h3>

Claude Code ile canlıya çıkmış ürünler geliştiriyorum. Kodu Claude Code yazıyor; ürünü ben tasarlıyor, işi özel alt ajanlara ve skill'lere bölüyor, sonucu testlerle ve denetçi ajanlarla doğrulatıp yayına alıyorum. Sorunları da o iş için kurduğum ajanlarla buldurup çözdürüyorum. Temelim elle yazdığım Java/Spring Boot ve SQL projeleri. İzmir, İstanbul ya da uzaktan çalışmaya açığım.

- **Çiftlik Cepte** ([ciftlikcepte.com](https://ciftlikcepte.com)): süt çiftlikleri için telefondan kullanılan yönetim sistemi, 8 aktif kullanıcısı var. Claude API ile çalışan sohbet asistanı, 14 özel alt ajan, 13 skill, 2.000'i aşkın test durumu.
- **CineVocab** ([kod](https://github.com/yakupceri/cinevocab-app)): altyazıları kelime kelime çeviren Chrome eklentisi ve web uygulaması; Chrome Web Store'da yayında.
- **Computer Sales System** ([kod](https://github.com/yakupceri/computer-sales-system-spring-boot)): kendi yazdığım Spring Boot REST API.

</details>
