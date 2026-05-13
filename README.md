<div align="center">

# AlmazOS

**Сенсорная операционная система нового типа**

*Голос · Жесты · Вибрация · Контекст*

![status](https://img.shields.io/badge/status-concept-orange?style=flat-square)
![version](https://img.shields.io/badge/version-0.1-blue?style=flat-square)
![year](https://img.shields.io/badge/year-2026-lightgrey?style=flat-square)
![license](https://img.shields.io/badge/license-CC%20BY--SA%204.0-green?style=flat-square)

</div>

---

> **Не смотри — действуй.**

AlmazOS — концепт операционной системы, в которой голос, жесты, вибрация и контекст заменяют визуальный интерфейс. Когнитивное ядро **UCIL** (Binder · ClearScale · ContiMap), сенсорная архитектура **Kinect**, работа как единый живой организм.

Это **репозиторий концепта**, а не реализации. Здесь — документы, спецификации, языковые описания, манифест и сайт-презентация. Код придёт позже.

---

## Что внутри

```
almazos/
├── README.md              ← вы здесь
├── ROADMAP.md             ← план развития
├── CONTRIBUTING.md        ← как участвовать
├── LICENSE                ← CC BY-SA 4.0
│
├── docs/                  ← основная документация
│   ├── 01-concept.md
│   ├── 02-architecture.md
│   ├── 03-components.md
│   ├── 04-ucil.md
│   ├── 05-principles.md
│   ├── 06-interaction-language.md
│   ├── 07-hardware.md
│   ├── 08-teams.md
│   ├── 09-mvp.md
│   ├── 10-non-goals.md
│   └── 11-manifesto.md
│
├── spec/                  ← технические черновики
│   ├── intent-api.md
│   ├── hsf-protocol.md
│   └── gesture-vocabulary.md
│
├── site/                  ← одностраничный сайт-презентация
│   ├── index.html
│   └── README.md
│
└── examples/              ← примеры пользовательских сценариев
    └── voice-note-flow.md
```

---

## Быстрый старт

Если читаете впервые — порядок такой:

1. [Концепция](docs/01-concept.md) — зачем всё это
2. [Архитектура](docs/02-architecture.md) — как устроено
3. [UCIL](docs/04-ucil.md) — когнитивное ядро
4. [Принципы](docs/05-principles.md) — шесть правил
5. [Манифест](docs/11-manifesto.md) — финальная формулировка

Хотите красиво — откройте [сайт-презентацию](site/index.html) в браузере или подключите GitHub Pages (см. [site/README.md](site/README.md)).

---

## Ключевые идеи

| | |
|---|---|
| **Голос** | основной интерфейс — речь как естественная команда |
| **Жесты** | вспомогательный канал — движение тела как ввод |
| **Вибрация** | обратная связь — HSF, тактильный язык |
| **Контекст** | постоянный слой — непрерывная карта намерений |
| **UCIL** | когнитивный модуль — Binder, ClearScale, ContiMap |
| **Ядро** | AlmazOS Kernel — маршрутизация и синхронизация |
| **Сенсор** | Kinect-модуль — зрение, жесты, пространство |
| **Интеллект** | Copilot — намерение → действие |

---

## Статус

`v0.1 · Concept · 2026`

Проект находится на стадии **концептуальной разработки**. Зафиксированы:

- архитектурная схема (см. [02-architecture.md](docs/02-architecture.md))
- ядро UCIL и его три модуля (см. [04-ucil.md](docs/04-ucil.md))
- принципы взаимодействия (см. [05-principles.md](docs/05-principles.md))
- объём MVP (см. [09-mvp.md](docs/09-mvp.md))

Реализация — следующая фаза. См. [ROADMAP.md](ROADMAP.md).

---

## Лицензия

[CC BY-SA 4.0](LICENSE) — для документов и идей. Можно использовать, изменять и распространять при сохранении лицензии и указании авторства.

---

## Автор

Концепт: **Евгений**. 2026.

> AlmazOS — это инструмент, а не гаджет.
> Он должен работать как топор в руке, движение в кунг-фу, продолжение тела.
