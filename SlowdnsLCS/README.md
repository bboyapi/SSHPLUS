# SlowDNS LCS

Servidor SlowDNS propio para SSHPlus (Menú Conexiones → 08).
Es **dnstt oficial v1.20260501.0** (código abierto, dominio público CC0) con
ajustes de velocidad **solo del lado del servidor**, así que funciona con
cualquier app que tenga SlowDNS normal (NS + Pubkey): PDTunnel/DTunnel,
HTTP Custom (modo SlowDNS común), HTTP Injector, NetMod, etc.

## Qué cambia frente al SlowDNS viejo del repo

| | Viejo (`Slowdns/dns-server`) | LCS |
|---|---|---|
| dnstt | 2021, Go 1.16 | v1.20260501.0, Go 1.24 |
| Se cuelga con tráfico pesado ("anda pero no responde") | sí | arreglado (cambio oficial de 2026) |
| Puerto | redirección NAT 53 → 5300 | escucha directo en 53 con NOTRACK |
| Firewall | `iptables -F` (borraba todas las reglas) | solo agrega y quita sus propias reglas |
| Arranque | screen + rc.local | servicio systemd, se reinicia solo |
| KCP | normal | modo rápido (intervalo 20 ms, reenvío rápido) |
| Buffer UDP | por defecto del sistema | 8 MB |

Prueba en red simulada (40 ms de demora, 1% de pérdida, mismo cliente dnstt):
viejo ~1.2 Mbit/s · dnstt oficial ~2.1 Mbit/s · **LCS ~3.2 Mbit/s**.

## Archivos

- `dnstt-lcs-amd64`, `dnstt-lcs-arm64`: binarios del servidor.
- `lcs.patch`: los cambios sobre dnstt oficial.
- `COPYING-dnstt`: licencia de dnstt (CC0).

Opciones nuevas del binario (además de las de dnstt):
- `-fast=true|false`: modo rápido de KCP (por defecto true).
- `-sockbuf N`: buffer del socket UDP en bytes (por defecto 8 MB).
- Varios NS a la vez: el dominio puede ser una lista separada por comas
  (`ns1.lcsvps.online,ns1.otro.com`). Todos usan la misma Pubkey.

HTTP Custom: usar **Tipo TXT**. En "Automático" usa los tipos propios del HC
(ST, FT, RX...) que solo entiende el servidor HC-only.

## Recompilar (si querés generar los binarios vos mismo)

En un VPS con Go 1.24 o más nuevo:

```bash
git clone https://www.bamsoftware.com/git/dnstt.git && cd dnstt
git checkout v1.20260501.0 2>/dev/null || true
git apply /ruta/a/lcs.patch
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags "-s -w -buildid=" -o dnstt-lcs-amd64 ./dnstt-server
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -ldflags "-s -w -buildid=" -o dnstt-lcs-arm64 ./dnstt-server
sha256sum dnstt-lcs-*
```

Si cambiás los binarios, actualizá los sha256 al principio de `Modulos/slowlcs`.
