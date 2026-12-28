# English Practice — GitHub Pages starter

## Структура

- `index.html` — главная страница со ссылками на все тренажёры.
- `exercises/` — папка для отдельных HTML-заданий.

## Как опубликовать

1. Создайте на GitHub публичный репозиторий, например `english-practice`.
2. Загрузите в него всё содержимое этой папки: `index.html` и папку `exercises`.
3. Откройте **Settings → Pages**.
4. В разделе **Build and deployment** выберите **Deploy from a branch**.
5. Выберите ветку `main` и папку `/(root)`, затем нажмите **Save**.

Адрес сайта будет примерно таким:
`https://ВАШ-ЛОГИН.github.io/english-practice/`

## Как добавлять новые задания

1. Сохраните новый тренажёр с уникальным понятным именем, например:
   `city-life-b1.html`
2. Загрузите его в папку `exercises/`.
3. Откройте корневой `index.html` и добавьте ещё одну карточку-ссылку по образцу:

```html
<section class="card">
  <h2>Speaking · City Life</h2>
  <a href="exercises/city-life-b1.html">City Life — Speaking Practice →</a>
  <div class="meta">Уровень B1 · устная практика</div>
</section>
```

Переименовывать задания в `index.html`, `index1.html`, `index2.html` не нужно.
Каждое задание получает своё имя, а главная страница остаётся `index.html`.
