<div align="center">

<img src="assets/banner.png" alt="JC TEAM · JOINCODER Dev" width="100%">

# ⚡ JC TEAM · JOINCODER Dev

**LEARN • CODE • BUILD**

*Real business systems, built step by step by team JOINCODER in Kampot, Cambodia – and shared with you.*

[![YouTube JC TEAM](https://img.shields.io/badge/YouTube-JC%20TEAM-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@joincoderdev)
[![YouTube JOINCODER](https://img.shields.io/badge/YouTube-JOINCODER-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@joincoder)
[![TikTok](https://img.shields.io/badge/TikTok-Source%20Code-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@sourcecode)
[![Facebook](https://img.shields.io/badge/Facebook-REAN--iT-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/reanprogramming)
[![Telegram](https://img.shields.io/badge/Telegram-Support-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/REANITOFFICIAL)
[![Website](https://img.shields.io/badge/Web-reanprogramming.com-1FA7E0?style=for-the-badge&logo=googlechrome&logoColor=white)](https://reanprogramming.com)

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0078D4?style=flat-square&logo=windows&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Telegram Bot](https://img.shields.io/badge/Telegram%20Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white)

</div>

---

## 📺 What this repo is

This is the home of the **JC TEAM** YouTube channel – the *development* channel of **JOINCODER**.

| Channel | What you see there |
|:--|:--|
| 🎬 [**@joincoderdev – JC TEAM**](https://www.youtube.com/@joincoderdev) | How we build: new features, fixes, database design, day by day |
| 🎓 [**@joincoder – JOINCODER**](https://www.youtube.com/@joincoder) | Finished systems, tutorials, **free source code** |

For every video we post you will find here: 📄 description + captions + hashtags · 🗄️ SQL scripts and config files shown in the video · 📘 install & user guides (PDF).

---

## 💡 Our idea

> **We don't sell software. We build tools anyone can use – and we build trust.**

| | Principle | What it means for you |
|:--:|:--|:--|
| 🆓 | **Free to use** | Our systems are free. You only contact us to get an activation key. |
| 🔌 | **Offline first** | Runs on your own PC / server with SQL Server. No internet needed to work. |
| 🔒 | **Your data stays yours** | The database is on your machine. Backups are yours. |
| 🏪 | **Built for real business** | Every system comes from a real clinic, shop or team using it every day. |
| 🧠 | **Learn with us** | We show the code, the database and the mistakes – so you can build your own. |

---

## 🧩 Our systems

### 🏥 Clinic

<details open>
<summary><b>MetaHMS</b> – Clinic management system &nbsp; <code>C# WPF</code> <code>.NET 8</code> <code>SQL Server</code> &nbsp; 🟡 testing · go-live end 2026</summary>

- Front desk: check-in with ticket → doctor → consultation → prescription
- Pharmacy & stock: medicines, suppliers, purchase, transfer, count, write-off
- POS & cashier: invoices (A5 × 2 on A4), bank accounts, KHQR, pay-later
- IPD / ward: beds, deposit, final bill · Lab requests & results
- Patient documents (scanned files on server) · Telegram alerts per branch
- Multi-branch, multi-brand data (`branch_code` in every table), job-based user profiles
- 📘 User guide EN + KH (120+ pages)
</details>

<details>
<summary><b>TTS-HMS</b> – Clinic system in live use &nbsp; <code>C# WinForms</code> <code>.NET 4.8</code> <code>SQL Server 2008 R2+</code> &nbsp; 🟢 live at branches</summary>

- Running daily at client clinics since the start of JOINCODER
- Account payable, invoices, stock, yearly document numbering
- Telegram alerts routed through our Laravel API
- Updates are delivered as version packs (SQL + Excel templates + forms)
</details>

### ☕ Coffee shop

<details>
<summary><b>MetaCoffee (MC SYSTEM)</b> – Coffee POS for touch screens &nbsp; <code>C# WPF</code> <code>.NET 8</code> <code>SQL Server</code> &nbsp; 🟡 testing</summary>

- Sell screen made for touch · minimalist "Kampot heritage" design
- Members with QR member ID · loyalty points ($1 = 1 point) · rewards
- Payment: cash, 2 banks with KHQR per branch, balance / top-up
- One central database, many branches · end-of-day sync to the API
- Telegram alerts to registered groups per branch
</details>

### 🏨 Resort

<details>
<summary><b>MetaStay</b> – Resort / room management &nbsp; <code>C# WPF</code> <code>SQL Server</code> &nbsp; 🟡 building</summary>

- Rooms, bookings, deposits, bills
- Telegram register workflow (groups & staff per branch, approve / reject)
- Shares the Telegram agent code base with MetaCoffee
</details>

### 🔧 Garage & engineering

<details>
<summary><b>KANGEA Hub</b> – Garage and engineering team workflow &nbsp; <code>C# WPF</code> <code>.NET 8</code> <code>SQL Server</code> &nbsp; 🟡 building</summary>

- Garage module: jobs, invoices, payments in USD + KHR
- Engineering module: sites, reports, bookings
- Each team sees only its own menu · own reusable control library
</details>

<details>
<summary><b>KANGEA App (ការងារ KANGEA)</b> – Manager app &nbsp; <code>Flutter</code> <code>Material</code> &nbsp; 🟡 building</summary>

- Store summaries, invoices and graphs for managers – on Windows, Mac and phone
- Profiles: manager, cashier, reporter · data from the Laravel API (24–48 h window)
</details>

<details>
<summary><b>CUS System</b> – Customer information system &nbsp; <code>Vue.js</code> <code>Midone</code> &nbsp; 🟡 requirements</summary>

- One shared customer list for the engineering team and the garage team
- Customer profile · projects & sites · quotes, contracts, billing · follow-up
- Builds as website, Windows app and Mac app
</details>

### ☁️ Platform

<details>
<summary><b>Laravel API</b> – Central API for all systems &nbsp; <code>Laravel</code> <code>MySQL</code> &nbsp; 🟢 live at reanprogramming.com</summary>

- Sign-in and brand registration for the desktop apps
- Telegram module: messages, files and reports to subscribed users
- Short-term store (24–48 h) for end-of-day data from each store
- Limits (file size etc.) kept in a table, not in code
</details>

<details>
<summary><b>JOINCODER License Manager (JLM)</b> – Offline activation keys &nbsp; <code>C# WPF</code> <code>Material Design</code> <code>SQL Server</code> &nbsp; 🟢 ready</summary>

- One key per store database, tied to the main server PC
- Free limits + Pro edition · alert 1 week before expiry · report-only after expiry
- A restored backup on another PC runs report-only
- Used by MetaHMS first, then MetaCoffee and KANGEA Hub
</details>

### 🛒 Free source code

<details>
<summary><b>Laravel POS</b> – Free POS source code &nbsp; <code>Laravel 11</code> <code>MySQL</code> &nbsp; 🟢 published on @joincoder</summary>

- Superadmin, admin and customer roles · purchases & suppliers · delivery
- Coffee POS edition with admin dashboard
- Download links are in the video descriptions on [@joincoder](https://www.youtube.com/@joincoder)
</details>

---

## 🚀 How to get a system

```
1. Watch the demo      →  youtube.com/@joincoder
2. Download            →  installer + guide from the video description
3. Install             →  SQL Server + the app on your PC (video included)
4. Get your free key   →  t.me/REANITOFFICIAL
```

---

## 🌐 Follow the team

| Platform | Link | What you get |
|:--|:--|:--|
| 🎬 YouTube – JC TEAM | https://www.youtube.com/@joincoderdev | Development videos of all our projects |
| 🎓 YouTube – JOINCODER | https://www.youtube.com/@joincoder | System demos, tutorials, free source code |
| 🎵 TikTok – Source Code | https://www.tiktok.com/@sourcecode | Short project clips (English) |
| 📘 Facebook – REAN-iT រៀនអាយធី | https://www.facebook.com/reanprogramming | Coding & IT content in Khmer |
| 🌍 Website | https://reanprogramming.com | System demos and guides |
| 🐙 GitHub | https://github.com/joincoderdev | Installers, scripts, video files |
| 💬 Telegram support | https://t.me/REANITOFFICIAL | Keys, questions, bug reports |

---

## ❤️ Support the team

⭐ Star this repo · 👍 Like & subscribe on YouTube · 💬 Tell us which system you want to see next

<div align="center">

**© JOINCODER · Kampot, Cambodia**
*LEARN • CODE • BUILD*

</div>
