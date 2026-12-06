# Yakup Çeri

**AI-Assisted Software Developer** | İzmir, Türkiye | Open to roles in İzmir, İstanbul or remote

I build live products with Claude Code. Claude Code writes the code; I design the product, split the work across custom sub-agents and skills, have the output checked by tests and reviewer agents, and ship it. I find and fix problems through agents and skills built for the job rather than by reading the code line by line, and go into the code when needed. My foundation is Java/Spring Boot and SQL projects I wrote by hand. My products run on Python, FastAPI, PostgreSQL and the Claude API.

Türkçe özet için [aşağıya bak](#türkçe-özet).

## What I am working on

### Çiftlik Cepte

A phone-first management system for dairy farms. Live at [ciftlikcepte.com](https://ciftlikcepte.com). Built with Claude Code since November 2026, with 8 active users.

- One panel for herd, milk, pregnancy, calf, feed and ration, expense and revenue tracking.
- A chat assistant on the Claude API turns a farmer's sentence into a record. It writes nothing without the user's approval, and no financial data is sent to the model.
- Made for several farms: data kept apart between farms, roles (manager, vet), PDF reports, web push notifications and daily backups.
- Developed with 14 custom sub-agents and 13 project-specific skills, including separate reviewer agents for security, database changes, calculation accuracy, accessibility and pre-release checks.
- Quality is kept with more than 2,000 automated test cases, static analysis and security scans (ruff, bandit, pip-audit); the calculation code is also tested with mutation testing.

The code is in a private repository, so this section describes the product, not its source.

## How I work with AI

Claude Code writes the code. The rest is my job:

1. **Design.** I decide what the product does and set the project rules (CLAUDE.md) that every agent follows.
2. **Split.** I break the work across custom sub-agents and skills: design, review, store copy, competitor analysis, release checks.
3. **Verify.** Tests, static analysis, security scans and reviewer agents check the work before it goes out.
4. **Ship.** I release the product and keep it live: Railway, Cloudflare Workers, the Chrome Web Store.

## Other work

### CineVocab

<a href="https://github.com/yakupceri/cinevocab-app"><img src="https://raw.githubusercontent.com/yakupceri/cinevocab-app/main/docs/store/promo-small-440x280.png" align="right" width="260" alt="CineVocab"></a>

A Chrome extension and web app that translates Prime Video, YouTube and Udemy subtitles word by word, saves the words to your account and turns them into quizzes and live duels. Built with Claude Code.

- Live on the [Chrome Web Store](https://chromewebstore.google.com/detail/glhogfbfbjifiihgffjpjgijkjplebkl). The web app runs on [Railway](https://cinevocab.up.railway.app).
- FastAPI and PostgreSQL backend: 32 tables, 135 HTTP endpoints, accounts, sessions and hashed passwords.
- Real-time duel rooms over WebSocket with live scoring and a leaderboard. Subtitle language detection and a foreign-word filter in the Manifest V3 extension.
- 6-language interface and an admin panel.
- 12 custom sub-agents for design, review, store copy, competitor analysis and release checks.

[Source code](https://github.com/yakupceri/cinevocab-app)
<br clear="right"/>

### Computer Sales System

A Spring Boot REST API for a computer store. [Source code](https://github.com/yakupceri/computer-sales-system-spring-boot)

- MySQL model with 10 tables. One endpoint filters, pages and sorts across 10 resources with JPA Specification.
- Orders run in one transaction and deduct stock under row locks. Swagger/OpenAPI documentation.
- I wrote the API code myself; the 28 JUnit/MockMvc tests were added with help from Claude Code and run on every push with GitHub Actions.

### Computer Store database

A sales database on SQL Server in third normal form, with key and CHECK constraints, transactions, triggers, functions and reporting views. [Source code](https://github.com/yakupceri/computer-store-sqlserver-db)

## Skills

- **AI-assisted development:** Claude Code, custom sub-agents, skills, hooks, project rules with CLAUDE.md, Claude API (tool use), prompt writing
- **Backend:** Python, FastAPI, SQLAlchemy, Java, Spring Boot, Hibernate/JPA, REST API, WebSocket
- **Databases:** PostgreSQL, MySQL, SQL Server, SQLite
- **Web:** JavaScript, HTML/CSS, Jinja, Chrome Extension (Manifest V3)
- **Quality and delivery:** pytest, JUnit, MockMvc, mutation testing, ruff, bandit, pip-audit, GitHub Actions, Git/GitHub, Railway, Cloudflare Workers, Postman

## Background

- **Çiftlik Cepte**, Founder and Product Developer, Nov 2026 to present.
- **Onur Enerji**, Backend Developer (Intern), Jul to Aug 2025. Database operations with Spring Boot and Hibernate (JPA), a dynamic filtering layer that builds SQL queries from user criteria, a layered architecture.
- **Eldor Corporation**, IT Staff (Intern), Jan to Feb 2025. SQL queries, data validation support, basic network device setup and hardware fault diagnosis.
- **İzmir University of Economics**, Computer Programming (Associate Degree), 2023 to 2025.
- Gameathon 4.0, İzmir University of Economics Vocational School, Mentoring (2024). Introduction to Cybersecurity, Cisco (2023).

## Contact

- LinkedIn: [linkedin.com/in/yakupceri](https://www.linkedin.com/in/yakupceri/)
- Product: [ciftlikcepte.com](https://ciftlikcepte.com)

---

## Türkçe özet

**Yapay Zekâ Destekli Yazılım Geliştirici** | İzmir | İzmir, İstanbul ya da uzaktan çalışmaya açığım.

Claude Code ile canlıya çıkmış ürünler geliştiriyorum. Kodu Claude Code yazıyor; ürünü ben tasarlıyor, işi özel alt ajanlara ve skill'lere bölüyor, çıktıyı test ve denetçi ajanlarla doğrulatıp yayına alıyorum. Sorunları kodu satır satır okuyarak değil, o iş için kurduğum ajan ve skill'lerle buldurup çözdürüyorum; gerekirse koda iniyorum. Temelim elle yazdığım Java/Spring Boot ve SQL projeleri. Ürünlerimde Python, FastAPI, PostgreSQL ve Claude API kullanıyorum.

- **Çiftlik Cepte** ([ciftlikcepte.com](https://ciftlikcepte.com)): süt çiftlikleri için telefondan kullanılan yönetim sistemi, 8 aktif kullanıcısı var. Sürü, süt, gebelik, buzağı, yem ve rasyon, gider ve ciro takibi tek panelde. Claude API ile çalışan sohbet asistanı çiftçinin cümlesini kayda çevirir, kullanıcı onaylamadan hiçbir şey yazmaz. 14 özel alt ajan, projeye özel 13 skill, 2.000'i aşkın otomatik test durumu. Kodu gizli depoda olduğu için burada yalnız ürünü anlatıyorum.
- **CineVocab** ([kod](https://github.com/yakupceri/cinevocab-app)): Prime Video, YouTube ve Udemy altyazılarını kelime kelime çeviren Chrome eklentisi ve web uygulaması. Chrome Web Store'da yayında. 32 tablo, 135 HTTP uç noktası, WebSocket ile canlı düello odaları. Claude Code ile geliştirildi.
- **Computer Sales System** ([kod](https://github.com/yakupceri/computer-sales-system-spring-boot)): Spring Boot REST API, kodunu kendim yazdım. JPA Specification ile dinamik filtreleme, satır kilidiyle stok düşen sipariş akışı, GitHub Actions'ta 28 JUnit/MockMvc testi.

Eğitim: İzmir Ekonomi Üniversitesi, Bilgisayar Programcılığı (Önlisans), 2023 - 2025. Staj: Onur Enerji (Backend, 2025), Eldor Corporation (BT, 2025).

İletişim: [LinkedIn](https://www.linkedin.com/in/yakupceri/)
