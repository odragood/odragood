<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=180&section=header&text=OdraGood&fontSize=60&fontColor=ffffff&animation=fadeIn" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&pause=1200&color=2A5298&center=true&vLine=false&w=640&lines=Rust+systems+developer;Storage+tiering+%26+io_uring+data+paths;Making+HDDs+feel+like+SSDs)](https://github.com/odragood/OdraHDX)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-OdraGood-yellow?style=for-the-badge&logo=buymeacoffee)](https://buymeacoffee.com/odragood)

</div>

## 🚀 About me

Systems developer focused on **storage performance**. I build tooling that makes
commodity hardware punch above its weight — my current obsession is turning
cheap spinning disks into something that feels like flash.

- 🔭 Currently: **[OdraHDX](https://github.com/odragood/OdraHDX)** — a hybrid storage tiering engine in Rust
- ⚡ Obsessed with: io_uring data paths, crash-safe journals, workload-aware caching
- 🎮 Validated the hard way: daily gaming on a tiered HDD, zero stalls

---

## 🌟 Featured project

### [OdraHDX](https://github.com/odragood/OdraHDX)

> Hybrid storage tiering engine in Rust — SSD-class speed for large HDDs.

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/odragood/OdraHDX)
[![Tests](https://img.shields.io/badge/tests-62%20passing-brightgreen)](https://github.com/odragood/OdraHDX)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](https://github.com/odragood/OdraHDX)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-yellow?logo=buymeacoffee)](https://buymeacoffee.com/odragood)

| | |
|---|---|
| 🔥 **Crash-proven** | SIGKILL mid-write → full journal replay (6154 records), zero loss |
| ⚡ **Faster than raw HDD** | +23% sequential reads even with a cold cache |
| 🧠 **Workload-aware** | auto-tuning prefetch · stream bypass · hot-set protection |
| 💾 **Hot restore** | entire cache index back instantly at every boot |

```text
reads/writes ──► /dev/ublkbN (UBLK + io_uring)
                    │
        SSD fast tier ◄── journal (group commit) ──► HDD backing
        LRU + pinning        one fsync per batch       sequential drains
```

---

## 🛠️ Tech stack

<div align="center">

<a href="https://rust-lang.org"><img src="https://skillicons.dev/icons?i=rust" height="42"/></a>
<a href="https://kernel.org"><img src="https://skillicons.dev/icons?i=linux" height="42"/></a>
<a href="https://git-scm.com"><img src="https://skillicons.dev/icons?i=git" height="42"/></a>
<a href="https://github.com"><img src="https://skillicons.dev/icons?i=github" height="42"/></a>
<a href="https://grafana.com"><img src="https://skillicons.dev/icons?i=prometheus" height="42"/></a>

</div>

---

## 📊 GitHub stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=odragood&show_icons=true&hide_border=true&bg_color=00000000&title_color=2A5298&icon_color=2A5298" height="150"/>
<img src="https://streak-stats.demolab.com?user=odragood&hide_border=true&background=FFFFFF00&ring=2A5298&fire=E8590C" height="150"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=odragood&layout=compact&hide_border=true&bg_color=00000000&title_color=2A5298" height="150"/>

</div>

---

<div align="center">

⭐ Star [OdraHDX](https://github.com/odragood/OdraHDX) if hybrid tiering sounds like your kind of project

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=120&section=footer" width="100%"/>

</div>
