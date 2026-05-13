# Сайт-презентация AlmazOS

Одностраничный сайт-концепт. Один HTML-файл, шрифты с Google Fonts, без сборки.

---

## Локальный просмотр

Открыть `index.html` в браузере. Всё.

Или поднять локальный сервер (для красоты, не обязательно):

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .

# Открыть: http://localhost:8000
```

---

## Деплой на GitHub Pages

1. Зайдите в **Settings → Pages** репозитория.
2. В разделе **Source** выберите ветку (обычно `main`).
3. В поле **Folder** выберите `/site` (если хотите, чтобы Pages обслуживал именно этот подкаталог).
4. Нажмите **Save**.
5. Через 1–2 минуты сайт будет доступен по адресу:

   ```
   https://<ваш-логин>.github.io/<имя-репозитория>/
   ```

Если в Pages нельзя выбрать подкаталог напрямую (старые настройки), используйте один из вариантов:

### Вариант A — отдельная ветка `gh-pages`

```bash
git checkout --orphan gh-pages
git rm -rf .
cp site/index.html .
git add index.html
git commit -m "site: initial publish"
git push origin gh-pages
```

Потом в Settings → Pages указать ветку `gh-pages`, папку `/`.

### Вариант B — GitHub Actions

Создайте `.github/workflows/deploy.yml`:

```yaml
name: Deploy site to Pages

on:
  push:
    branches: [main]
    paths: ['site/**']

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./site
      - id: deployment
        uses: actions/deploy-pages@v4
```

После пуша в `main` сайт автоматически развернётся.

---

## Деплой на свой хостинг

Просто скопируйте `index.html` в корень публичной папки. Это статика, никакие зависимости не нужны.

---

## Изменение содержимого

Весь HTML, CSS и анимации — в одном файле `index.html`. Структура:

- `<style>` сверху — все стили,
- `<body>` — разделы по порядку (Hero → Концепция → Архитектура → ...),
- `<script>` в конце — небольшой intersection observer.

CSS-переменные в `:root` — там можно поменять цвета:

```css
--accent: #ff7a1a;   /* основной акцент */
--bg: #07080b;       /* фон */
--text: #e6e1d1;     /* основной текст */
--signal: #5fd4d6;   /* индикатор статуса */
--danger: #d63d3d;   /* красный для запретов */
```

Шрифты подгружаются с Google Fonts: Unbounded (заголовки), Onest (текст), JetBrains Mono (технические маркеры). Все три поддерживают кириллицу.
