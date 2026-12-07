```
  /\_/\     hi, i'm Thomas
 ( o.o )    co-founder & CTO @ TSC · CS @ Babeș-Bolyai · Cluj-Napoca
  > ^ <     i ship web products by day and flight firmware by night
```

I build software end to end, from Postgres schemas and payment systems to cloud
infra, mobile apps and bare-metal firmware. Most of my side projects are named after
cats. That's not going to change.

[souca.dev](https://souca.dev)

## 🐾 What I'm working on

### [Purrgasus](https://github.com/Purrgasus), a fixed-wing UAV built from scratch

<img src="https://raw.githubusercontent.com/Purrgasus/.github/main/profile/images/hero.png" alt="Purrgasus render" width="420" align="right">

A 1.5 m pusher plane with a V-tail. I'm building every part of it myself: the
flight-controller firmware, the radio protocol, the ground station, the PCB and
the airframe.

- The firmware runs on an STM32F411 (C++20, FreeRTOS, libopencm3). It handles IMU
  attitude estimation, PID stabilisation and mixing, safety-gated servo/ESC
  outputs, and a blackbox logger on SPI flash.
- The radio link is my own NRF24L01 protocol: 32-byte CRC16-checked packets,
  uplink on ACK payloads and a COBS-framed USB bridge, unit-tested with GoogleTest.
- The ground station is a Qt 6 app with live telemetry, PID tuning, DualSense
  pilot input, log download, pre-flight checks and a simulated aircraft for
  testing without hardware.
- The airframe is hot-wire-cut foam with 3D-printed parts, designed in Fusion 360.

Next up is a camera module that keeps track of a few objects at once, the first
step toward the plane picking what to follow by itself.

<br clear="right">

### TSC, where I'm co-founder & CTO

Most of my code goes into these. They're closed source, so there's nothing to
browse here.

| Product | What it is | Stack |
|---|---|---|
| [Bidhive](https://bidhive.ro) | B2B reverse-auction marketplace for Romanian companies, with KYB verification against the ANAF/ONRC registries and Stripe metered billing. *Live.* | Next.js · Drizzle · Postgres · Stripe |
| [Kleer](https://kleer.ro) | Multi-tenant compliance SaaS for occupational health & safety firms, using Postgres RLS, e-signing and deadline tracking. *In development.* | Next.js · Postgres RLS · Trigger.dev |
| [Krumb](https://krumb.app) | Turns cooking videos from TikTok, Instagram and YouTube into structured recipes. I got the AI pipeline from about 2 minutes down to 10 to 20 seconds per recipe. *Launching soon.* | NestJS · Flutter · Next.js · LLMs |

## 🧶 More cats & other projects

| | Project | |
|---|---|---|
| 🐈 | [whisker](https://github.com/SoucaThomas/whisker) | Header-only, immediate-mode C++ UI engine with flexbox layout, Tailwind-style tokens and a bring-your-own renderer |
| 👾 | [chip8](https://github.com/SoucaThomas/chip8) | A CHIP-8 emulator in C++ |

I'm also on the software & avionics team at Redshift UBB, my university's student
rocketry team.

## Toolbox

- Languages: TypeScript · C++ · C · Rust · Python · Dart · SQL
- Web & mobile: React · Next.js · TanStack · NestJS · Flutter · Tailwind
- Data & infra: PostgreSQL · Drizzle · Prisma · Docker · Railway · Cloudflare R2 · PostHog
- AI: LLM pipelines · tool calling · MCP servers
- Embedded & desktop: STM32 · FreeRTOS · libopencm3 · SPI / I²C / CAN · NRF24 · Qt 6

```
 ∧,,,∧
( ̳• · • ̳)   thanks for stopping by
/    づ♡
```
