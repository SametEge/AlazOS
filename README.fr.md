<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**Un système d'exploitation rapide et léger basé sur Linux, avec un environnement de bureau écrit en Rust.**

AlazOS repose sur le noyau Linux et l'associe à son propre bureau en Rust,<br>
conçu pour paraître plus rapide et consommer moins de mémoire que les bureaux actuels.

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#licence)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

[English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · **Français** · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Vision](#vision)
- [Objectifs](#objectifs)
- [État](#état)
- [Feuille de route](#feuille-de-route)
- [Compilation](#compilation)
- [Contribuer](#contribuer)
- [Licence](#licence)

## Présentation

AlazOS est un système d'exploitation open source construit sur le noyau Linux. La base Linux apporte
la prise en charge du matériel, les pilotes et la stabilité sur lesquels on compte déjà. Ce qui vient
par-dessus est nouveau : un environnement de bureau écrit en Rust, conçu dès le départ pour être
rapide et léger en RAM.

## Vision

Les bureaux Linux rivalisent souvent sur leur degré de personnalisation. AlazOS prend le chemin inverse :
un bureau aussi clair et familier que Windows, où tout ce dont vous avez besoin est déjà
là. Téléchargez-le, installez-le et commencez à l'utiliser.

- **Simple et familier** — une disposition épurée et reconnaissable, sans courbe d'apprentissage.
- **Prêt à l'emploi** — l'essentiel du quotidien est inclus et configuré dès le premier démarrage.
- **Aucun terminal nécessaire** — rien dans l'usage quotidien ne devrait jamais demander de taper une commande.
- **Des outils graphiques pour tout** — pilotes, mises à jour, installation d'applications, imprimantes et Wi-Fi
  sont tous gérés depuis le bureau, avec des écrans de réglages clairs plutôt que des fichiers de configuration.

## Objectifs

- **Rapide** — le bureau doit s'ouvrir, basculer et répondre sans attente.
- **Léger en mémoire** — laisser le plus de RAM possible aux applications que vous utilisez vraiment.
- **Du Rust là où ça compte** — le bureau est écrit en Rust pour sa rapidité et sa sécurité mémoire.
- **Open source** — chaque partie est développée ouvertement, dans ce dépôt.

Les performances seront mesurées et publiées ici dès qu'il y aura quelque chose à mesurer.

## État

AlazOS en est aux premiers stades de son développement, et ce dépôt ne contient encore aucun code.

| Fait | Pas encore |
|---|---|
| Dépôt créé | Tout ce qui figure dans la feuille de route |

## Feuille de route

Prévu, et susceptible d'évoluer au fil du travail :

1. **Système de base** — choisir comment assembler la base Linux et mettre en place la compilation.
2. **Cœur du bureau** — le compositeur et le shell en Rust : fenêtres, panneau et lanceur.
3. **Applications essentielles** — les outils du quotidien, comme un gestionnaire de fichiers, les réglages et un terminal pour ceux qui en veulent un.
4. **Outils système graphiques** — pilotes, mises à jour, une boutique d'applications, imprimantes et Wi-Fi, le tout géré depuis le bureau.
5. **Image installable** — une image amorçable que vous pouvez essayer dans une machine virtuelle ou installer.

## Compilation

Les instructions de compilation seront ajoutées ici à mesure que les premières parties d'AlazOS arriveront.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## Contribuer

Les idées, les rapports de bugs et les contributions sont les bienvenus sous forme
d'[issues](https://github.com/SametEge/AlazOS/issues) et de pull requests.

## Licence

Prévu : double licence [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), au choix,
comme c'est courant pour les projets Rust. Le noyau Linux et les autres composants inclus conservent
leurs propres licences.
