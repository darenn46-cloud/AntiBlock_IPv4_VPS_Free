# Cloudflare Tunnel (cloudflared Quick Tunnel) для NekoBox

> Обновлено: 2026-12-14. Описание основано на сохранённой конфигурации VPS и тестах 2026-12-10/11; доступность канала в данный момент здесь повторно не проверялась. Это **Cloudflare Tunnel**, не Cloudflare Worker.

## Схема эшелона

```text
NekoBox (VLESS + TLS + WebSocket)
  -> Cloudflare Edge :443 (адрес quick tunnel)
  -> cloudflared.service на VPS
  -> http://127.0.0.1:8080
  -> Xray / 3x-ui Inbound 13 (VLESS WebSocket, /vless)
```

Эшелон использует временный Quick Tunnel домен `*.trycloudflare.com`. Это отдельный канал от Cloudflare Worker (`*.workers.dev`) и от Tailscale Funnel. Клиентский UUID должен существовать в Xray Inbound 13.

## Что было настроено на VPS

В документации VPS зафиксированы:

- бинарь `/usr/local/bin/cloudflared`, версия `2026.12.0` на момент проверки;
- systemd unit `cloudflared.service`, включённый в автозапуск и настроенный на перезапуск;
- origin: `http://127.0.0.1:8080` — Xray WebSocket endpoint `/vless`;
- запуск Quick Tunnel без токена: `cloudflared tunnel --no-autoupdate --url http://127.0.0.1:8080`.

Ключевые строки unit-файла (без секретов):

```ini
[Service]
ExecStart=/usr/local/bin/cloudflared tunnel --no-autoupdate --url http://127.0.0.1:8080
Restart=always
RestartSec=10
TimeoutStartSec=0
```

Это конфигурация уже подготовленного VPS. `scripts/setup_server.sh` не устанавливает и не восстанавливает этот отдельный service.

## Профиль NekoBox

Quick Tunnel выдаёт случайное имя домена. Подставьте **актуальный hostname** и разрешённый ему IPv4 edge в шаблон. Не копируйте старый URL после перезапуска `cloudflared`.

```text
vless://<UUID_КЛИЕНТА>@<CF_EDGE_IPV4>:443?security=tls&sni=<CURRENT_TRYCLOUDFLARE_HOST>&type=ws&path=%2Fvless&host=<CURRENT_TRYCLOUDFLARE_HOST>&encryption=none&fp=chrome#cloudflare-tunnel
```

Поля в NekoBox:

| Поле | Значение |
|---|---|
| Тип | VLESS |
| Address | Текущий IPv4 Cloudflare edge для hostname туннеля (или сам hostname, если DNS и IPv4-only работают) |
| Port | `443` |
| TLS | Включён |
| SNI | Текущий Quick Tunnel hostname, например `name.trycloudflare.com` |
| Transport | WebSocket |
| Path | `/vless` |
| Host | Текущий Quick Tunnel hostname |
| UUID | UUID пользователя из Xray Inbound 13 |

Это обычный VLESS WS профиль, направленный на Xray `127.0.0.1:8080`. Не путайте его с Tailscale MUX-профилем `:10000` → `sing-box-mux` `:8090`; для Cloudflare Tunnel не включайте MUX без отдельного подтверждённого серверного маршрута.

## Как узнать текущий hostname

Quick Tunnel hostname случайный и может измениться после перезапуска сервиса или VPS. Получите свежий адрес из журнала на VPS:

```bash
journalctl -u cloudflared --no-pager | grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' | tail -n 1
```

Затем разрешите этот hostname через DNS и обновите одновременно `Address` (если используете IP), `SNI` и `Host` в профиле NekoBox. Подробности и любые локальные автоматизаторы выдачи ссылки, которых нет в этом репозитории, не следует считать частью `setup_server.sh`.

## Записанные проверки и ограничения

В локальной документации записана проверка 2026-12-11: 20 из 20 запросов, среднее время около 0,59 с; тест передачи 10 МБ — около 1,33 с. Это результаты тогдашнего теста, а не гарантия текущей доступности или пропускной способности.

Quick Tunnel не даёт постоянного hostname: адрес меняется при рестарте. Для стабильного собственного hostname требуется отдельная настройка named tunnel и домена; она не включена в эту схему.

## Безопасность

- Не публикуйте UUID клиентов, Tunnel Token, auth key и другие учётные данные.
- В публичных примерах используйте `<UUID_КЛИЕНТА>` и актуальные параметры как placeholders, а не рабочие секреты.
- Не заменяйте origin на внешний IP VPS: сохранённая схема проксирует только на `127.0.0.1:8080`.
