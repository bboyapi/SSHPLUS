# SSHPLUS (bboyapi)

Gestor de usuarios SSH / VPN para VPS Ubuntu/Debian (menu en consola).
Versión revisada y corregida de SSHPlus, alojada en `bboyapi/SSHPLUS`.

## Instalación

Como **root** en el VPS:

```bash
wget -O Plus https://raw.githubusercontent.com/bboyapi/SSHPLUS/main/Plus && chmod +x Plus && ./Plus
```

Después, el comando principal es `menu`.

> El repositorio debe ser **público**, porque el instalador descarga cada módulo
> desde `raw.githubusercontent.com/bboyapi/SSHPLUS/main/...`.
> Si cambias el nombre del usuario o del repo, reemplaza `bboyapi/SSHPLUS` en todos los archivos:
> `grep -rl "bboyapi/SSHPLUS" . | xargs sed -i 's#bboyapi/SSHPLUS#TUUSUARIO/TUREPO#g'`

## Cambios de esta versión

**Nuevo**
- Menú opción **22 – USUARIO TOKEN** (`Modulos/TOKEN`): crea usuarios token con cliente, días y límite.
- Menú opción **23 – CHECKUSER**: instala el CheckUser de DTunnel (apps tipo DTunnel muestran
  vencimiento, límite y conexiones). Elige puerto (2052 por defecto), HTTPS opcional con dominio
  DTunnel, ver/borrar dispositivos y desinstalar. Binarios amd64/arm64 en `Install/checkuser/`,
  compilados del código en `checkuser-src/` (CheckUser-Go 0.1.12, MIT) con validación del nombre
  de usuario para que no se puedan inyectar argumentos por la URL.
- **USUARIO Normal (opción 1)**: ahora pide la contraseña; con Enter se genera una automática.
- **Versión 57**: se quitaron AGREGAR/QUITAR HOST (solo servían para Squid) y se renumeró el Menú 2
  (21-32). ACTUALIZAR SCRIPT pasa a ser la 28, VIGIA la 31 y VOLVER la 32.
- **Versión 56**: VIGIA anti-abuso en el Menú 2 (opción 33): conexiones y escaneos por usuario,
  checkers de correo, bloqueo de usuarios/puertos, límite de tráfico diario y monitor automático.
- **Versión 55**: backup seguro (`Modulos/sshbackup`). BACKUP USER, el backup a Telegram y el
  bot guardan y restauran solo los usuarios de clientes (nombre, contraseña, vencimiento, límite,
  contraseñas guardadas, tokens). Nunca tocan root ni los usuarios del sistema, así que se puede
  restaurar en otro VPS. Los backups viejos también se pueden restaurar (solo se importan los clientes).
  Se quitó MONITOR USER (no funcionaba); la opción 16 ahora es PRUEBA POR HORAS.
- **Versión 54**:
  - Suspender/reactivar usuario (19), crear usuarios en lote (22), prueba por horas que se borra sola (24).
  - Aviso en el menú de usuarios que vencen en los próximos 3 días.
  - Menú 2: backup automático diario a Telegram (27) y BBR + Fail2ban (32).
  - MENU UDP (udp-custom) y WS-EPRO instalados desde `Install/udp` e `Install/wsepro` de este repo
    (solo x86_64). Son binarios de la comunidad (ePro), sin código fuente; se revisaron sin encontrar
    minería ni conexiones a servidores externos.
  - Proxys Socks SSH / Websocket / Socks OpenVPN reescritos en Python 3 (antes no arrancaban en
    Ubuntu 20+, y el Websocket ignoraba el puerto elegido). Cambiar el banner ya no borra la clave.
  - Menú Token unificado (opción 13). Quitados: Limpiar RAM, Squid y SlowDNS JoaquinH2 (el script
    original ya no existe).

**Seguridad**
- Se quitó el rastreador `iplogger.org` que se ejecutaba al instalar.
- Se eliminaron scripts cifrados no verificables (`u.sh`, `unistal`, `install_SO.sh`), bots de Telegram
  con tokens ajenos incrustados (`Sistema/script/*`) y un binario sin uso (`Sistema/criarusuario`).
- Se eliminaron las descargas desde Dropbox (badvpn y `botteste.sh`); badvpn ahora sale de `Install/`.
  La opción 27 del menú (reinstalar SO) quedó deshabilitada porque su código no era verificable.
- Dominios muertos (`sshplus.xyz`, `ssh-plus.tk`) reemplazados por archivos del propio repo.
- El instalador ya no borra el historial de bash ni todo el crontab de root (`crontab -r`).
- Sin minería: se revisaron scripts y binarios (xmrig, stratum, monero, etc.) — 0 coincidencias.

**Errores corregidos**
- `senharoot.sh` sobrescribía **todo** `/etc/ssh/sshd_config` (usaba `>` en vez de `>>`).
- `remover`: `deluser --force` fallaba en silencio y el usuario no se borraba → `userdel --force`.
- `pkill -f usuario` podía matar procesos ajenos (p. ej. `sshd`) → `pkill -u usuario`.
- `criarusuario` / `HWID`: `useradd` corría en segundo plano (condición de carrera) y la contraseña se
  cifraba con DES (solo valían los primeros 8 caracteres) → `useradd` + `chpasswd`.
- `criarteste`: cambiaba la zona horaria del VPS a México, error de variable (`$file_passw`),
  búsqueda de usuario por prefijo y no guardaba el límite en `usuarios.db`.
- `conexao`: `rm -rf /root/*` antes de descargar `ubuntu22.sh` → borra solo ese archivo.
- `limiter`: el cálculo de conexiones OpenVPN a cortar era negativo y escribía basura en telnet.
- `uexpired`: contador de vencidos roto.
- `v2raymanager`, `v2ray`, `bot`, `monitor`: errores de comparación, `break` fuera de bucle,
  variable `done` (palabra reservada).
- Lista de paquetes del instalador actualizada (sin `python`/`python-pip`/`netstat` inexistentes).

**Optimización**
- `menu`: ya no espera 1 s con `vmstat` ni lanza `top` en cada refresco.
- `limiter`: lee `usuarios.db` y `ps` una vez por ciclo en lugar de una vez por usuario.
- `uexpired`: lee `/etc/shadow` una sola vez en lugar de llamar `chage` por usuario.

## Notas

- Para recompilar CheckUser: `cd checkuser-src && CGO_ENABLED=0 go build -ldflags="-s -w" -o checkuser ./src`.
- `Install/key` y `Slowdns/server.key` son claves privadas **compartidas** con todas las copias públicas
  de SSHPlus. Si cambias la de SlowDNS, tendrás que actualizar la clave pública en tus apps.
- El archivo `admrufu-install.sh` es el instalador de ADMRufu (otro proyecto); no lo usa SSHPlus.
- Algunos módulos opcionales siguen descargando instaladores de terceros (DNS-AGN, SLDNS, ADMRufu,
  multi-v2ray, etc.).

Licencia: GPLv3 (ver `LICENSE`).
