# 001 — Кольори в токени (`:root`)

**Блокування:** `TOUCHES-DS` (створює джерело токенів у `styles.css`). Не `REQUIRES-APPROVAL`.
**Canon:** public-2026.11.06-1 · 2ff9cedd3abd8868acb8ea7c4fffa3b32cd6ed6971788ad3aca4a1a8d19ab78f · правило B-1 (detector, severity red) · детектор unslop 1.0.3.

## 1. Проблема
Кольори зашиті сирими значеннями, токенів у проєкті нема.
- `styles.css:29` — `background-color: #ddd;` (B-1, детектор)
- `styles.css:80` — `background-color: #ddd;` (B-1, детектор)
- Той самий клас проблеми (судження, не детектор): `styles.css:24` `color: blue;`, `:33` і `:87` `outline: 3px solid orange;`, `:43`, `:58`, `:92` `... solid black;`

## 2. Ціль
На початку `styles.css` (перед `* {`) додати рівно це:
```css
:root {
  --color-link: blue;
  --color-hover-bg: #ddd;
  --color-focus: orange;
  --color-line: black;
}
```
Значення лишаються ТІ САМІ — змінюється тільки джерело. Вигляд сайту не змінюється.

## 3. Конвенції репо
Окремого файлу токенів нема; єдиний стиль — `styles.css`. Тому джерело токенів — `:root` у цьому ж файлі.

## 4. Кроки
1. Вставити блок `:root` з п.2 у рядок 1 `styles.css`, потім порожній рядок.
2. `color: blue;` → `color: var(--color-link);` (у `nav a`).
3. Обидва `background-color: #ddd;` → `background-color: var(--color-hover-bg);`.
4. Обидва `outline: 3px solid orange;` → `outline: 3px solid var(--color-focus);`.
5. Три `1px solid black` → `1px solid var(--color-line)` (`.card`, `th, td`, `footer`).

## 5. Межі
Не змінювати самі значення кольорів, відступи, HTML. Не чіпати план 005 (рамки) — він вирішує, чи лишаються лінії взагалі.

## 6. Перевірка
- `grep -nE '#[0-9a-fA-F]{3,6}|\b(blue|orange|black)\b' styles.css` → збіги лише всередині `:root`.
- `node <unslop>/scripts/detect.mjs . --json` → нема B-1.
- Відкрити `index.html` і `booking.html` у браузері: наведення на меню й кнопку дає той самий сірий фон, Tab дає помаранчеву рамку фокусу — як до змін.
