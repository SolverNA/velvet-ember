# Royal Velvet — Руководство по изменению цветов

Все изменения вносятся в файл `theme.css`.

---

## Текущая палитра

| Название | Hex | CSS-переменная | Где используется |
|----------|-----|----------------|-----------------|
| Rose Quartz | `#e24c60` | `--pink` | H1, папки, активная вкладка, настройки, ссылки, прокрутка |
| Cinnabar | `#e7625f` | `--orange` | Ховер внутренних ссылок, код |
| Freesia | `#e2b850` | `--yellow` | H3, подсветка поиска, файлы при ховере |
| Blue Grotto | `#1f6cb0` | `--green` / `--blue` | H4, H5, внешние ссылки, таблица Dataview |
| Steel Blue | `#1a6aad` | `--purple` + прямой | H2, H6, шапка таблицы, выделение текста |
| Белый | `#ffffff` | прямой | Имена файлов в боковой панели |

Все цвета переопределяются в блоке **CUSTOM PALETTE** в самом конце `theme.css`.

---

## Где менять цвета

> Редактируй только блок `/* CUSTOM PALETTE */` в конце `theme.css` — не нужно трогать остальной код.

### Заголовки

| Заголовок | Цвет | Переменная |
|-----------|------|------------|
| H1 / заголовок документа | Rose Quartz `#e24c60` | `--pink` |
| H2 | Steel Blue `#1a6aad` | прямой override |
| H3 | Freesia `#e2b850` | `--yellow` |
| H4 | Blue Grotto `#1f6cb0` | `--green` |
| H5 | Blue Grotto `#1f6cb0` | `--blue` |
| H6 | Steel Blue `#1a6aad` | прямой override |

### Остальные элементы

| Элемент | Цвет | Переменная |
|---------|------|------------|
| Папки в файловом менеджере | Rose Quartz `#e24c60` | `--pink` |
| Имена файлов в боковой панели | `#ffffff` | прямой |
| Активная вкладка | Rose Quartz `#e24c60` | `--pink` |
| Заголовки в настройках Obsidian | Rose Quartz `#e24c60` | `--pink` |
| Заголовок документа (Rainbow режим) | Rose Quartz `#e24c60` | `--pink` |
| Шапка таблицы (фон) | Steel Blue `#1a6aad` | `--purple` |
| Шапка таблицы Dataview (фон) | Blue Grotto `#1f6cb0` | `--blue` |
| Внутренние ссылки (ховер) | Cinnabar светлый `#f2a8a6` | `--orangeSecondary` |
| Внешние ссылки (ховер) | Blue Grotto светлый `#67aae5` | `--greenSecondary` |
| Выделение текста (фон) | Steel Blue 20% | `--purple-200` |
| Подсветка поиска (фон) | Freesia 10% | `--yellow-100` |
| Прокрутка | Rose Quartz 10–30% | `--pink-100` / `--pink-300` |

---

## Блок CUSTOM PALETTE в theme.css

```css
.theme-dark,
.theme-light {
  /* Rose Quartz */
  --pink:            #e24c60;
  --pink-100:        rgba(226, 76, 96, 0.10);
  --pink-300:        rgba(226, 76, 96, 0.30);
  --pink-400:        rgba(226, 76, 96, 0.40);
  --pinkSecondary:   #f09ea9;

  /* Cinnabar */
  --orange:          #e7625f;
  --orange-100:      rgba(231, 98, 95, 0.10);
  --orangeSecondary: #f2a8a6;

  /* Freesia */
  --yellow:          #e2b850;
  --yellow-100:      rgba(226, 184, 80, 0.10);
  --yellow-700:      rgba(226, 184, 80, 0.70);

  /* Blue Grotto */
  --green:           #1f6cb0;
  --green-200:       rgba(31, 108, 176, 0.20);
  --greenSecondary:  #67aae5;
  --blue:            #1f6cb0;
  --blue-600:        rgba(31, 108, 176, 0.60);

  /* Steel Blue */
  --purple:          #1a6aad;
  --purple-200:      rgba(26, 106, 173, 0.20);
  --purple-pink:     #e7625f;
}

/* Имена файлов в боковой панели — белые */
.nav-file-title {
  color: #ffffff;
}

/* H2 и H6 — Steel Blue вместо красного */
h2,
.cm-header-2,
body.doc-title-h2 .inline-title {
  color: #1a6aad;
}

h6,
.cm-header-6,
body.doc-title-h6 .inline-title {
  color: #1a6aad;
}
```

---

## Как использовать произвольный цвет

Вместо hex можно подставить любое CSS-значение:

```css
color: hsl(352, 72%, 59%);
color: rgb(226, 76, 96);
color: #e24c60;
```
