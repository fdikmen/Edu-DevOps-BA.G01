# Edu-DevOps-BA.G01

**BA DevOps Eğitimi** · Grup 01

Bilgisayar mimarisi → ağ → Linux → DevOps yolculuğu için ders notları ve özetler.

---

## Müfredat

```text
01 Architecture  →  02 Network  →  03 Linux  →  04 DevOps
```

| # | Modül | Klasör | Durum |
| :---: | --- | --- | --- |
| 01 | Computer Architecture | [`01-computer-architecture/`](01-computer-architecture/) | [Planlandı](01-computer-architecture/README.md) |
| 02 | Network | [`02-network/`](02-network/) | [17 slayt özeti](02-network/README.md) |
| 03 | Linux · LPIC-1 | [`03-linux/`](03-linux/) | [31 ders · 101–110.2](03-linux/README.md) |
| 04 | DevOps | [`04-devops/`](04-devops/) | [1 ders](04-devops/README.md) |

---

## 02 – Network

Tam liste: [02-network/README.md](02-network/README.md) · Kahoot: [network-kahoot-arsiv.md](02-network/network-kahoot-arsiv.md)

Ağ temelleri, TCP/IP · OSI, IPv4/IPv6, DHCP, ARP, segmentasyon, uygulama protokolleri, test araçları — **17** özet.

| | | | | |
| --- | --- | --- | --- | --- |
| [01 · Temeller](02-network/Network01-ozet.md) | [02 · Bileşenler](02-network/Network02-ozet.md) | [03 · Kablosuz](02-network/Network03-ozet.md) | [04 · Ev ağı](02-network/Network04-ozet.md) | [05 · TCP/IP · OSI](02-network/Network05-ozet.md) |
| [06 · Media](02-network/Network06-ozet.md) | [07 · Access / MAC](02-network/Network07-ozet.md) | [08 · IPv4](02-network/Network08-ozet.md) | [09 · Unicast / Subnet](02-network/Network09-ozet.md) | [10 · IPv6](02-network/Network10-ozet.md) |
| [11 · DHCP](02-network/Network11-ozet.md) | [12 · Gateway / NAT](02-network/Network12-ozet.md) | [13 · ARP](02-network/Network13-ozet.md) | [14 · Segmentasyon](02-network/Network14-ozet.md) | [15 · TCP · UDP](02-network/Network15-ozet.md) |
| [16 · Uygulama](02-network/Network16-ozet.md) | [17 · Test araçları](02-network/Network17-ozet.md) | | | |

---

## 03 – Linux

Tam ders listesi: [03-linux/README.md](03-linux/README.md) · [LPIC-1 Objectives V5.0](https://wiki.lpi.org/wiki/LPIC-1_Objectives_V5.0)

| Topic | Kapsam | Dersler |
| --- | --- | :---: |
| **101** · System Architecture | Donanım, boot, runlevels / targets | 01–05 |
| **102** · Installation & Virtualization | VM, hipervizör, konteyner, IaaS | 06 |
| **103** · GNU & Unix Commands | Shell, streams, dosya, process, Vim | 07–14 |
| **104** · Devices, Filesystems, FHS | Link, FHS, mount, izinler | 15–17 |
| **105** · Shell Environment & Scripting | `export`, `source`, alias, bashrc, scripting | 18–19 |
| **106** · User Interfaces & Desktops | X11, DE, uzak grafik erişim, accessibility | 20 |
| **107** · Administrative Tasks | Kullanıcı/grup, cron/at/timer, localisation | 21 |
| **108** · Essential System Services | Sistem saati, NTP, chrony, logging, MTA, CUPS | 22–25 |
| **109** · Networking Fundamentals | IPv4/IPv6, kalıcı host, sorun giderme, istemci DNS | 26–29 |
| **110** · Security | Ayrıcalık, parola, SUID, host kilidi, wrapper, servis | 30–31 |

```text
101 → 102 → 103 → 104 → 105 Shell → 106 Desktop → 107 Admin → 108.1 Time → 108.2 Logging → 108.3 MTA → 108.4 CUPS → 109.1 Internet Protocols → 109.2 Persistent Network Configuration → 109.3 Basic Network Troubleshooting → 109.4 Client-Side DNS → 110.1 Security Administration → 110.2 Host Security
```

> **Kapsam dışı:** 103.7 · 104.4 (disk quotas) — LPIC-1 5.0’da yok / bu seride işlenmiyor.

---

## 04 – DevOps

Tam liste: [04-devops/README.md](04-devops/README.md)

İlk ders, geliştirme hızı ile operasyonel kararlılığı birleştirir: dört temel, SDLC, Waterfall ve Agile, Dev–Ops kopukluğu, sürekli entegrasyon ve sürekli teslimat.

| | |
| --- | --- |
| [01 · Yazılım geliştirmeden sürekli teslimata](04-devops/01.DevOps-Foundations-From-Software-Development-to-Continuous-Delivery.md) | [Sunum](Sunumlar/DevOps-Foundations-From-Software-Development-to-Continuous-Delivery.pptx) |

---

## 01 – Architecture

İçerik henüz yok; dizin ve README hazır.

| Modül | README |
| --- | --- |
| Computer Architecture | [01-computer-architecture/README.md](01-computer-architecture/README.md) |

---

## Repository yapısı

```text
Edu-DevOps-BA.G01/
├── 01-computer-architecture/   # planlandı
├── 02-network/                 # Network01–17 + kahoot
├── 03-linux/                   # LPIC 101–110.2 · 31 ders + komut tabloları
├── 04-devops/                  # 01 · Foundations
└── Sunumlar/                   # ders sunumları
```

---

## Lisans

[LICENSE](LICENSE)
