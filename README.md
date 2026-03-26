# 📰 НовостиSwipe — Русский → العربية

Мобильное приложение для изучения арабского языка через русские новости.  
Свайпай карточки, учи слова, читай новости!

## Как работает

- **Тап по карточке** — переключение между русским текстом и арабским переводом
- **Свайп вправо →** — отметить как "выучено"
- **Свайп влево ←** — пропустить
- **★ Звёздочка** — сохранить в закладки
- Прогресс и закладки сохраняются в localStorage

## Деплой на GitHub Pages

### Вариант 1: Через GitHub UI

1. Создай новый репозиторий на GitHub (например `novosti-swipe`)
2. Загрузи все файлы из папки в репозиторий
3. Перейди в **Settings → Pages**
4. В разделе **Source** выбери **Deploy from a branch**
5. Выбери ветку `main` и папку `/ (root)`
6. Нажми **Save**
7. Через пару минут приложение будет доступно по адресу:  
   `https://ТВОЙ_ЮЗЕРНЕЙМ.github.io/novosti-swipe/`

### Вариант 2: Через терминал

```bash
# Клонируй или создай репо
git init
git add .
git commit -m "Initial commit: НовостиSwipe app"
git branch -M main
git remote add origin https://github.com/ТВОЙ_ЮЗЕРНЕЙМ/novosti-swipe.git
git push -u origin main
```

Затем включи GitHub Pages в настройках репозитория.

## Структура

```
novosti-swipe/
├── index.html      ← Всё приложение (HTML + CSS + JS)
├── manifest.json   ← PWA манифест
└── README.md       ← Этот файл
```

## Технологии

- Чистый HTML/CSS/JS — без фреймворков
- Оптимизирован под мобильные (touch events, safe-area, viewport)
- PWA-ready (manifest, standalone mode)
- localStorage для сохранения прогресса
- Google Fonts: IBM Plex Sans + Noto Naskh Arabic

## Добавление иконок (опционально)

Для полноценного PWA создай иконки `icon-192.png` и `icon-512.png` и положи рядом с `index.html`.

## Лицензия

MIT — используй как хочешь!
