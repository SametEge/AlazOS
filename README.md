<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**A fast, lightweight Linux-based operating system with a desktop environment written in Rust.**

AlazOS runs on the Linux kernel and pairs it with its own Rust desktop,<br>
built to feel faster and use less memory than today's desktops.

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#license)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

**English** · [Türkçe](README.tr.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## Contents

- [What it is](#what-it-is)
- [Vision](#vision)
- [Goals](#goals)
- [Status](#status)
- [Roadmap](#roadmap)
- [Building](#building)
- [Contributing](#contributing)
- [License](#license)

## What it is

AlazOS is an open-source operating system built on the Linux kernel. The Linux base brings the
hardware support, drivers and stability people already rely on. What sits on top is new: a
desktop environment written in Rust, designed from the start to be quick and light on RAM.

## Vision

Linux desktops often compete on how much you can customise. AlazOS goes the other way:
a desktop that feels as clear and familiar as Windows, where everything you need is already
there. Download it, install it and start using it.

- **Simple and familiar** — a clean, recognisable layout that needs no learning curve.
- **Works out of the box** — the everyday things are included and set up from the first boot.
- **No terminal needed** — nothing in everyday use should ever require typing a command.
- **Graphical tools for everything** — drivers, updates, installing apps, printers and Wi-Fi
  are all handled through the desktop, with clear settings screens instead of config files.

## Goals

- **Fast** — the desktop should open, switch and respond without waiting.
- **Light on memory** — leave as much RAM as possible for the apps you actually use.
- **Rust where it counts** — the desktop is written in Rust for speed and memory safety.
- **Open source** — every part is developed in the open, in this repository.

Performance will be measured and published here once there's something to measure.

## Status

AlazOS is in early development, and there's no code in this repository yet.

| Done | Not yet |
|---|---|
| Repository created | Everything in the roadmap |

## Roadmap

Planned, and open to change as the work goes on:

1. **Base system** — choose how the Linux base is put together and set up the build.
2. **Desktop core** — the Rust compositor and shell: windows, panel and launcher.
3. **Core apps** — the everyday tools, such as a file manager, settings and a terminal for those who want one.
4. **Graphical system tools** — drivers, updates, an app store, printers and Wi-Fi, all managed from the desktop.
5. **Installable image** — a bootable image you can try in a virtual machine or install.

## Building

Build instructions will be added here as the first parts of AlazOS land.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## Contributing

Ideas, bug reports and contributions are welcome as
[issues](https://github.com/SametEge/AlazOS/issues) and pull requests.

## License

Planned: dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option,
as is common for Rust projects. The Linux kernel and other included components keep their own
licenses.
