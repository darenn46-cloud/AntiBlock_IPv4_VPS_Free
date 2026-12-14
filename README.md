# Multi-Echelon VPS Network Kit (0-Cost Edition)
> **Схема 100% бесплатного обхода блокировки IPv4 вашего VPS провайдерами и сетевыми фильтрами**

[![Author: darenN](https://img.shields.io/badge/Author-darenN-blue.svg?style=flat&logo=github)](#)
[![Topic: VPN Bypass](https://img.shields.io/badge/topic-vpn--bypass-green.svg)](#)
[![Topic: Reverse Tunnel](https://img.shields.io/badge/topic-reverse--tunnel-orange.svg)](#)
[![Topic: 0-Cost](https://img.shields.io/badge/cost-$0%20free-success.svg)](#)

> [!NOTE]
> **От автора (by darenN):**  
> *Данные действия протестированы лично мной, обходы искал с июня 2026 года, данные обходы не нашел в свободных источниках, все решения и победы достиг с помощью бесплатных подписок на ИИ.*

`vpn` • `vps-bypass` • `reverse-proxy` • `reverse-tunnel` • `tunneling` • `vless-reality` • `hysteria2` • `xray-core` • `3x-ui` • `cloudflare-workers` • `cloudflare-tunnel` • `tailscale-funnel` • `playit-gg` • `anycast` • `обход-блокировок` • `бесплатный-vpn` • `туннелирование` • `обратный-прокси`

---

## 🔍 Для кого этот проект (Популярные проблемы и решения)

Если вы искали решение по любому из этих запросов — этот репозиторий полностью решает вашу проблему:

- **"Заблокировали IP адрес VPS сервера что делать"** — автоматический переход на Anycast CDN / релеи (Cloudflare / Tailscale / Playit).
- **"Перестал работать Reality / VLESS / Shadowsocks"** — обход сетевых фильтров через WebSocket и обратные туннели.
- **"Провайдер заблокировал VPS / подсеть хостинга"** — маскировка за дата-центрами Cloudflare и Tailscale.
- **"Как сделать свой бесплатный VPN без бана"** — пошаговый подъем с нуля за 15 минут.
- **"Провайдер глушит UDP / WireGuard / OpenVPN"** — протокол Hysteria 2 через Playit.gg пробивает любые ограничения.
- **"Бесплатный reverse proxy туннель"** — Cloudflare Workers, Tailscale Funnel.
- **"Не работает Ютуб / Дискорд / Инстаграм на своем сервере"** — готовые профили для NekoBox и Hiddify.

---

<details>
<summary><b>Показать полный список ключевых поисковых тегов (SEO Keywords)</b></summary>

### Поисковые запросы на русском:
`vpn`, `впн`, `бесплатный vpn`, `свой vpn`, `обход блокировок`, `обход блокировки vps`, `заблокировали vps`, `бан ip vps`, `блокировка ютуб`, `обход блокировки discord`, `дискорд vpn`, `youtube vpn`, `не работает vless`, `reality заблокировали`, `как обойти блокировку vps`, `туннель для vpn`, `обратный прокси`, `бесплатный прокси`, `cloudflare vless worker`, `playit vpn`, `tailscale funnel vpn`, `hysteria 2 настройка`, `3x ui настройка`, `nekobox настройка`, `hiddify настройка`, `прокси для россии`, `любой провайдер`

### International / Global English Search Queries:
`free-vpn`, `vps-ban-bypass`, `unblock-vps`, `free-reverse-proxy`, `free-tunnel`, `vless`, `vless-reality`, `hysteria2`, `xray`, `xray-core`, `3x-ui`, `sing-box`, `nekobox`, `hiddify`, `cloudflare-worker-vless`, `tailscale-funnel-proxy`, `playit-gg-tunnel`, `udp-tunneling`, `quic-proxy`, `shadowsocks-blocked`, `isp-blocking`, `dpi-bypass`

</details>

---

## 🚀 Архитектура: 5 каналов доступа

Здесь описаны **пять отдельных профилей**, а не автоматическое переключение между ними. Cloudflare Worker и Cloudflare Tunnel направляют WebSocket на Xray `127.0.0.1:8080`. У Tailscale Funnel профили `443`/`8443` ведут на Xray, а отдельный MUX-профиль `:10000` — в `sing-box-mux` `127.0.0.1:8090`. Playit использует Hysteria 2, Reality — прямой Xray inbound. При сбое нужно вручную выбрать другой профиль.

```mermaid
flowchart TD
    Client["Клиент (NekoBox / v2rayN)"]

    subgraph Echelons ["Каналы доступа и туннели"]
        E1["1. Cloudflare Worker :443 -> VPS :8080"]
        E2["2. Cloudflare Tunnel Quick Tunnel :443 -> cloudflared"]
        E3["3. Tailscale Funnel :10000 -> sing-box MUX :8090"]
        E4["4. Hysteria 2 UDP via Playit.gg"]
        E5["5. Резервный Reality TCP :25652"]
    end

    subgraph VPS ["Ваш VPS (Ubuntu 24.04)"]
        XrayWS["Xray Core (VLESS WS 127.0.0.1:8080 /vless)"]
        Cloudflared["cloudflared -> Xray WS :8080"]
        SingBoxMux["sing-box MUX (VLESS WS 127.0.0.1:8090 /vless)"]
        Hysteria["Hysteria 2 (:20443 UDP + Panel/Auth :2054)"]
        XrayDirect["Xray Core (Reality TCP :25652)"]
    end

    Client -->|Worker hostname:443| E1 --> XrayWS
    Client -->|Quick Tunnel hostname:443| E2 --> Cloudflared --> XrayWS
    Client -->|Tailscale Edge:10000| E3 --> SingBoxMux
    Client -->|Playit Anycast IPv4:UDP| E4 --> Hysteria
    Client -->|Прямой порт :25652| E5 --> XrayDirect
```

### Сводная таблица каналов

| № | Канал | Протокол | Внешний порт | Локальный вход VPS | Особенности |
|---|---|---|---|---|---|
| **1** | Cloudflare Worker | VLESS WS | `:443` (Cloudflare) | Xray WS `:8080` (`/vless`) | Worker hostname; отдельная схема от cloudflared |
| **2** | Cloudflare Tunnel (Quick Tunnel) | VLESS WS через `cloudflared` | `:443` (временный `*.trycloudflare.com`) | `cloudflared` → Xray WS `127.0.0.1:8080` | Случайный hostname меняется при рестарте; см. [гайд](docs/CLOUDFLARE_TUNNEL_GUIDE.md) |
| **3** | Tailscale Funnel + MUX | VLESS WS + MUX (`smux`) | `:10000` | sing-box MUX `127.0.0.1:8090` | Включить Multiplex в профиле NekoBox; см. [гайд](docs/TAILSCALE_FUNNEL_GUIDE.md) |
| **4** | Playit.gg Hysteria | Hysteria 2 (QUIC) | Playit UDP `:PORT` | Hysteria `:20443` UDP | Отдельный UDP-канал |
| **5** | Резервный Direct | VLESS Reality | `:25652` | Xray Reality `:25652` | Прямой канал к VPS |

<img width="2752" height="1536" alt="image" src="https://github.com/user-attachments/assets/3c8e3723-2d3a-4026-8015-5ddd574378d6" />

> [!TIP]
> **Не путайте Funnel-порты:** на описанной VPS обычные Funnel-профили `443` и `8443` направлены на Xray `127.0.0.1:8080`. Для отдельного профиля с мультиплексированием NekoBox используется Funnel `:10000` → `127.0.0.1:8090` (`sing-box-mux`). В этом профиле включите Multiplex в NekoBox; подробности и ограничения — в [`docs/TAILSCALE_FUNNEL_GUIDE.md`](docs/TAILSCALE_FUNNEL_GUIDE.md). Изменение MUX-профиля не требует перенастраивать остальные туннели.

---

## 🛠️ Быстрый старт на чистом сервере

Требования: Ubuntu 20.04 / 22.04 / 24.04, 1 vCPU, 1 GB RAM.

```bash
git clone https://github.com/darenn46-cloud/AntiBlock_IPv4_VPS_Free.git /opt/vps-bypass-kit
cd /opt/vps-bypass-kit/scripts
chmod +x setup_server.sh
sudo ./setup_server.sh
```

Скрипт автоматически:
1. Включает TCP BBR и создаёт 1 GB Swap.
2. Устанавливает **3X-UI** (Xray Core).
3. Устанавливает **Hysteria 2**, генерирует TLS-сертификат, копирует `config.yaml` и веб-панель `/opt/hysteria-panel/app.py`.
4. Скачивает **Playit.gg** и **Tailscale**.
5. Копирует systemd-шаблоны из `configs/systemd/` и настраивает правила `ufw`.

---

## ⚙️ Пошаговая настройка каждого эшелона

### Эшелон 5: Запасной прямой канал Reality (Порт 25652)
- Откройте панель 3X-UI (`https://<YOUR_VPS_IP>:2053`) и импортируйте схему из [`configs/3x-ui-inbounds-template.json`](configs/3x-ui-inbounds-template.json).
- **Inbound #1 (`inbound-25652-reality`):** прямой VLESS Reality на порту `25652` (маскировка `sony.com:443`, `flow: ""` пусто для совместимости со всеми клиентами). Используется как прямой канал, если провайдер не глушит подсеть хостинга.
- **Inbound #2 (`inbound-8080-ws`):** Port `8080`, Protocol `VLESS`, Network `ws`, Path `/vless`, Security `none` — локальный HTTP/WebSocket backend для Cloudflare Worker, Cloudflare Tunnel и Funnel на `443`/`8443`.

### Эшелон 1: Cloudflare Worker + VLESS WS (Порт 8080)
- 📖 **Подробная инструкция:** [`docs/CLOUDFLARE_WORKER_GUIDE.md`](docs/CLOUDFLARE_WORKER_GUIDE.md)
1. В Cloudflare создайте Worker с рабочим кодом из [`configs/cloudflare-worker.js`](configs/cloudflare-worker.js) *(использует нативный `cloudflare:sockets` для WebSocket-моста к VPS)*.
2. Задайте переменные окружения (`Settings -> Variables`): `VPS_HOST` (IPv4 VPS), `VPS_PORT` (`8080`), `WS_PATH` (`/vless`).
3. На клиенте указывайте Cloudflare Worker hostname, порт `443`, `SNI`/`Host` — hostname Worker, путь `/vless`.

### Эшелон 2: Cloudflare Tunnel (cloudflared Quick Tunnel)
- 📖 **Подробная инструкция и профиль NekoBox:** [`docs/CLOUDFLARE_TUNNEL_GUIDE.md`](docs/CLOUDFLARE_TUNNEL_GUIDE.md)
- На описанной VPS `cloudflared.service` направляет временный Quick Tunnel hostname `*.trycloudflare.com` на Xray WS `http://127.0.0.1:8080` (`/vless`). Это не Worker и не Tailscale Funnel.
- Quick Tunnel hostname меняется после рестарта `cloudflared`; перед подключением обновите hostname в `Address`/`SNI`/`Host` профиля NekoBox. Не публикуйте UUID или Tunnel Token.
- Это описывает ранее развёрнутый сервис; `scripts/setup_server.sh` не устанавливает cloudflared и не создаёт Quick Tunnel.

### Эшелон 3: Tailscale Funnel + MUX для NekoBox
- 📖 **Подробная инструкция:** [`docs/TAILSCALE_FUNNEL_GUIDE.md`](docs/TAILSCALE_FUNNEL_GUIDE.md)
- **Проверенный профиль MUX:** внешний порт `10000` → Funnel → `http://127.0.0.1:8090` → отдельный `sing-box-mux.service` (VLESS WebSocket `/vless`, `smux`). В настройках этого профиля NekoBox включите **Multiplex**.
- На той же VPS Funnel `443` и `8443` остаются направлены на обычный Xray WS `127.0.0.1:8080`. Это отдельные профили; не включайте MUX для них без изменения backend.
- UUID должен быть добавлен и в Xray/3x-ui, и в клиентский список MUX-сервиса. Реальные UUID и ключи доступа не публикуйте.
- Это описание фактически развёрнутой конфигурации VPS; скрипт `scripts/setup_server.sh` не устанавливает и не восстанавливает отдельный MUX-сервис автоматически.

### Эшелон 4: Hysteria 2 + Playit.gg (Anycast UDP Relay)
- 📖 **Подробная инструкция:** [`docs/PLAYIT_SETUP_GUIDE.md`](docs/PLAYIT_SETUP_GUIDE.md)
1. Настройте секреты в `/etc/hysteria/config.yaml` и `/etc/systemd/system/hysteria-panel.service`, затем запустите сервисы:
   ```bash
   sudo playit setup
   sudo systemctl enable --now hysteria-server hysteria-panel playit
   ```
2. В панели Playit.gg выберите **строго `Custom` -> `UDP`** (НЕ Minecraft / Terraria!), Local Port `20443`.
3. В клиенте укажите **числовой IPv4 Playit** (`147.185.x.x:<PORT>`), `SNI: bing.com`, `insecure: true`, `Hop Interval: 0`.

---

## ⚠️ Частые ошибки и их решение

1. **`connectex: The requested address is not valid in its context` (`WinSock 10049`) в Windows/NekoBox:**
   - **Причина:** В вашей сети Windows нет рабочего IPv6, но домены туннелей (`*.ts.net`, `*.tun.ply.gg`, `*.workers.dev`) отдают `AAAA`-записи IPv6. Настройка «Маршрутизация -> Стратегия IPv4» в NekoBox действует только на сайты *внутри* VPN, а не на подключение к самому серверу.
   - **Фикс:** В свойствах профиля в NekoBox переключите **`Domain Strategy` -> `IPv4 Only`** либо впишите в поле `Address` прямой **IPv4-адрес шлюза**, оставив домен в `SNI` и `Host`.
2. **`bind: address already in use` при запуске Xray на порту 443:**
   - **Причина:** Tailscale Funnel запущен с `--https=443`, заняв `tailscale0:443`.
   - **Фикс:** Переведите Tailscale Funnel на `--https=8443` (`sudo tailscale funnel reset && sudo tailscale funnel --bg --https=8443 http://127.0.0.1:8080`), либо явно пропишите IP сетевого интерфейса VPS в поле `Listen` инбаунда `443` в 3X-UI.

---

## 🔒 Безопасность и конфиденциальность

- Все конфигурации в репозитории обезличены — перед запуском в продакшене замените шаблонные пароли, UUID и секреты в `hysteria-config.yaml` и `hysteria-panel.service`.
- Всегда используйте фаервол (`ufw`), ограничивайте доступ к панелям (`2053`, `2054`).
- Репозиторий предназначен для резервного копирования и автономного развертывания.
