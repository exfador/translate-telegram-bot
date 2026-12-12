![Переводчик для Telegram](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-translate-telegram-bot.png)

# Перевод сообщений в Telegram

Выберите язык в меню и отправьте текст. Бот определит язык оригинала и пришлёт перевод в тот же чат. Для каждого пользователя хранится свой язык перевода.

## Пример диалога

> **Язык перевода**　Русский
>
> **Вы**　The order is ready.
>
> **Пример перевода**　Заказ готов.

> [!NOTE]
> Текст передаётся во внешний сервис перевода. Не отправляйте конфиденциальную переписку.

## Из чего состоит бот

- [bot.py](bot.py) запускает aiogram и подключает базу данных.
- [handlers.py](handlers.py) обрабатывает сообщения и передаёт текст в Googletrans.
- [database.py](database.py) работает с MySQL через aiomysql.

## Зависимости

```bash
python -m pip install aiogram aiomysql googletrans==4.0.0-rc1 gtts ping3 requests python-dotenv
```

Для запуска также нужны настройки Telegram и MySQL.

[Канал автора](https://t.me/naumov_glav)
