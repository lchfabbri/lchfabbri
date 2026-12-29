# Leandro Fabbri

São Paulo, Brazil · **PY2GUL** · Class A amateur radio operator

My background is in mission-critical systems, telecommunications, network infrastructure and information security. I currently administer the AWS server that hosts the Moodle learning platform for the São Paulo State Military Police (PMESP).

Amateur radio and home automation come together in my work with software-defined radio. One question led to two of my Home Assistant contributions below. When a receiver reconnects, how can we recover readings we missed without making old measurements look new?

## Selected open-source contributions

| Project | Problem and upstream outcome |
| --- | --- |
| [rtl_433 · #3711](https://github.com/merbanan/rtl_433/pull/3711) | I added a summary mode to `get_stats` for clients that only need aggregate counters. In a simulated RTL-TCP workload, my prototype reduced the response from 36,112 to 97 bytes. The maintainer simplified the implementation by reusing an existing reporting level. [Upstream commit](https://github.com/merbanan/rtl_433/commit/3bb467f26d64478ef4501a0196c84848fbaae4c9) |
| [rtl_433 for Home Assistant · #338](https://github.com/rtl-433-hass/rtl_433/pull/338) | I traced artificial spikes in sensor history to replayed messages after reconnects. The maintainer refined my proposed fix to recover readings missed during outages and consolidate history updates. |
| [rtl_433 for Home Assistant · #370](https://github.com/rtl-433-hass/rtl_433/pull/370) | I fixed stale readings appearing as current after a restart. The maintainer kept the confirmation requirement and allowed a replay with the same timestamp to confirm a reading within the sensor’s silence timeout. |
| [OpenCode add-on · #101](https://github.com/magnusoverli/opencode/pull/101) | I added OpenSSH client tools to the stable and beta images so Git remotes work over SSH, with build and runtime checks. The final patch was merged unchanged. |

I use AI-assisted development tools alongside hands-on troubleshooting, testing and upstream review.

## Recognition

- **2016 · HPE Software Innovator Awards** — Honorable Mention in *Protect Your Digital Enterprise*. Jointly recognized for a PMESP network security project using HPE Security ArcSight ESM to correlate security events and identify malicious connections. HPE publication `4AA6-5633ENW`.
- **2013 · Prêmio Polícia Cidadã** — Member of the [Barro Branco Academy team](https://policiamentointeligente.com/noticias/gremio-de-policiamento-inteligente-e-analise-criminal/) recognized by Instituto Sou da Paz for work on crime analysis and data-informed policing. The project was [one of three awarded among 69 entries](https://www.netsaber.com.br/noticias/-policia-cidada-premia-principais-acoes-voltadas-a-comunidade).

## Certification and selected training

**Ubiquiti · UniFi Wireless Specialist (UWS)**

- **Cisco** — Interconnecting Cisco Networking Devices, Parts 1 and 2 (ICND1 and ICND2)
- **Motorola Solutions** — ASTRO 25 secure communications, APX radio programming and management
- **Tait Radio Academy** — Introduction to P25 and training in DMR
- **NIC.br and Ubiquiti** — RF and Wi-Fi fundamentals, Wi-Fi 6E and Wi-Fi 7
