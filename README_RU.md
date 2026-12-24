[English](/README.md) | [Русский](/README_RU.md) | [Telegram](https://t.me/+96HVPF3Ww6o3YTNi)

# ferrum-proxy-ros

> Multi-arch Docker-контейнер для **MikroTik RouterOS** на клиентской сборке **ferrum** — ядра с закрытым кодом, совместимого с конфигурациями Xray-core. Контейнер принимает прокси-ссылку через ENV, генерирует модульный JSON-конфиг Xray и может работать DNS-сервером с Fake-IP для сценариев роутинга в RouterOS.

[![Docker Pulls](https://img.shields.io/docker/pulls/medium1992/ferrum-proxy-ros?logo=docker&label=docker%20pulls)](https://hub.docker.com/r/medium1992/ferrum-proxy-ros)
[![Docker Image Size](https://img.shields.io/docker/image-size/medium1992/ferrum-proxy-ros/latest?logo=docker&label=image%20size)](https://hub.docker.com/r/medium1992/ferrum-proxy-ros)
[![License](https://img.shields.io/github/license/Medium1992/ferrum-proxy-ros)](./LICENSE)
![Platforms](https://img.shields.io/badge/arch-amd64%20%7C%20arm64%20%7C%20armv7%20%7C%20armv5-blue)
[![Telegram](https://img.shields.io/badge/Telegram-group-blue?logo=telegram)](https://t.me/+96HVPF3Ww6o3YTNi)

## ✨ Возможности

- **Multi-arch образ**: `amd64`, `arm64`, `arm/v7`, `arm/v5`.
- **Клиентское ядро ferrum**: сборка ferrum только с клиентской частью под все четыре архитектуры, скачивается при сборке образа из приватного релиза. `latest` следует за свежим релизом ferrum.
- **Парсер прокси-ссылки** через `LINK`: `vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://` / `hysteria2://`, `wireguard://` / `wg://`.
- **Актуальные транспорты Xray**: TCP, WS, HTTPUpgrade, gRPC, XHTTP, HTTP/2, KCP, QUIC и HTTP/3, если они описаны в ссылке.
- **Fake-IP DNS по умолчанию**: на каждый DNS-запрос контейнер отдает адрес из Fake-IP пула. Этот пул можно маршрутизировать обратно в контейнер, чтобы дальнейший доступ к ресурсу осуществлялся через прокси.
- **Real-IP DNS режим** через `DNS_MODE=real-ip`: выключает Fake-IP ответы и использует параллельные DoH-запросы к Google, Cloudflare и Quad9.
- **Модульный конфиг**: сгенерированные JSON-фрагменты лежат в `/etc/xray/`, туда же можно монтировать свои JSON-файлы.
- **Сетевые правила под RouterOS**: NFTables на `amd64`/`arm64` где доступно, legacy iptables fallback для старых платформ.

> В основном проверяется на RouterOS 7.21+. Нужен пакет `container` и `device-mode container=yes`.

## 🐳 Теги образов

| Тег | Назначение |
|---|---|
| `latest` | Свежий релиз ferrum. |
| `vX.Y.Z` | Конкретный релиз ferrum. |

Образы публикуются в:

- `ghcr.io/medium1992/ferrum-proxy-ros`
- `medium1992/ferrum-proxy-ros`

## ⚙️ Как это работает

При старте entrypoint создает такие фрагменты конфига:

| Файл | Назначение |
|---|---|
| `/etc/xray/20_log.json` | Логи Xray. |
| `/etc/xray/21_dns.json` | DNS в режиме Fake-IP или real-IP. |
| `/etc/xray/22_routing.json` | Правила DNS, Fake-IP и QUIC. |
| `/etc/xray/23_inbounds.json` | Mixed, transparent и DNS inbounds. |
| `/etc/xray/24_outbounds.json` | DNS, direct и block outbounds. |
| `/etc/xray/25_outbound.json` | Прокси outbound, сгенерированный из `LINK`. |

Xray запускается с `/etc/xray/` как директорией multi-file config, поэтому дополнительные смонтированные JSON-файлы могут расширять конфигурацию по правилам Xray.

## 🔧 Переменные окружения

| ENV | По умолчанию | Описание |
|---|---|---|
| `LINK` | пусто | Прокси-ссылка. Поддерживаются схемы: `vless`, `vmess`, `trojan`, `ss`, `hy2`/`hysteria2`, `wireguard`/`wg`. С пустым значением трафик идёт напрямую, с нераспознанной ссылкой — блокируется. |
| `LOG_LEVEL` | `error` | Уровень логов Xray. [Docs](https://xtls.github.io/ru/config/log.html#logobject). |
| `LOG_ACCESS` | пусто | Путь к access log. Пусто значит поведение Xray по умолчанию. |
| `LOG_ERROR` | пусто | Путь к error log. Пусто значит поведение Xray по умолчанию. |
| `LOG_DNS` | `false` | Включает логирование DNS-запросов в конфиге Xray DNS. [Docs](https://xtls.github.io/ru/config/dns.html#dnsobject). |
| `LOG_MASK` | пусто | Режим маскирования логов Xray, если поддерживается текущим ядром. |
| `DNS_MODE` | `fake-ip` | `fake-ip` выдает адреса из Fake-IP пула. Любое другое значение выключает Fake-IP и возвращает IP-адреса ресурсов через DoH. |
| `FAKE_IP_RANGE` | `198.18.0.0/15` | Диапазон Fake-IP пула. [Docs](https://xtls.github.io/ru/config/fakedns.html). |
| `DNS_DIRECT` | `true` | Отправляет собственные DoH-запросы контейнера напрямую, мимо прокси. `false` — резолвить через туннель; адрес самого прокси при этом резолвит системный резолвер, потому что резолвить его через туннель означало бы уже иметь туннель. |
| `MUX` | `false` | Включает Mux.Cool для ссылок VLESS и VMess: `settings.multiplex` ядра, который заменил `mux` аутбаунда. Для других протоколов игнорируется. |
| `MUX_CONCURRENCY` | `8` | Сколько TCP-потоков идёт в одном мультиплексированном соединении (`settings.multiplex.maxInnerConns`, раньше `concurrency`). |
| `MUX_XUDPCONCURRENCY` | `MUX_CONCURRENCY` | Сколько UDP-потоков (XUDP) идёт в одном мультиплексированном соединении (`settings.multiplex.xudpMaxInnerConns`, раньше `xudpConcurrency`). |
| `MUX_XUDPPROXYUDP443` | `reject` | Обработка UDP/443 под multiplex (`settings.multiplex.xudpProxyUDP443`). |
| `TPROXY` | `true` | С NFTables: `true` использует Redirect TCP + TProxy UDP, `false` использует Redirect TCP + TUN UDP. |
| `QUIC_DROP` | `false` | `true` добавляет в Xray routing правило блокировки UDP/443. |
| `HY2_HOP_INTERVAL` | `30` | Секунд между сменами удалённого порта, когда ссылка Hysteria2 просит port hopping (`mport` или диапазон портов). Не меньше 5. |

## 🛠 Установка в RouterOS

Сначала проверьте, что установлен пакет `container` и включена поддержка контейнеров:

```routeros
/system/device-mode/print
/system/device-mode/update mode=advanced container=yes
```

После команды есть около 5 минут, чтобы подтвердить изменение перезагрузкой питания или нажатием физической кнопки.

Пример установки для RouterOS 7.21+:

```routeros
/interface/veth/add name=FerrumProxyRoS address=192.168.255.14/30 gateway=192.168.255.13
/ip/address/add address=192.168.255.13/30 interface=FerrumProxyRoS
/ip/dns/forwarders/add name=FerrumProxyRoS dns-servers=192.168.255.14 verify-doh-cert=no
/routing/table/add name=FerrumProxyRoS fib comment="FerrumProxyRoS"
/ip/route/add dst-address=0.0.0.0/0 gateway=192.168.255.14 routing-table=FerrumProxyRoS comment="FerrumProxyRoS"
/ip/route/add dst-address=198.18.0.0/15 gateway=192.168.255.14 comment="FerrumProxyRoS"
/container/envs/add key=LINK list=FerrumProxyRoS value=""
/container/envs/add key=LOG_LEVEL list=FerrumProxyRoS value=error
/container/envs/add key=DNS_MODE list=FerrumProxyRoS value=fake-ip
/container/envs/add key=FAKE_IP_RANGE list=FerrumProxyRoS value=198.18.0.0/15
/container/envs/add key=MUX list=FerrumProxyRoS value=false
/container/envs/add key=MUX_CONCURRENCY list=FerrumProxyRoS value=8
/container/envs/add key=MUX_XUDPCONCURRENCY list=FerrumProxyRoS value=""
/container/envs/add key=MUX_XUDPPROXYUDP443 list=FerrumProxyRoS value=reject
/container/envs/add key=TPROXY list=FerrumProxyRoS value=true
/container/envs/add key=QUIC_DROP list=FerrumProxyRoS value=true
/file/add name=ferrum_configs type=directory
/container/mounts/add src=/ferrum_configs/ dst=/etc/xray/ list=ferrum_configs comment="FerrumProxyRoS"
/container/add remote-image=ghcr.io/medium1992/ferrum-proxy-ros:latest envlists=FerrumProxyRoS mountlists=ferrum_configs interface=FerrumProxyRoS root-dir=/Containers/FerrumProxyRoS start-on-boot=yes comment="FerrumProxyRoS"
```

После этого задайте свою прокси-ссылку в `LINK` и перезапустите контейнер.

## 📝 Заметки

- В Fake-IP режиме Xray DNS возвращает адреса из `FAKE_IP_RANGE`. Этот пул нужно маршрутизировать на IP контейнера, если хотите чтобы запросы к таким ресурсам уходили через прокси.
- Чтобы выключить Fake-IP ответы и возвращать IP-адреса ресурсов через DoH, задайте `DNS_MODE=real-ip`.
- Чтобы зафиксировать конкретное ядро ferrum вместо самого свежего, используйте тег версии, например `ghcr.io/medium1992/ferrum-proxy-ros:v0.29.0`.

## 📄 Лицензия

Файлы этого репозитория — под [лицензией MIT](./LICENSE). Ядро ferrum в образах проприетарное: оно распространяется с разрешения авторов, только в составе этих образов и без исходного кода. Подробнее в [LICENSE-FERRUM](./LICENSE-FERRUM).

## 💖 Поддержка проекта

Если проект сэкономил время на настройке MikroTik:

- **USDT (TRC20):** `TWDDYD1nk5JnG6FxvEu2fyFqMCY9PcdEsJ`
- **USDT (Polygon PoS):** `0xa4f2d9035e8bacf4cdff27904f03ecc5479f7e17`
