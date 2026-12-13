<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**Ein schnelles, schlankes Linux-basiertes Betriebssystem mit einer in Rust geschriebenen Desktop-Umgebung.**

AlazOS läuft auf dem Linux-Kernel und verbindet ihn mit einem eigenen Rust-Desktop,<br>
der sich schneller anfühlen und weniger Speicher verbrauchen soll als heutige Desktops.

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#lizenz)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

[English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Deutsch** · [Français](README.fr.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## Inhalt

- [Worum es geht](#worum-es-geht)
- [Vision](#vision)
- [Ziele](#ziele)
- [Status](#status)
- [Roadmap](#roadmap)
- [Bauen](#bauen)
- [Mitwirken](#mitwirken)
- [Lizenz](#lizenz)

## Worum es geht

AlazOS ist ein Open-Source-Betriebssystem auf Basis des Linux-Kernels. Die Linux-Basis bringt die
Hardwareunterstützung, die Treiber und die Stabilität mit, auf die sich viele bereits verlassen. Was darauf
aufsetzt, ist neu: eine in Rust geschriebene Desktop-Umgebung, die von Anfang an darauf ausgelegt ist,
schnell und sparsam mit dem RAM zu sein.

## Vision

Linux-Desktops wetteifern oft darum, wie viel man anpassen kann. AlazOS geht den umgekehrten Weg:
ein Desktop, der sich so übersichtlich und vertraut anfühlt wie Windows und auf dem alles, was man braucht,
bereits vorhanden ist. Herunterladen, installieren und loslegen.

- **Einfach und vertraut** — ein klares, wiedererkennbares Layout, das keine Einarbeitung erfordert.
- **Funktioniert sofort** — die alltäglichen Dinge sind enthalten und ab dem ersten Start eingerichtet.
- **Kein Terminal nötig** — nichts im Alltag sollte jemals das Eintippen eines Befehls erfordern.
- **Grafische Werkzeuge für alles** — Treiber, Updates, App-Installation, Drucker und Wi-Fi
  werden alle über den Desktop verwaltet, mit übersichtlichen Einstellungsseiten statt Konfigurationsdateien.

## Ziele

- **Schnell** — der Desktop soll ohne Wartezeit öffnen, wechseln und reagieren.
- **Sparsam beim Speicher** — so viel RAM wie möglich für die Apps übrig lassen, die man tatsächlich nutzt.
- **Rust, wo es darauf ankommt** — der Desktop ist für Geschwindigkeit und Speichersicherheit in Rust geschrieben.
- **Open Source** — jeder Teil wird offen entwickelt, in diesem Repository.

Die Leistung wird gemessen und hier veröffentlicht, sobald es etwas zu messen gibt.

## Status

AlazOS befindet sich in einer frühen Entwicklungsphase, und in diesem Repository gibt es noch keinen Code.

| Erledigt | Noch nicht |
|---|---|
| Repository erstellt | Alles in der Roadmap |

## Roadmap

Geplant und offen für Änderungen im Laufe der Arbeit:

1. **Basissystem** — festlegen, wie die Linux-Basis zusammengestellt wird, und den Build einrichten.
2. **Desktop-Kern** — der Rust-Compositor und die Shell: Fenster, Panel und Starter.
3. **Kern-Apps** — die alltäglichen Werkzeuge, etwa ein Dateimanager, Einstellungen und ein Terminal für alle, die eines möchten.
4. **Grafische Systemwerkzeuge** — Treiber, Updates, ein App-Store, Drucker und Wi-Fi, alles vom Desktop aus verwaltet.
5. **Installierbares Image** — ein bootfähiges Image, das man in einer virtuellen Maschine ausprobieren oder installieren kann.

## Bauen

Bauanleitungen werden hier ergänzt, sobald die ersten Teile von AlazOS fertig sind.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## Mitwirken

Ideen, Fehlerberichte und Beiträge sind als
[Issues](https://github.com/SametEge/AlazOS/issues) und Pull Requests willkommen.

## Lizenz

Geplant: doppelt lizenziert unter [MIT](LICENSE-MIT) oder [Apache-2.0](LICENSE-APACHE), nach Ihrer Wahl,
wie bei Rust-Projekten üblich. Der Linux-Kernel und andere enthaltene Komponenten behalten ihre eigenen
Lizenzen.
