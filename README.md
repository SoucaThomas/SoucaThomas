```
  /\_/\     hi, i'm Thomas
 ( o.o )    co-founder & CTO @ TSC · CS @ Babeș-Bolyai · Cluj-Napoca
  > ^ <     i ship web products by day and flight firmware by night
```

I build software end to end, from Postgres schemas and payment systems to cloud
infra, mobile apps and bare-metal firmware. Most of my side projects are named after
cats. That's not going to change.

🌐 [souca.dev](https://souca.dev)

---

## 🐾 What I'm working on

### 🪽 [Purrgasus](https://github.com/Purrgasus) — a fixed-wing UAV, built from scratch

<img src="https://raw.githubusercontent.com/Purrgasus/.github/main/profile/images/3view.png" alt="Purrgasus three-view" width="420" align="right">

A 1.5 m pusher plane with a V-tail. I'm building every part of it myself: the
flight-controller firmware, the radio protocol, the ground station, the PCB and
the airframe.

- **Firmware:** STM32F411 · C++20 · FreeRTOS · libopencm3. IMU attitude
  estimation, PID stabilisation and mixing, safety-gated servo/ESC outputs, and a
  blackbox logger on SPI flash.
- **Radio:** a custom NRF24L01 protocol with 32-byte CRC16-checked packets,
  uplink on ACK payloads and a COBS-framed USB bridge. Unit-tested with GoogleTest.
- **Ground station:** Qt 6. Live telemetry, PID tuning, DualSense pilot input,
  log download, pre-flight checks and a simulated aircraft for testing without
  hardware.
- **Airframe:** hot-wire-cut foam with 3D-printed parts, designed
  in Fusion 360.

<br clear="right">

### 🏢 TSC — where I'm co-founder & CTO

These are closed source, so there's nothing to browse here, but this is where
most of my code goes.

| Product | What it is | Stack |
|---|---|---|
| [**Bidhive**](https://bidhive.ro) | B2B reverse-auction marketplace for Romanian companies, with KYB verification against the ANAF/ONRC registries and Stripe metered billing. *Live.* | Next.js · Drizzle · Postgres · Stripe |
| [**Kleer**](https://kleer.ro) | Multi-tenant compliance SaaS for occupational health & safety firms, using Postgres RLS, e-signing and deadline tracking. *In development.* | Next.js · Postgres RLS · Trigger.dev |
| [**Krumb**](https://krumb.app) | Turns cooking videos from TikTok, Instagram and YouTube into structured recipes. The AI pipeline went from ~2 min to 10–20 s per recipe. *Launching soon.* | NestJS · Flutter · Next.js · LLMs |

---

## 🧶 More cats & other projects

| | Project | |
|---|---|---|
| 🐈 | [**whisker**](https://github.com/SoucaThomas/whisker) | Header-only, immediate-mode C++ UI engine with flexbox layout, Tailwind-style tokens and a bring-your-own renderer |
| 🐆 | [**lynx**](https://github.com/SoucaThomas/lynx) | A from-scratch flight controller for a bigger, Reaper-class fixed-wing, written in C on bare-metal STM32 with no HAL (early days) |
| 👾 | [**chip8**](https://github.com/SoucaThomas/chip8) | A CHIP-8 emulator in C++ |

Also: a member of the software & avionics team at **Redshift UBB**, the student
rocketry team at my university.

---

## 🧰 Toolbox

- **Languages:** TypeScript · C++ · C · Rust · Python · Dart · SQL
- **Web & mobile:** React · Next.js · TanStack · NestJS · Flutter · Tailwind
- **Data & infra:** PostgreSQL · Drizzle · Prisma · Docker · Railway · Cloudflare R2 · PostHog
- **AI:** LLM pipelines · tool calling · MCP servers
- **Embedded & desktop:** STM32 · FreeRTOS · libopencm3 · SPI / I²C / CAN · NRF24 · Qt 6

```
 ∧,,,∧
( ̳• · • ̳)   thanks for stopping by
/    づ♡
```
