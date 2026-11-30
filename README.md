# Community Marketplace — Frontend

Отдельный фронтенд Telegram Mini App для общей доски объявлений (разрешённые законом товары).

## Что внутри
- `index.html` — интерфейс: лента, «Мои товары», создание объявления и смена статуса.
- `config.js` — адрес backend API, который нужно указать перед публикацией.

## Публикация через GitHub Pages
1. Создай репозиторий `community-marketplace-frontend`.
2. Загрузи в корень репозитория **оба файла**: `index.html` и `config.js`.
3. Открой `config.js` и замени `https://YOUR-API.onrender.com` на адрес Web Service из Render.
4. В GitHub открой **Settings → Pages**.
5. В разделе Build and deployment выбери **Deploy from a branch**, ветку `main`, папку `/ (root)`, нажми Save.
6. Дождись появления HTTPS-адреса GitHub Pages.
7. В @BotFather установи этот адрес как Web App / Menu Button URL.

## Важно
- Открывать приложение нужно из Telegram, иначе Telegram initData отсутствует и личные действия не работают.
- Фото пока задаётся HTTPS-ссылкой, загрузка файла с устройства ещё не реализована.
- Не добавляй в проект токены бота, пароли или ключи.
