# HSF · Haptic Speech Feedback Protocol · черновик

> **Статус:** `DRAFT v0.1`
> **Стабильность:** не стабильна.
> **Зрелость:** базовый словарь зафиксирован, временные характеристики предварительные.

HSF — единственный канал обратной связи в AlmazOS. Вибрация заменяет звуки, всплывающие окна и уведомления.

---

## Принципы

1. **Каждый паттерн уникален.** Пользователь должен различать их вслепую.
2. **Базовый словарь — не более 8 паттернов.** Больше — пользователь не запомнит.
3. **Паттерн всегда короче 1 секунды.** Длинная вибрация утомляет.
4. **Пауза между паттернами — обязательна.** Иначе они сливаются.
5. **Никаких «полу-паттернов».** Либо паттерн выдаётся целиком, либо никак.

---

## Описание паттерна

Паттерн HSF — это последовательность импульсов, каждый со своей длительностью, амплитудой и частотой.

```
Pattern {
  id: string,
  meaning: string,
  duration_total_ms: number,
  pulses: Pulse[]
}

Pulse {
  duration_ms: number,
  amplitude: 0.0..1.0,
  frequency_hz: number,
  shape: "square" | "triangle" | "sine"
}
```

---

## Базовый словарь

### `ok.recognized` — Речь распознана

> Ровная в такт речи. Подтверждает, что система слышит и понимает.

```
pulses: [
  { duration_ms: 80, amplitude: 0.4, frequency_hz: 180, shape: "sine" }
]
повтор: каждые 800 мс пока речь идёт
```

### `intent.accepted` — Намерение принято

> Короткий импульс. Система получила Intent, начала обработку.

```
pulses: [
  { duration_ms: 60, amplitude: 0.7, frequency_hz: 200, shape: "square" }
]
```

### `intent.completed` — Намерение выполнено

> Двойной импульс. Действие завершено успешно.

```
pulses: [
  { duration_ms: 50, amplitude: 0.7, frequency_hz: 200, shape: "square" },
  { duration_ms: 80, pause_ms: 50 },
  { duration_ms: 50, amplitude: 0.7, frequency_hz: 200, shape: "square" }
]
```

### `low.confidence` — Низкая уверенность

> Лёгкие сбои. Система поняла, но не до конца уверена. Уточни.

```
pulses: [
  { duration_ms: 40, amplitude: 0.5, frequency_hz: 180, shape: "triangle" },
  { duration_ms: 30, pause_ms: 30 },
  { duration_ms: 60, amplitude: 0.6, frequency_hz: 160, shape: "triangle" },
  { duration_ms: 40, pause_ms: 20 },
  { duration_ms: 40, amplitude: 0.5, frequency_hz: 180, shape: "triangle" }
]
```

### `error.recognition` — Не понял

> Рваная вибрация. Система не смогла распознать команду.

```
pulses: [
  { duration_ms: 30, amplitude: 0.8, frequency_hz: 220, shape: "square" },
  { duration_ms: 100, pause_ms: 100 },
  { duration_ms: 30, amplitude: 0.8, frequency_hz: 220, shape: "square" },
  { duration_ms: 80, pause_ms: 80 },
  { duration_ms: 30, amplitude: 0.8, frequency_hz: 220, shape: "square" }
]
```

### `error.critical` — Критическая ошибка

> Длинный сигнал. Что-то сломалось на системном уровне.

```
pulses: [
  { duration_ms: 600, amplitude: 0.9, frequency_hz: 80, shape: "sine" }
]
```

### `waiting` — Ожидание ввода

> Затухание. Система ждёт продолжения от пользователя.

```
pulses: [
  { duration_ms: 200, amplitude: 0.6 → 0.0 (затухание), frequency_hz: 150, shape: "sine" }
]
повтор: каждые 2000 мс пока система ждёт
```

### `attention` — Обрати внимание

> Тройной импульс. Что-то важное, требующее реакции пользователя.

```
pulses: [
  { duration_ms: 80, amplitude: 0.9, frequency_hz: 220, shape: "square" },
  { duration_ms: 60, pause_ms: 60 },
  { duration_ms: 80, amplitude: 0.9, frequency_hz: 220, shape: "square" },
  { duration_ms: 60, pause_ms: 60 },
  { duration_ms: 120, amplitude: 0.9, frequency_hz: 220, shape: "square" }
]
```

---

## Расширения

Приложения уровня L7 могут регистрировать собственные паттерны через расширение словаря, но:

- не могут переопределять базовые паттерны,
- обязаны держать собственные паттерны в пределах общих принципов,
- обязаны проходить проверку на различимость с базовым словарём.

---

## Открытые вопросы

- [ ] Конкретные частоты и амплитуды — нужны эксперименты на реальном LRA.
- [ ] Как обрабатывать конфликт паттернов (два события одновременно)?
- [ ] Поддержка пространственной вибрации (два мотора, левый и правый) — обязательна или опциональна?
- [ ] Стандартизация на разных устройствах: что делать, если железо отличается?

См. также: [`docs/06-interaction-language.md`](../docs/06-interaction-language.md).
