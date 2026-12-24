[English](/README.md) | [Russian](/README_RU.md) | [Telegram](https://t.me/+96HVPF3Ww6o3YTNi)

# ferrum-proxy-ros

> Multi-arch Docker container for **MikroTik RouterOS** running the client build of **ferrum**, a closed-source core compatible with Xray-core configurations. It accepts a proxy link through ENV, generates modular Xray JSON config, and can work as a Fake-IP DNS server for RouterOS routing scenarios.

[![Docker Pulls](https://img.shields.io/docker/pulls/medium1992/ferrum-proxy-ros?logo=docker&label=docker%20pulls)](https://hub.docker.com/r/medium1992/ferrum-proxy-ros)
[![Docker Image Size](https://img.shields.io/docker/image-size/medium1992/ferrum-proxy-ros/latest?logo=docker&label=image%20size)](https://hub.docker.com/r/medium1992/ferrum-proxy-ros)
[![License](https://img.shields.io/github/license/Medium1992/ferrum-proxy-ros)](./LICENSE)
![Platforms](https://img.shields.io/badge/arch-amd64%20%7C%20arm64%20%7C%20armv7%20%7C%20armv5-blue)
[![Telegram](https://img.shields.io/badge/Telegram-group-blue?logo=telegram)](https://t.me/+96HVPF3Ww6o3YTNi)

## ✨ Features

- **Multi-arch image**: `amd64`, `arm64`, `arm/v7`, `arm/v5`.
- **ferrum client core**: a client-only build of ferrum for all four architectures, downloaded at image build time from a private release. `latest` follows the newest ferrum release.
- **Proxy link parser** via `LINK`: `vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://` / `hysteria2://`, `wireguard://` / `wg://`.
- **Modern Xray transports** including TCP, WS, HTTPUpgrade, gRPC, XHTTP, HTTP/2, KCP, QUIC and HTTP/3 where supported by the link.
- **Fake-IP DNS mode** by default: for every DNS request the container returns an address from the Fake-IP pool. That pool can then be routed back to the container so access to the requested resource goes through the proxy.
- **Real-IP DNS mode** via `DNS_MODE=real-ip`: disables Fake-IP answers and uses parallel DoH queries to Google, Cloudflare and Quad9.
- **Modular config**: generated JSON fragments live in `/etc/xray/`, and you can mount extra JSON files there.
- **RouterOS-friendly network rules**: NFTables on `amd64`/`arm64` where available, legacy iptables fallback for older platforms.

> Tested primarily with RouterOS 7.21+. Requires the `container` package and `device-mode container=yes`.

## 🐳 Image Tags

| Tag | Purpose |
|---|---|
| `latest` | Newest ferrum release. |
| `vX.Y.Z` | A specific ferrum release. |

Images are published to:

- `ghcr.io/medium1992/ferrum-proxy-ros`
- `medium1992/ferrum-proxy-ros`

## ⚙️ How It Works

At startup the entrypoint creates these config fragments:

| File | Purpose |
|---|---|
| `/etc/xray/20_log.json` | Xray logs. |
| `/etc/xray/21_dns.json` | Fake-IP or real-IP DNS. |
| `/etc/xray/22_routing.json` | DNS, Fake-IP and QUIC routing rules. |
| `/etc/xray/23_inbounds.json` | Mixed, transparent and DNS inbounds. |
| `/etc/xray/24_outbounds.json` | DNS, direct and block outbounds. |
| `/etc/xray/25_outbound.json` | Proxy outbound generated from `LINK`. |

Xray is started with `/etc/xray/` as a multi-file config directory, so additional mounted JSON files can extend or override the generated setup according to Xray's multi-file config rules.

## 🔧 Environment Variables

| ENV | Default | Description |
|---|---|---|
| `LINK` | empty | Proxy URL. Supported schemes: `vless`, `vmess`, `trojan`, `ss`, `hy2`/`hysteria2`, `wireguard`/`wg`. When empty, traffic goes out directly; an unrecognized link blocks traffic instead. |
| `LOG_LEVEL` | `error` | Xray log level. [Docs](https://xtls.github.io/en/config/log.html#logobject). |
| `LOG_ACCESS` | empty | Access log path. Empty means Xray default. |
| `LOG_ERROR` | empty | Error log path. Empty means Xray default. |
| `LOG_DNS` | `false` | Enables DNS query logging in Xray DNS config. [Docs](https://xtls.github.io/en/config/dns.html#dnsobject). |
| `LOG_MASK` | empty | Xray log masking mode, if supported by the current core. |
| `DNS_MODE` | `fake-ip` | `fake-ip` returns addresses from the Fake-IP pool. Any other value disables Fake-IP and returns resource IP addresses from DoH. |
| `FAKE_IP_RANGE` | `198.18.0.0/15` | Fake-IP pool range. [Docs](https://xtls.github.io/en/config/fakedns.html). |
| `DNS_DIRECT` | `true` | Sends the container's own DoH queries out directly, bypassing the proxy. Set to `false` to resolve through the tunnel instead; the proxy's own address is then resolved by the system resolver, since resolving it through the tunnel would require the tunnel. |
| `MUX` | `false` | Enables Mux.Cool for VLESS and VMess links: the core's `settings.multiplex`, which replaced the outbound's `mux`. Ignored for other protocols. |
| `MUX_CONCURRENCY` | `8` | Most TCP streams in one multiplexed connection (`settings.multiplex.maxInnerConns`, formerly `concurrency`). |
| `MUX_XUDPCONCURRENCY` | `MUX_CONCURRENCY` | Most UDP (XUDP) flows in one multiplexed connection (`settings.multiplex.xudpMaxInnerConns`, formerly `xudpConcurrency`). |
| `MUX_XUDPPROXYUDP443` | `reject` | UDP/443 handling under multiplex (`settings.multiplex.xudpProxyUDP443`). |
| `TPROXY` | `true` | With NFTables: `true` uses Redirect TCP + TProxy UDP, `false` uses Redirect TCP + TUN UDP. |
| `QUIC_DROP` | `false` | `true` adds an Xray routing rule that blocks UDP/443. |
| `HY2_HOP_INTERVAL` | `30` | Seconds between remote port changes when a Hysteria2 link asks for port hopping (`mport` or a port range). Must be at least 5. |

## 🛠 RouterOS Install

First, make sure the `container` package is installed and container support is enabled:

```routeros
/system/device-mode/print
/system/device-mode/update mode=advanced container=yes
```

You have about 5 minutes to confirm the change by power-cycling the device or pressing a physical button.

Example install for RouterOS 7.21+:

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

Then put your proxy URL into `LINK` and restart the container.

## 📝 Notes

- In Fake-IP mode, Xray DNS returns addresses from `FAKE_IP_RANGE`. Route this pool to the container when you want requests to those resources to go through the proxy.
- To disable Fake-IP answers and return resource IP addresses from DoH, set `DNS_MODE=real-ip`.
- To pin a particular ferrum core rather than follow the newest one, use its version tag, for example `ghcr.io/medium1992/ferrum-proxy-ros:v0.29.0`.

## 📄 License

The files of this repository are under the [MIT license](./LICENSE). The ferrum core in the images is proprietary: it is redistributed with its authors' permission, only as part of these images, and without source code. See [LICENSE-FERRUM](./LICENSE-FERRUM).

## 💖 Support

If this project saved you time configuring MikroTik:

- **USDT (TRC20):** `TWDDYD1nk5JnG6FxvEu2fyFqMCY9PcdEsJ`
- **USDT (Polygon PoS):** `0xa4f2d9035e8bacf4cdff27904f03ecc5479f7e17`
