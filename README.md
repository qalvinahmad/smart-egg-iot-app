<div align="center">
  <img src="assets/icon.png" alt="AyannaEgg icon" width="120" />
  <h1>AyannaEgg</h1>
  <p><b>IoT management dashboard for a closed-house layer farm — telemetry, egg grading, orders, staff, autopilot and a Telegram bot.</b></p>
  <p>
    <img src="https://img.shields.io/badge/Next.js-15-black?logo=next.js" alt="Next.js 15" />
    <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18" />
    <img src="https://img.shields.io/badge/Supabase-Postgres_%26_Realtime-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
    <img src="https://img.shields.io/badge/three.js-3D_map-000000?logo=three.js" alt="three.js" />
    <img src="https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white" alt="Telegram" />
  </p>
  <p><a href="https://egg-management-amber.vercel.app/"><b>Live demo</b></a> ·
     <a href="https://drive.google.com/file/d/1KODjUp01CFuaJN-eD-r3GiZ1VFeBfHXC/view">Promo video</a> ·
     <a href="https://drive.google.com/drive/folders/1lckFJGRT3mK2S_l38bomzKg3zlJZXP5D">Showcase folder</a></p>
</div>

> 🇮🇩 **Ringkasan:** AyannaEgg adalah dasbor manajemen peternakan ayam petelur closed-house berbasis IoT. Pemilik memantau kualitas udara dan sensor kandang, produksi dan grading telur, pesanan, kehadiran karyawan, serta peta 3D operasional. Tugas rutin dijadwalkan otomatis lewat Autopilot, dan bot Telegram mengirim laporan harian, peringatan sensor, dan asisten AI yang hanya bisa menjalankan aksi aman yang sudah ditentukan.

<p align="center"><img src="assets/promo.gif" alt="AyannaEgg promo" width="760" /></p>

## Preview

| | | |
|:-:|:-:|:-:|
| <img src="assets/preview-1.png" width="260" alt="Landing" /><br>Landing | <img src="assets/preview-2.png" width="260" alt="Closed-house command" /><br>Closed-house command | <img src="assets/preview-3.png" width="260" alt="Robotic farm map" /><br>Robotic farm map |
| <img src="assets/preview-4.png" width="260" alt="Analytics" /><br>Analytics | <img src="assets/preview-5.png" width="260" alt="Egg grading" /><br>Egg grading | <img src="assets/preview-6.png" width="260" alt="Air quality" /><br>Air quality |

## About

A closed-house layer farm runs on many small signals: ammonia and humidity in each barn, feed hoppers,
egg counts and grades, orders waiting to ship, and who is on shift. AyannaEgg brings them into one
dashboard, turns them into alerts and scheduled tasks, and pushes what matters to the owner on Telegram.

## Features

- **Barn telemetry** — air quality, temperature, humidity, water, waste and remote device control per barn.
- **Egg production & grading** — daily logs, automatic A/B/C grading and reject tracking.
- **Robotic farm map** — 3D/2D map of barns, docks and vehicles with shipment tracking.
- **Analytics** — production trend, efficiency, spending, market, survival and prediction.
- **Orders** — products, delivery orders and mortality log.
- **Staff** — directory, attendance (manual, RFID, face enrollment) and payroll data.
- **Autopilot** — scheduled jobs that create escalating tasks for people.
- **Telegram bot** — daily reports, de-duplicated sensor alerts and an AI assistant limited to a fixed set of checked farm actions.
- **Responsive** — usable on phones and desktops.

## Tech stack

| Area | Technology |
|---|---|
| Web app | Next.js 15 (App Router), React 18, Tailwind CSS, Radix UI, Framer Motion |
| Charts & 3D | Chart.js, Recharts, three.js / React Three Fiber |
| Data | Supabase (Postgres, Auth, Realtime, Storage, pg_cron) |
| Messaging | Telegram Bot API, OpenRouter (AI assistant) |
| Also | Expo / React Native mobile app, Rust edge API on Cloudflare Workers |
| Hosting | Vercel (app + cron) |

## Architecture

- **Web dashboard** — pages for housing, analytics, orders, staff, autopilot and documents; sign-in with Supabase Auth.
- **Supabase** — farm data with row-level security; realtime updates for sensor readings.
- **Scheduled jobs** — cron routes protected by a secret; they write tasks and notify the owner.
- **Telegram bot** — webhook protected by a secret token; only allow-listed chats get data; every AI action is validated again on the server and logged.

## Screenshots

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="assets/screenshots/02-signin-mobile.png" width="190" alt="Sign in (mobile)" /><br>Sign in | <img src="assets/screenshots/04-housing-mobile.png" width="190" alt="Housing (mobile)" /><br>Housing | <img src="assets/screenshots/08-analytic-mobile.png" width="190" alt="Analytics (mobile)" /><br>Analytics | <img src="assets/screenshots/10-roles-mobile.png" width="190" alt="Staff (mobile)" /><br>Staff |

| | |
|:-:|:-:|
| <img src="assets/screenshots/09-order-desktop.png" width="420" alt="Orders" /><br>Orders | <img src="assets/screenshots/10-roles-desktop.png" width="420" alt="Staff directory" /><br>Staff directory |
| <img src="assets/screenshots/11-vertical-farm-desktop.png" width="420" alt="Vertical farm" /><br>Vertical farm | <img src="assets/screenshots/12-autopilot-desktop.png" width="420" alt="Autopilot" /><br>Autopilot |

Screenshots use generated, fictional farm data.

More images and the promo video: [Google Drive showcase folder](https://drive.google.com/drive/folders/1lckFJGRT3mK2S_l38bomzKg3zlJZXP5D).

## Demo

- Web: https://egg-management-amber.vercel.app/
- Video: https://drive.google.com/file/d/1KODjUp01CFuaJN-eD-r3GiZ1VFeBfHXC/view

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
technical review; please get in touch through GitHub.

## Contact

Alvin Ahmad · GitHub [@qalvinahmad](https://github.com/qalvinahmad)

## License

© 2026 Alvin Ahmad. Shared for portfolio viewing only; no licence is granted to copy or reuse the app, its content or its assets.
