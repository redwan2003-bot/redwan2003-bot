<div align="center">

# Redwan Ahmmed

**Co-Lead Product & Systems Engineer @ kathalTech Industries · Additive Manufacturing Lead @ Kerf 3D**

Embedded IoT (ESP32) · Production Full-Stack Web Systems · Precision FDM 3D Manufacturing — Dhaka, Bangladesh

[[https://img.shields.io/badge/LinkedIn-Redwan%20Ahmmed-0A66C2?style=flat-square&logo=linkedin&logoColor=white]](https://www.linkedin.com/in/redwanahmmed/)
[[https://img.shields.io/badge/kathalTech-kathaltech.com-1F6F54?style=flat-square]](https://kathaltech.com)
[[https://img.shields.io/badge/Kerf%203D-kerf3d.store-C25327?style=flat-square]](https://kerf3d.store)
[[https://img.shields.io/badge/Email-reahs302444%40gmail.com-1D726B?style=flat-square&logo=gmail&logoColor=white]](mailto:reahs302444@gmail.com)

</div>

---

### About Me

I engineer connected hardware products and the production software systems behind them—taking builds from parametric CAD/DFM and custom PCBs through embedded ESP32 firmware, native mobile companion apps, full-stack control planes, and finished FDM manufacturing.

Currently working across two synchronized brands in Dhaka:

- **Co-Lead Product & Systems Engineer @ [kathalTech Industries](https://kathaltech.com)** *(Full-time)* — Leading end-to-end hardware & firmware R&D, companion app ecosystems, and synchronized web infrastructure (`kathaltech.com` × `kerf3d.store`).
- **Founder & Additive Manufacturing Lead @ [Kerf 3D](https://kerf3d.store)** *(3D Printing Division)* — Owning the full Bambu Lab A1 FDM production pipeline, tolerance-calibrated zero-support electronics enclosures, hardware safety interlocks, preventive maintenance tracking, and quality control.
- **Robotics, Hardware & Campus Engineering** — Hardware R&D Specialist at **UIU Robotics Club** (mentoring 30+ juniors on PCB layout, debugging, and C++ ESP32 control firmware), Hardware Consultant at **HyperLine Robotics** (PCB thermal/signal-integrity & DRC audits), and **EasyEDA Pro Campus Brand Ambassador** (PCB workshops for 100+ students).
- **Education** — B.Sc. in Computer Science & Engineering, **United International University (UIU)** *(2023 – 2027)*.

---

### Flagship Systems & Products

#### 1. Kerf 3D × kathalTech Print Hub & [kerf3d.store](https://kerf3d.store)
*Full-stack storefront web application and `$0/mo` standalone production control plane unifying `kerf3d.store` and `kathaltech.com` around a shared Bambu Lab A1 printer.*

- **Stack:** CodeIgniter 4.7.7 (PHP 8), MariaDB 10.11 (InnoDB), htmx 4.0 (SSE live PWA partials), Alpine.js 3 (`@alpinejs/csp`), Dompdf 3.x (hardened PDF invoicing with offline ISO 18004 QR codes), Minishlink WebPush 9.x (VAPID), and a read-only Python TLS/MQTT telemetry monitor daemon (`paho-mqtt`).
- **Security & Reliability:** Symmetric CI4 ↔ CI4 HMAC-SHA256 signed webhooks with exponential retry backoff, RBAC (4 roles, 11 permissions, Argon2id hashing, immutable audit log), strict zero-eval/zero-inline-script CSP & SSRF protection, and PHPUnit automated test suites.
- **Production Intelligence:** Smart priority print queue with Asia/Dhaka daytime long-print deferral and rolling ETA timetable, InnoDB `FOR UPDATE` row-locked filament spool ledger (`200g/260g` low-stock hysteresis, `<80g` critical lock), dual-mode partner settlement (`0.01 BDT` precision), and courier dispatch tracking sync (Steadfast, Pathao, RedX, Sundarban).

#### 2. MOTE (MT-01) Pocket AI Companion & MOTE LABS
*Palm-sized ESP32-S3 tactile AI companion (`55×63×25 mm` FDM pebble enclosure) with a cross-platform studio and mobile ecosystem.*

- **Firmware & Hardware:** `<40 KB` RAM double-buffered DMA strip renderer driving a `1.69"` ST7789V2 display, shared I2S audio (`INMP441` MEMS mic + `MAX98357A` amp), `HLK-ZW111` fingerprint unlock, `TTP223` rear capacitive touch, `MPU6050` IMU, and `10 mm` coin vibro haptics.
- **Companion Ecosystem:** Desktop browser studio (`web/studio.html` with dot-grid editor, animation timeline, and onion skinning) plus native **Android (Jetpack Compose)** and **iOS (SwiftUI)** companion apps syncing over BLE and LAN.

#### 3. Lil Bean Smart Companion & Secure Wireless OTA ([lil-bean-pwa](https://github.com/redwan2003-bot/lil-bean-pwa))
*Compact ESP32-C3 companion engineered for low-power reliability, separation alerts, and cryptographically verified wireless updates.*

- **Hardware & Wireless:** `ESP32-C3 SuperMini`, `SH1106` OLED, `TTP223` capacitive touch, calibrated ADC battery voltage divider monitoring, interleaved Apple iBeacon + GATT separation finder mode, and single-owner encrypted BLE bonding.
- **Secure OTA & Mobile:** `ECDSA P-256 + SHA-256` signed wireless `.lbo` OTA bundles with ESP-IDF bootloader anti-rollback, paired with a signed R8-minified Android companion app (API 26–34) featuring a Home Screen Widget.

#### 4. Miso ([Tamagotchi_Bot](https://github.com/redwan2003-bot/Tamagotchi_Bot)) & Bahadur
*Optical holographic desktop companion and end-to-end custom hardware delivery for the kathalTech product line.*

- **Miso (`MISO_BOT`):** Pepper's Ghost 45° acrylic optical-illusion desktop companion on `ESP32-C3 SuperMini`, `1.8"` ST7735S SPI TFT, and `INMP441` I2S MEMS mic—featuring a lightweight DSP sustained-speech wake trigger (`~128 ms`, `<1% CPU`) inside a 4-part support-free parametric OpenSCAD enclosure.
- **Bahadur:** End-to-end custom hardware/software product designed, integrated, and delivered under kathalTech Industries.

#### 5. Kerf 3D Additive Manufacturing Infrastructure
*Design-to-finish FDM production operations synchronized with kathalTech Industries.*

- **Production & DFM:** Tolerance-calibrated, zero-support multi-part electronics enclosures and custom customer orders on Bambu Lab A1 systems.
- **Safety Interlocks & Maintenance:** Physical build-plate clearance enforcement, material-mismatch locks, thermal runaway/NTC fault locks, and scheduled preventive maintenance (`150h` Y-axis rail lubrication, `300h` nozzle inspection) alongside surface-finish QC and Dhaka/nationwide dispatch workflows.

---

### Selected Open-Source & Engineering Repositories

| Repository | Category | Stack | Overview |
| :--- | :--- | :--- | :--- |
| **[Kerf_Keeb](https://github.com/redwan2003-bot/Kerf_Keeb)** | Custom Hardware | C, ZMK Firmware, PCB, CAD | 65-key low-profile wireless mechanical keyboard with custom PCB, 2.4 GHz dongle, and 3D-printable plate |
| **[Esp32-Gateway-IoT](https://github.com/redwan2003-bot/Esp32-Gateway-IoT)** | Industrial IoT | C++, ESP32-S3, MQTT/TLS, InfluxDB | Secure telemetry gateway publishing encrypted sensor data over MQTT/TLS into Node-RED, InfluxDB, and Grafana |
| **[GitSync](https://github.com/redwan2003-bot/GitSync)** | Full-Stack & AI | TypeScript, Next.js, Hono, Prisma, Redis | Webhook-driven GitHub-to-LinkedIn publishing assistant with async Redis queues and OpenAI/OpenRouter draft generation |
| **[ci-log-optimizer-mcp](https://github.com/redwan2003-bot/ci-log-optimizer-mcp)** | AI / DevOps | TypeScript, MCP SDK | Model Context Protocol server that parses CI logs and GitHub Actions workflows to diagnose errors and estimate build time |
| **[HeadRoom](https://github.com/redwan2003-bot/HeadRoom)** | Systems Utility | Rust, Windows API | Evidence-based Windows memory diagnostic and management utility with verifiable audit receipts |
| **[LaunchMe_OS](https://github.com/redwan2003-bot/LaunchMe_OS)** | Desktop Shell | C#, .NET 9, WinUI 3, Win2D | Native Windows 11 workspace shell with BSP window tiling and an integrated AI agent cockpit |
| **[Shopify-Pricing-App](https://github.com/redwan2003-bot/Shopify-Pricing-App)** | Production SaaS | TypeScript, React Router, Prisma, Neon | Full-stack Shopify pricing and quote workflow app with Admin GraphQL API, webhooks, and PostgreSQL session storage |
| **[ssh.redwan.dev](https://github.com/redwan2003-bot/ssh.redwan.dev)** | Terminal UI | Rust, `ratatui`, `russh` | Interactive personal developer portfolio served directly over SSH with Vim-style keybindings |

---

### Technical Stack

- **Embedded Systems & Firmware:** ESP32 / ESP32-S3 / ESP32-C3, STM32, C / C++, ESP-IDF, PlatformIO, ZMK Firmware, FreeRTOS, BLE / GATT / Apple iBeacon, I2S Audio, DMA Display Drivers, ECDSA P-256 / SHA-256 Signed OTA, MQTT/TLS, EasyEDA Pro (PCB Layout & DRC)
- **Additive Manufacturing & CAD:** Bambu Lab A1 FDM Production, OpenSCAD, Autodesk Fusion, Design for Manufacturing (DFM), Tolerance Calibration, Hardware Safety Interlocks, Quality Control
- **Full-Stack & Backend Web:** CodeIgniter 4.7 (PHP 8), MariaDB / MySQL (InnoDB), PostgreSQL, Prisma ORM, TypeScript, JavaScript (ES6+), React, Next.js, Node.js, Hono, htmx (SSE), Alpine.js (`@alpinejs/csp`), Tailwind CSS, Dompdf, WebPush (VAPID), REST / GraphQL
- **Mobile, Desktop & Systems:** Android (Jetpack Compose, API 26–34), iOS (SwiftUI), Rust (`ratatui`, `russh`), C# / .NET 9 (WinUI 3), Python (`paho-mqtt`), Tauri / WebHID
- **Security, Testing & DevOps:** HMAC-SHA256 Webhooks, Argon2id RBAC, Zero-Eval CSP & SSRF Hardening, PHPUnit, Docker, Linux (Ubuntu), Git, GitHub Actions

---

### Recognition

- **KUET Bitfest '25** — National Finalist *(Top 5 / 34)*
- **UIU CSE Fest '25** — National Finalist *(Top 8 / 42)*
- **International Astronomy & Astrophysics Competition (IAAC)** — 2× Bronze Honor *('21, '23)*
- **International Asteroid Search Campaign (IASC)** — Global Finalist *('19, '20)*

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=redwan2003-bot&theme=dark&hide_border=true&background=121110&ring=C25327&fire=C25327&currStreakLabel=1D726B&cache_seconds=86400" alt="Redwan Ahmmed's GitHub Streak" />
</p>
