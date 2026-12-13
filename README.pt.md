<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**Um sistema operacional rápido e leve baseado em Linux, com um ambiente de desktop escrito em Rust.**

AlazOS funciona sobre o kernel Linux e o combina com seu próprio desktop em Rust,<br>
criado para parecer mais rápido e usar menos memória que os desktops atuais.

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#licença)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

[English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · **Português** · [Русский](README.ru.md)

</div>

---

## Conteúdo

- [O que é](#o-que-é)
- [Visão](#visão)
- [Objetivos](#objetivos)
- [Estado](#estado)
- [Roteiro](#roteiro)
- [Compilação](#compilação)
- [Como contribuir](#como-contribuir)
- [Licença](#licença)

## O que é

AlazOS é um sistema operacional de código aberto construído sobre o kernel Linux. A base Linux traz o
suporte a hardware, os drivers e a estabilidade em que as pessoas já confiam. O que fica por cima é
novo: um ambiente de desktop escrito em Rust, projetado desde o início para ser rápido e leve no uso de RAM.

## Visão

Os desktops Linux costumam competir em quanto você pode personalizar. AlazOS segue o caminho oposto:
um desktop tão claro e familiar quanto o Windows, onde tudo de que você precisa já está
lá. Baixe, instale e comece a usar.

- **Simples e familiar** — um layout limpo e reconhecível, sem curva de aprendizado.
- **Pronto para usar** — o essencial do dia a dia vem incluído e configurado desde a primeira inicialização.
- **Sem precisar de terminal** — nada no uso diário deve jamais exigir digitar um comando.
- **Ferramentas gráficas para tudo** — drivers, atualizações, instalação de apps, impressoras e Wi-Fi
  são todos gerenciados pelo desktop, com telas de configuração claras em vez de arquivos de configuração.

## Objetivos

- **Rápido** — o desktop deve abrir, alternar e responder sem espera.
- **Leve na memória** — deixar o máximo possível de RAM para os apps que você realmente usa.
- **Rust onde importa** — o desktop é escrito em Rust para ter velocidade e segurança de memória.
- **Código aberto** — cada parte é desenvolvida de forma aberta, neste repositório.

O desempenho será medido e publicado aqui quando houver algo para medir.

## Estado

AlazOS está em fase inicial de desenvolvimento, e ainda não há código neste repositório.

| Feito | Ainda não |
|---|---|
| Repositório criado | Tudo o que está no roteiro |

## Roteiro

Previsto, e sujeito a mudanças conforme o trabalho avança:

1. **Sistema base** — definir como a base Linux será montada e preparar a compilação.
2. **Núcleo do desktop** — o compositor e o shell em Rust: janelas, painel e lançador.
3. **Apps essenciais** — as ferramentas do dia a dia, como um gerenciador de arquivos, as configurações e um terminal para quem quiser.
4. **Ferramentas gráficas do sistema** — drivers, atualizações, uma loja de apps, impressoras e Wi-Fi, tudo gerenciado pelo desktop.
5. **Imagem instalável** — uma imagem inicializável que você pode testar em uma máquina virtual ou instalar.

## Compilação

As instruções de compilação serão adicionadas aqui à medida que as primeiras partes do AlazOS chegarem.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## Como contribuir

Ideias, relatos de bugs e contribuições são bem-vindos como
[issues](https://github.com/SametEge/AlazOS/issues) e pull requests.

## Licença

Previsto: licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha,
como é comum em projetos Rust. O kernel Linux e os demais componentes incluídos mantêm suas próprias
licenças.
