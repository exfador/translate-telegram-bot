# Переводчик для Telegram на Python

Выберите язык перевода в меню и отправьте текст. Бот определит исходный язык и пришлёт перевод в тот же чат. Выбранный язык сохраняется отдельно для каждого пользователя.

## Из чего состоит бот

- [bot.py](bot.py) запускает aiogram и подключает базу данных.
- [handlers.py](handlers.py) обрабатывает сообщения и передаёт текст в Googletrans.
- [database.py](database.py) работает с MySQL через aiomysql.

## Зависимости

```bash
python -m pip install aiogram aiomysql googletrans==4.0.0-rc1 gtts ping3 requests python-dotenv
```

Для запуска также нужны настройки Telegram и MySQL. Текст обрабатывает внешний сервис перевода, поэтому не отправляйте боту конфиденциальные сообщения.

[Канал автора](https://t.me/naumov_glav)
