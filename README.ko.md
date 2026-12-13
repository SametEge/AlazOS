<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**Rust로 작성된 데스크톱 환경을 갖춘, 빠르고 가벼운 Linux 기반 운영체제.**

AlazOS는 Linux 커널 위에서 동작하며, 자체 Rust 데스크톱과 짝을 이룹니다.<br>
오늘날의 데스크톱보다 더 빠르게 느껴지고 메모리를 덜 쓰도록 만들어지고 있습니다.

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#라이선스)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

[English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## 목차

- [소개](#소개)
- [비전](#비전)
- [목표](#목표)
- [현황](#현황)
- [로드맵](#로드맵)
- [빌드](#빌드)
- [기여하기](#기여하기)
- [라이선스](#라이선스)

## 소개

AlazOS는 Linux 커널을 기반으로 만든 오픈 소스 운영체제입니다. Linux 기반은 사람들이 이미 믿고 쓰는 하드웨어 지원, 드라이버, 안정성을 가져다줍니다. 그 위에 올라가는 것은 새롭습니다. 처음부터 빠르고 RAM을 적게 쓰도록 설계된, Rust로 작성된 데스크톱 환경입니다.

## 비전

Linux 데스크톱은 흔히 얼마나 많이 커스터마이즈할 수 있는지로 경쟁합니다. AlazOS는 반대 방향으로 갑니다. Windows처럼 명확하고 익숙하며, 필요한 모든 것이 이미 갖춰진 데스크톱입니다. 내려받고, 설치하고, 바로 사용하세요.

- **단순하고 익숙함** — 깔끔하고 낯익은 레이아웃으로, 따로 배울 필요가 없습니다.
- **설치 즉시 사용 가능** — 일상에 필요한 것들이 포함되어 있고, 첫 부팅부터 설정되어 있습니다.
- **터미널 불필요** — 일상적인 사용에서 명령어를 입력해야 하는 일은 결코 없어야 합니다.
- **모든 것을 위한 그래픽 도구** — 드라이버, 업데이트, 앱 설치, 프린터, Wi-Fi 모두 데스크톱에서 처리하며, 설정 파일 대신 명확한 설정 화면을 제공합니다.

## 목표

- **빠름** — 데스크톱은 기다림 없이 열리고, 전환되고, 반응해야 합니다.
- **가벼운 메모리 사용** — 실제로 사용하는 앱을 위해 RAM을 최대한 많이 남겨 둡니다.
- **중요한 곳에 Rust** — 데스크톱은 속도와 메모리 안전성을 위해 Rust로 작성됩니다.
- **오픈 소스** — 모든 부분이 이 저장소에서 공개적으로 개발됩니다.

측정할 만한 것이 생기면 성능을 측정해 이곳에 공개할 예정입니다.

## 현황

AlazOS는 초기 개발 단계에 있으며, 이 저장소에는 아직 코드가 없습니다.

| 완료 | 아직 |
|---|---|
| 저장소 생성 | 로드맵의 모든 항목 |

## 로드맵

계획된 내용이며, 작업이 진행됨에 따라 바뀔 수 있습니다:

1. **기본 시스템** — Linux 기반을 어떻게 구성할지 정하고 빌드 환경을 갖춥니다.
2. **데스크톱 코어** — Rust 컴포지터와 셸: 창, 패널, 런처.
3. **핵심 앱** — 파일 관리자, 설정, 그리고 원하는 사람을 위한 터미널 같은 일상 도구.
4. **그래픽 시스템 도구** — 드라이버, 업데이트, 앱 스토어, 프린터, Wi-Fi를 모두 데스크톱에서 관리.
5. **설치 가능한 이미지** — 가상 머신에서 사용해 보거나 설치할 수 있는 부팅 가능한 이미지.

## 빌드

AlazOS의 첫 부분이 완성되는 대로 빌드 방법을 이곳에 추가할 예정입니다.

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## 기여하기

아이디어, 버그 보고, 기여는 [이슈](https://github.com/SametEge/AlazOS/issues)와 풀 리퀘스트로 환영합니다.

## 라이선스

계획: [MIT](LICENSE-MIT) 또는 [Apache-2.0](LICENSE-APACHE) 중 원하는 쪽을 선택할 수 있는 이중 라이선스이며, 이는 Rust 프로젝트에서 흔한 방식입니다. Linux 커널과 기타 포함된 구성 요소는 각자의 라이선스를 따릅니다.
