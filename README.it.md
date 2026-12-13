<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**Un sistema operativo veloce e leggero basato su Linux, con un ambiente desktop scritto in Rust.**

AlazOS gira sul kernel Linux e lo affianca a un proprio desktop in Rust,<br>
pensato per risultare più veloce e usare meno memoria dei desktop di oggi.

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#licenza)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

[English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Italiano** · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## Indice

- [Che cos'è](#che-cosè)
- [Visione](#visione)
- [Obiettivi](#obiettivi)
- [Stato](#stato)
- [Piano di sviluppo](#piano-di-sviluppo)
- [Compilazione](#compilazione)
- [Contribuire](#contribuire)
- [Licenza](#licenza)

## Che cos'è

AlazOS è un sistema operativo open source basato sul kernel Linux. La base Linux porta con sé il
supporto hardware, i driver e la stabilità su cui le persone fanno già affidamento. Ciò che sta sopra
è nuovo: un ambiente desktop scritto in Rust, progettato fin dall'inizio per essere rapido e leggero sulla RAM.

## Visione

I desktop Linux spesso competono su quanto si possono personalizzare. AlazOS va nella direzione opposta:
un desktop chiaro e familiare come Windows, dove tutto ciò che ti serve è già
presente. Scaricalo, installalo e inizia a usarlo.

- **Semplice e familiare** — un layout pulito e riconoscibile che non richiede alcuna curva di apprendimento.
- **Funziona subito** — le cose di tutti i giorni sono incluse e configurate fin dal primo avvio.
- **Nessun terminale necessario** — nulla nell'uso quotidiano dovrebbe mai richiedere di digitare un comando.
- **Strumenti grafici per tutto** — driver, aggiornamenti, installazione di app, stampanti e Wi-Fi
  sono tutti gestiti dal desktop, con schermate di impostazioni chiare al posto dei file di configurazione.

## Obiettivi

- **Veloce** — il desktop dovrebbe aprirsi, passare da una cosa all'altra e rispondere senza attese.
- **Leggero sulla memoria** — lasciare quanta più RAM possibile alle app che usi davvero.
- **Rust dove conta** — il desktop è scritto in Rust per velocità e sicurezza della memoria.
- **Open source** — ogni parte è sviluppata apertamente, in questo repository.

Le prestazioni verranno misurate e pubblicate qui non appena ci sarà qualcosa da misurare.

## Stato

AlazOS è nelle prime fasi di sviluppo e in questo repository non c'è ancora codice.

| Fatto | Non ancora |
|---|---|
| Repository creato | Tutto ciò che è nel piano di sviluppo |

## Piano di sviluppo

Previsto, e soggetto a cambiamenti man mano che il lavoro procede:

1. **Sistema di base** — scegliere come comporre la base Linux e predisporre la compilazione.
2. **Nucleo del desktop** — il compositor e la shell in Rust: finestre, pannello e launcher.
3. **App principali** — gli strumenti di tutti i giorni, come un file manager, le impostazioni e un terminale per chi lo desidera.
4. **Strumenti di sistema grafici** — driver, aggiornamenti, un app store, stampanti e Wi-Fi, tutto gestito dal desktop.
5. **Immagine installabile** — un'immagine avviabile che puoi provare in una macchina virtuale o installare.

## Compilazione

Le istruzioni di compilazione verranno aggiunte qui man mano che arriveranno le prime parti di AlazOS.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## Contribuire

Idee, segnalazioni di bug e contributi sono benvenuti sotto forma di
[issue](https://github.com/SametEge/AlazOS/issues) e pull request.

## Licenza

Previsto: doppia licenza [MIT](LICENSE-MIT) o [Apache-2.0](LICENSE-APACHE), a tua scelta,
come d'uso nei progetti Rust. Il kernel Linux e gli altri componenti inclusi mantengono le proprie
licenze.
