# Общий прокси

Caddy обслуживает `app.skuffok.ru` и передаёт запросы на `TG_BOT`, а также
`lungate.org` и проксирует его на frontend-стек LunGate
(`lungate-frontend-web-1:8080`) через внешнюю сеть `lungate-go_default`.
Панели VPN и подписки обслуживаются собственными стеками.

Перед деплоем этого стека подними backend-стек LunGate: он создаёт сеть
`lungate-go_default`, к которой подключается Caddy. Caddy также подключается
к внешней сети `lungatebot_default`, где живёт Telegram-бот.

## Настройка

В Komodo задай переменные по примеру `.env.example`:

```dotenv
CADDY_IMAGE=caddy:2.11.9-alpine
TG_BOT=lungatebot-app-1:8000
```

Compose явно передаёт `TG_BOT` контейнеру Caddy. Переменные `PANEL_DOMAIN`,
`SUB_DOMAIN`, `DIRECT_DOMAIN`, `SUB_PATH`, `WS_PATH`, `XHTTP_PATH` здесь не нужны.
После изменения репозитория или переменных выполни Deploy стека в Komodo.

Если бот на том же сервере, подключи Caddy к его сети (сейчас
`lungatebot_default`) и укажи имя его контейнера. Если сеть бота называется
иначе, поправь внешнюю сеть `lungatebot` в `compose.yaml`.
Если бот на другой машине, задай `TG_BOT=IP:ПОРТ`; Docker-сеть между машинами
не распространяется. Предпочтителен адрес приватной сети между серверами.

Для запуска через CLI скопируй `.env.example` в `.env`, отредактируй значения
и выполни `docker compose up -d`. Порты TCP 80/443 должны быть свободны.
Данные Caddy сохраняются в томах `caddy_data` и `caddy_config` текущего проекта.
