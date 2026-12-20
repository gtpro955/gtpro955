## Hi, I'm Lester (Gtpro95) 👋

I'm an IT student working toward a career as a **cybersecurity engineer**. I'm currently in a
**B.S. in Information Technology with a concentration in Cybersecurity** (Campus, 2026–2028).

I learn best by building real things and then trying to break them. Right now that means a small
online store for a local business and an Android game I made in Unity.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-1f2937?style=flat-square&logo=python&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-1f2937?style=flat-square&logo=javascript&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-1f2937?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-1f2937?style=flat-square&logo=supabase&logoColor=white">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-1f2937?style=flat-square&logo=cloudflare&logoColor=white">
  <img alt="C#" src="https://img.shields.io/badge/C%23-1f2937?style=flat-square&logo=csharp&logoColor=white">
  <img alt="Unity" src="https://img.shields.io/badge/Unity-1f2937?style=flat-square&logo=unity&logoColor=white">
</p>

---

### 🛒 Online store for a small business

<sub>Client project · live in production · source code is private because it belongs to the client</sub>

A K-pop and anime store in Guatemala with a catalog, cart, checkout and an admin panel for
stock and orders. My main goal was simple: **someone who only has the public website should not
be able to see other customers' orders or change prices and stock.**

What I did to get there:
- Turned on row-level security in the database, so each role only gets the access it needs.
  Customers can't read orders at all; only the admin can.
- Orders go through a server function instead of being written straight from the browser.
- Closed public sign-ups and required two-factor authentication for the admin panel.
- Added a captcha (Cloudflare Turnstile) that is checked on the server, plus a way to block phone numbers that place fake orders.
- Added security headers (Content-Security-Policy, HSTS, no framing).
- Wrote a Python script that tries 36 things an attacker might do against the live API
  (read orders, edit stock, call internal functions, create an account, upload files).
  I run it after every database change, and all 36 have to fail.

**Things that went wrong and what I learned**
- After I updated the order function, the platform turned a JWT check back on by itself and the
  store stopped taking orders for about two minutes. I caught it by sending a test request after the
  deploy. Now I always test right after deploying, and I wrote it down in the project's manual.
- The new order-notification email didn't send because the function didn't have permission to read the order.
  I fixed it with a read-only permission on just those two tables instead of giving it full access.

---

### 🎮 Crossaroo (Android game)

<p align="center">
  <img src="assets/crossaroo_banner.png" alt="Crossaroo" width="85%">
</p>

A pixel-art arcade game about traveling from south to north across Latin America, crossing streets and
rivers in Colombia, Guatemala and Mexico. Made with Unity 6 and C#. It's in closed testing on Google Play
(v1.5.1, Christmas update).

<p align="center">
  <img src="assets/captura_01.png" width="23%">
  <img src="assets/captura_02.png" width="23%">
  <img src="assets/navidad_menu.png" width="23%">
  <img src="assets/navidad_santa.png" width="23%">
</p>

Security side of it:
- The signing key is never in the repository, and its passwords aren't saved in the project.
- Leaderboards use Google Play Games, so I don't keep accounts or personal data on my own servers.
- It has a published privacy policy and a completed Data safety form, and every version goes to testers before release.

---

### 📚 What I'm studying and where I'm headed

- **Studying:** B.S. in Information Technology, Cybersecurity concentration (Campus, 2026–2028).
- **Goal:** become a cybersecurity engineer.
- **Practicing:** thinking like an attacker when I test my own projects.

### 🔧 Coming next

- **Electronics:** starting hands-on projects with an electronics starter kit, to learn how hardware,
  sensors and microcontrollers work (and how they can be attacked and protected).
- **My own "Jarvis":** a personal voice assistant I'm planning to build, with a focus on keeping my data private and the assistant locked down.

### 📫 Contact

[proyectogtpro95@gmail.com](mailto:proyectogtpro95@gmail.com) · [LinkedIn](https://www.linkedin.com/in/lesterfigueroa)
