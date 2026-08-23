<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=180&section=header&text=OdraGood&fontSize=60&fontColor=ffffff&animation=fadeIn" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&pause=1200&color=2A5298&center=true&vLine=false&w=640&lines=Rust+systems+developer;Low-level+programming+%C2%B7+C+%C2%B7+Assembly+%C2%B7+MIPS;Reverse+engineering+with+Ghidra;Storage+tiering+%26+io_uring+data+paths)](https://github.com/odragood/OdraHDX)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-OdraGood-yellow?style=for-the-badge&logo=buymeacoffee)](https://buymeacoffee.com/odragood)

</div>

## 🚀 About me

Systems developer focused on **low-level software and storage performance**.
From Rust engines down to C and Assembly — I like understanding (and
optimizing) every layer between the CPU and the spinning platters.

- 🔭 Currently: **[OdraHDX](https://github.com/odragood/OdraHDX)** — a hybrid storage tiering engine in Rust
- ⚡ Obsessed with: io_uring data paths, crash-safe journals, reverse engineering in Ghidra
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
<a href="#"><img src="https://skillicons.dev/icons?i=c" height="42"/></a>
<a href="#"><img src="https://skillicons.dev/icons?i=asm" height="42"/></a>
<a href="#"><img src="https://skillicons.dev/icons?i=ghidra" height="42"/></a>
<a href="https://kernel.org"><img src="https://skillicons.dev/icons?i=linux" height="42"/></a>
<a href="https://git-scm.com"><img src="https://skillicons.dev/icons?i=git" height="42"/></a>
<a href="https://github.com"><img src="https://skillicons.dev/icons?i=github" height="42"/></a>
<a href="#"><img src="https://skillicons.dev/icons?i=bash" height="42"/></a>
<a href="#"><img src="https://skillicons.dev/icons?i=vim" height="42"/></a>

</div>

### 🔬 Low-level & reverse engineering

![Assembly x86-64](https://img.shields.io/badge/Assembly-x86--64-6E4C13?style=flat-square&logoColor=white)
![MIPS](https://img.shields.io/badge/MIPS-assembly-00597C?style=flat-square)
![Ghidra](https://img.shields.io/badge/Ghidra-reverse%20engineering-CF143C?style=flat-square)
![Binary analysis](https://img.shields.io/badge/binary-analysis-4B0082?style=flat-square)
![ELF](https://img.shields.io/badge/ELF-format-F2C14E?style=flat-square)
![io_uring](https://img.shields.io/badge/io__uring-kernel%20async-333333?style=flat-square)
![UBLK](https://img.shields.io/badge/UBLK-user--space%20block%20devices-556B2F?style=flat-square)

---

## 📊 GitHub stats

<div align="center">

<img src="https://github-readme-stats-sigma-five.vercel.app/api?username=odragood&show_icons=true&hide_border=true&theme=transparent&count_private=true&t=1" height="150"/>
<img src="https://streak-stats.demolab.com?user=odragood&hide_border=true&background=FFFFFF00&ring=2A5298&fire=E8590C&t=1" height="150"/>
<img src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=odragood&layout=compact&hide_border=true&theme=transparent&t=1" height="150"/>

</div>

---

<div align="center">

⭐ Star [OdraHDX](https://github.com/odragood/OdraHDX) if low-level systems sound like your kind of project

☕ [buymeacoffee.com/odragood](https://buymeacoffee.com/odragood)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:2a5298&height=120&section=footer" width="100%"/>

</div>
