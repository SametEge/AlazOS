<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**Un sistema operativo rápido y ligero basado en Linux, con un entorno de escritorio escrito en Rust.**

AlazOS funciona sobre el kernel Linux y lo combina con su propio escritorio en Rust,<br>
diseñado para sentirse más rápido y usar menos memoria que los escritorios actuales.

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#licencia)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

[English](README.md) · [Türkçe](README.tr.md) · **Español** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## Contenido

- [Qué es](#qué-es)
- [Visión](#visión)
- [Objetivos](#objetivos)
- [Estado](#estado)
- [Hoja de ruta](#hoja-de-ruta)
- [Compilación](#compilación)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

## Qué es

AlazOS es un sistema operativo de código abierto construido sobre el kernel Linux. La base Linux
aporta el soporte de hardware, los controladores y la estabilidad en los que la gente ya confía. Lo que
va encima es nuevo: un entorno de escritorio escrito en Rust, diseñado desde el principio para ser
rápido y ligero en RAM.

## Visión

Los escritorios Linux suelen competir en cuánto se pueden personalizar. AlazOS va en la dirección
contraria: un escritorio tan claro y familiar como Windows, donde todo lo que necesitas ya está
ahí. Descárgalo, instálalo y empieza a usarlo.

- **Sencillo y familiar** — una disposición limpia y reconocible que no requiere curva de aprendizaje.
- **Funciona desde el primer momento** — lo de uso diario viene incluido y configurado desde el primer arranque.
- **Sin necesidad de terminal** — nada del uso diario debería requerir nunca escribir un comando.
- **Herramientas gráficas para todo** — controladores, actualizaciones, instalación de aplicaciones, impresoras y Wi-Fi
  se gestionan desde el escritorio, con pantallas de configuración claras en lugar de archivos de configuración.

## Objetivos

- **Rápido** — el escritorio debería abrirse, cambiar y responder sin esperas.
- **Ligero en memoria** — dejar tanta RAM como sea posible para las aplicaciones que realmente usas.
- **Rust donde importa** — el escritorio está escrito en Rust por su velocidad y su seguridad de memoria.
- **Código abierto** — cada parte se desarrolla en abierto, en este repositorio.

El rendimiento se medirá y se publicará aquí cuando haya algo que medir.

## Estado

AlazOS está en una fase temprana de desarrollo y todavía no hay código en este repositorio.

| Hecho | Pendiente |
|---|---|
| Repositorio creado | Todo lo de la hoja de ruta |

## Hoja de ruta

Previsto, y abierto a cambios a medida que avance el trabajo:

1. **Sistema base** — decidir cómo se monta la base Linux y preparar la compilación.
2. **Núcleo del escritorio** — el compositor y el shell en Rust: ventanas, panel y lanzador.
3. **Aplicaciones básicas** — las herramientas de uso diario, como un gestor de archivos, la configuración y una terminal para quien la quiera.
4. **Herramientas gráficas del sistema** — controladores, actualizaciones, una tienda de aplicaciones, impresoras y Wi-Fi, todo gestionado desde el escritorio.
5. **Imagen instalable** — una imagen de arranque que puedes probar en una máquina virtual o instalar.

## Compilación

Las instrucciones de compilación se añadirán aquí a medida que lleguen las primeras partes de AlazOS.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## Contribuir

Las ideas, los informes de errores y las contribuciones son bienvenidos como
[issues](https://github.com/SametEge/AlazOS/issues) y pull requests.

## Licencia

Previsto: doble licencia [MIT](LICENSE-MIT) o [Apache-2.0](LICENSE-APACHE), a tu elección,
como es habitual en los proyectos de Rust. El kernel Linux y los demás componentes incluidos mantienen
sus propias licencias.
