<div align="center">

# Alexander · QA Lead

**I test fintech and blockchain products. I also built and shipped my own mobile app — from idea to store.**

[![Русский](https://img.shields.io/badge/Русский-README-2EA44F?style=flat-square)](./README_RU.md)
[![Telegram](https://img.shields.io/badge/Telegram-@leenominai-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/leenominai)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-leenominai-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leenominai)
[![GitLab](https://img.shields.io/badge/GitLab-Leenominai-FC6D26?style=flat-square&logo=gitlab&logoColor=white)](https://gitlab.com/Leenominai)

</div>

## 👋 About me

QA engineer with 3+ years of experience, currently leading a team on fintech and blockchain projects: crypto exchanges, P2P platforms, crypto wallets, blockchain games. I own the testing process and releases, from planning to launch, and specialise in complex web and mobile apps built on microservices.

In 2026 I single-handedly built and released my own app, **Pettotec**. Now I look at quality from both sides: as a tester and as a product author.

## 🐾 Pettotec — my product

<table>
<tr>
<td>

**A free, offline-first pet care app.** Medical records, vaccinations, feeding and medication reminders. No account, no ads, no internet required — all data stays on the device.

[![RuStore](https://img.shields.io/badge/RuStore-download-0077FF?style=for-the-badge)](https://www.rustore.ru/catalog/app/com.pettotec.app)
[![Legal](https://img.shields.io/badge/Privacy_&_Terms-555?style=for-the-badge)](https://leenominai.github.io/pet_app_legal/)

- **Role:** everything — product, Figma design, development, testing, legal documents, store publishing and support
- **Stack:** Flutter · Dart 3 · Drift (SQLite) · Provider · local notifications · fl_chart
- **Scale:** ~100k lines of code, 2,000+ automated tests, 1,400+ commits, 26 database schema versions with verified migrations
- **Status:** on RuStore since September 2026 · Google Play — end of 2026 · iOS — 2027

</td>
</tr>
</table>

<details>
<summary><b>Engineering decisions I'm proud of</b></summary>

- **Reliable Android reminders** — found why the OS "loses" alarms after idle periods; built schedule resync, time-zone and DST handling, with tests for transition days.
- **Migrations without data loss** — frozen schemas, every migration run in tests, database snapshot before upgrading.
- **Privacy-safe diagnostic log** — personal data is scrubbed automatically and verified by a test; the user decides whether to send it.
- **Design system guarded by tests** — WCAG contrast (text ≥ 4.5:1, icons ≥ 3:1), spacing/type/motion scales; tests forbid magic numbers and untranslated strings.
- **Accessibility** — 48 dp touch targets, large fonts without broken layouts, reduced motion.
- **Process** — release plans, audits, on-device test checklists. I work with AI assistants (Claude Code, Cursor) as pair partners; decisions and responsibility stay with me.

</details>

## 🧪 Core QA skills

| Area | Tools and practices |
|---|---|
| Testing types | functional, regression, integration, UI/UX, API, exploratory, cross-platform; Shift Left, RCA |
| API | REST, HTTP, Postman (collections, environments, scripts, chaining), Swagger/OpenAPI, webhooks, sockets |
| Traffic | DevTools (Network, Console, Performance), Fiddler (incl. AutoResponder), Proxyman |
| Data | SQL (multi-table JOINs), JSON, XML |
| Environment | Docker / docker-compose, Linux, Git / GitLab, CI/CD |
| Test management | Jira, YouTrack, Sitechko |
| Also | AI-assisted testing, log analysis, blockchain and crypto projects |

## 🛠 Early projects

Python study and test-assignment projects after Yandex Practicum.

| Project | What it is | Stack |
|---|---|---|
| [cash_machine](https://github.com/Leenominai/test_cash_machine) | Receipts API with PDF export and QR codes | Django, DRF, Jinja2, pdfkit |
| [filemanager](https://github.com/Leenominai/test_picasso) | File upload with asynchronous processing | Django, DRF, Celery |
| [team-platform](https://github.com/Leenominai/team-platform2) | Team, task and time management | Django, Docker |
| ambassador_onboarding | Telegram bot for Yandex's ambassador programme (team project, closed source) | Aiogram, SQLAlchemy, Google API |

All repositories are in the [Repositories](https://github.com/Leenominai?tab=repositories) tab.

## 📬 Contact

Telegram — [@leenominai](https://t.me/leenominai) · LinkedIn — [leenominai](https://www.linkedin.com/in/leenominai)
