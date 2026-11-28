# k-link

[English](README.md) · **Español**

Pasarela de radio mediante un **adaptador Bluetooth de PTT con conector K**:
enlaza una radio portátil con AllStarLink, DVSwitch, EchoLink (SvxLink), APRS
y cualquier otra aplicación de audio, sin cables ni tarjeta de sonido entre el
equipo y la radio.

```
                                             ┌─ USRP/UDP ── AllStarLink / DVSwitch
radio ──conector K── adaptador BT ))) Bluetooth ((( k-link
                                             └─ tarjeta de sonido virtual ── SvxLink, Direwolf, ...
                                                (+ PTT/COS por puerto serie /dev/ttyKLINK0)
```

Todo se puede hacer desde una **página web** (estado, niveles, emparejamiento,
prueba, ajustes) o desde la línea de comandos.

Los kits de micrófono-altavoz inalámbrico (vendidos con la marca Abbree y
otras) traen dos piezas: el micrófono-altavoz y un pequeño adaptador que se
enchufa al conector K (tipo Kenwood) de la radio. k-link ocupa el lugar del
micrófono-altavoz.

Estado: funciona y está probado de punta a punta en Linux (USRP con
AllStarLink y Analog_Bridge de DVSwitch, tarjeta de sonido virtual, PTT/COS
por puerto serie con Direwolf). Windows, macOS y Android no están soportados.

**Hardware de referencia.** k-link se desarrolló y probó con el adaptador de
conector K que viene en el kit **micrófono-altavoz Bluetooth de Abbree**
(adaptador + micrófono-altavoz,
[Abbree Wireless Bluetooth Speaker Microphone](https://abbree.com/products/abbree-wireless-bluetooth-speaker-microphone)).
En Bluetooth aparece como `YHD_BTA512_vKSTK07` y su micrófono-altavoz como
`KST_vHMIC010`. Solo se usa el adaptador: el micrófono-altavoz queda apagado.
El adaptador no parece venderse por separado, pero hay un
[kit más pequeño y barato](https://www.aliexpress.com/item/1005006638451340.html)
(micrófono-altavoz compacto, sin IP67) con el mismo adaptador. Equipo de
prueba: TYT MD-380, Raspberry Pi 5, Raspberry Pi OS (Debian 12). Otros kits
con el mismo adaptador deberían comportarse igual; otros modelos pueden
necesitar pequeños cambios.

## Cómo funciona

Para el Bluetooth, el adaptador es un **teléfono** (HFP Audio Gateway + AVRCP)
y el micrófono-altavoz es su auricular. k-link hace de ese auricular:

| | comportamiento del adaptador | k-link |
|---|---|---|
| PTT | AVRCP passthrough, actúa al **soltar**: FF = transmitir, REWIND = dejar de transmitir | pulsa esas teclas a través de BlueZ |
| Audio TX | abre una llamada HFP (SCO, mSBC 16 kHz) mientras transmite | reproduce en ella el audio de la red |
| Audio RX | abre una llamada **solo mientras la radio da audio** | esa llamada es el COS/squelch; su audio va a la red |

Así no hace falta VOX ni detección de nivel de audio: el adaptador ya lo hace.

## Requisitos

- Linux con **BlueZ** y **PipeWire + WirePlumber** (lo normal en Raspberry Pi
  OS, Debian y Ubuntu actuales). Python 3.9 o superior, sin paquetes de Python.
- El adaptador, y la radio en el canal o grupo que se quiere enlazar.
- En un equipo sin pantalla, WirePlumber no debe esperar una sesión activa:

  ```
  # ~/.config/wireplumber/bluetooth.lua.d/51-headless.lua   (WirePlumber 0.4)
  bluez_monitor.properties["with-logind"] = false
  ```

## Nodo AllStarLink / EchoLink listo para usar (Docker)

Un nodo completo (AllStarLink 3 + EchoLink + Allmon3 + k-link + panel web)
para amd64 y arm64, configurado con las variables de un
`docker-compose.yml`: ver [docker/README.md](docker/README.md) (en inglés).

```sh
curl -fsSLO https://raw.githubusercontent.com/pyopower/k-link/main/docker/docker-compose.yml
nano docker-compose.yml && docker compose up -d
```

## Imagen de tarjeta SD lista (Raspberry Pi Zero 2 W)

El mismo nodo como imagen para grabar: se arranca, se abre
`http://k-link-node.local/` y se empareja el adaptador. También arranca en una
Pi 3/4/5 (64 bits). Se descarga desde
[Releases](https://github.com/pyopower/k-link/releases); ver
[sdimage/README.md](sdimage/README.md) (en inglés).

## Instalación

Debian / Raspberry Pi OS / Ubuntu (instala también BlueZ y PipeWire), con el
.deb de [Releases](https://github.com/pyopower/k-link/releases):

```sh
wget https://github.com/pyopower/k-link/releases/download/v0.3.0/k-link_0.3.0_all.deb
sudo apt install ./k-link_0.3.0_all.deb    # o generarlo con packaging/build-deb.sh
```

o en cualquier sistema con Python 3.9 o superior:

```sh
pipx install .       # desde una copia de este repositorio
```

Después:

```sh
k-link config        # crea ~/.config/k-link/k-link.ini
```

### Emparejar el adaptador (una sola vez)

```sh
k-link pair
```

Cambiar la clase del dispositivo Bluetooth requiere root: k-link usa
`sudo -n btmgmt` cuando puede; si no, permítalo una vez o ejecute antes
`sudo btmgmt class 4 4`.

**Apague** el micrófono-altavoz y ponga el adaptador en modo emparejamiento
(LED parpadeando rápido). El adaptador no se anuncia: busca a su
micrófono-altavoz, así que k-link se hace pasar por uno (clase de dispositivo
auricular) hasta que el adaptador se conecta. El adaptador YHD_BTA512 se
empareja solo por la clase; si otro modelo busca el nombre de su
micrófono-altavoz, agregue `--as-name <nombre>`. La MAC se guarda en la
configuración y desde entonces k-link se reconecta solo.

### Prueba

Ponga la radio en un canal de eco o loro (DMR: TG 9990) y ejecute:

```sh
k-link test
```

```
TX 4.2 s ...
listening up to 20 s for the echo ...
RX 4.6 s, 4.7 s after unkey; peak -4.1 dBFS, rms -16.3 dBFS -> k-link-test.wav
PASS
```

Comprueba el PTT, los dos sentidos del audio y la detección de RX, y avisa si
el nivel recibido es demasiado alto o bajo.

**Volumen de la radio**: la salida de audio del conector K es fuerte, así que
el volumen suele ir cerca del mínimo (en la MD-380, 2 o 3 pasos por encima).
Ajústelo hasta que `k-link test` dé un pico de -10 a -6 dBFS aproximadamente.

### Como servicio

```sh
systemctl --user enable --now k-link   # instalación .deb: la unidad ya viene incluida
k-link install-service           # instalación pipx: crea la unidad de usuario y la arranca
sudo loginctl enable-linger $USER   # arrancar al encender sin iniciar sesión
k-link status
```

## Interfaz web

`k-link run` (y el servicio) sirve una página en el puerto **8077**: estado en
vivo (reposo / TX / RX), medidores de nivel de TX y RX, registro de actividad,
botones para emparejar el adaptador, hacer la prueba de eco (y escuchar su
grabación) y transmitir pitidos de prueba, y los ajustes de abajo. Pide la
contraseña que escribió `k-link config` (con cualquier nombre de usuario); sin
contraseña solo escucha en localhost.

## Conexión

### Tarjeta de sonido virtual

Con `[soundcard] enabled = yes` aparecen dos dispositivos en el sistema:

- **k-link: to radio** (altavoz): lo que una aplicación reproduzca aquí se
  transmite. PTT por señal (VOX) con un poco de audio previo para no perder la
  primera sílaba; se suelta tras `vox_hang` segundos de silencio.
- **k-link: from radio** (micrófono): lo que recibe la radio. El adaptador
  solo envía audio mientras la radio recibe, así que el squelch/VOX propio de
  cada aplicación funciona bien.

Selecciónelos en SvxLink (EchoLink), Direwolf (APRS), Mumble, fldigi, ...

Las aplicaciones que usan ALSA directamente (Direwolf, SvxLink `alsa:`)
necesitan `pipewire-alsa`, y encuentran ambos sentidos como el dispositivo
ALSA **`klink`** (`ADEVICE klink` en Direwolf). El .deb lo instala; si no,
copie `packaging/alsa-k-link.conf` a `/etc/alsa/conf.d/60-k-link.conf`.
No cambia el dispositivo de sonido por defecto del sistema.

Los modos de datos (APRS, packet) solo funcionan en un canal FM analógico: un
códec de voz digital (DMR AMBE, ...) destruye los tonos.

### PTT/COS por puerto serie

En lugar de VOX, una aplicación puede manejar la radio por un puerto serie
virtual, como una interfaz de radio clásica: `/dev/ttyKLINK0`.

- **PTT**: la aplicación activa **RTS** (o DTR, `serial_ptt_pin`); la radio
  transmite lo que suena en "k-link: to radio" hasta que lo desactiva.
- **COS / squelch**: **CTS** y **DCD** están activos mientras la radio recibe.
  **DSR** está siempre activo ("dispositivo presente").

El puerto es un dispositivo de caracteres real hecho con CUSE (incluido en el
kernel Linux estándar), así que funciona con cualquier programa con PTT por
puerto serie: SvxLink (`PTT_TYPE=SerialPin`, `SQL_DET=SERIAL`), Direwolf
(`PTT /dev/ttyKLINK0 RTS`), fldigi, ... Permítalo una vez y luego elija "PTT
por puerto serie" en la interfaz web (o ponga `control = serial`):

```sh
k-link setup-serial      # pide sudo
```

Esto crea el grupo `klink` (con permiso para crear dispositivos CUSE: solo
k-link debería necesitarlo), le agrega a usted a ese grupo y a `dialout`, e
instala una regla udev para que el puerto pertenezca al grupo `dialout`. Los
pulsos de PTT muy cortos (< 0,1 s, por ejemplo al abrir el puerto una
aplicación) se ignoran, y la radio deja de transmitir cuando la aplicación
cierra el puerto.

### USRP

k-link escucha en `listen_port` el audio a transmitir y envía lo que recibe la
radio a `remote_host:remote_port`.

**AllStarLink** — un nodo privado con un canal USRP; luego se enlaza a su
nodo (`*3<nodo>`):

```ini
; rpt.conf
[nodes]
1922 = radio@127.0.0.1/1922,NONE

[1922](node-main)
rxchannel = USRP/<equipo de k-link>:34001:32002
```

```ini
; k-link.ini
[usrp]
listen_port = 34001
remote_host = <equipo de asterisk>
remote_port = 32002
```

Si su rpt.conf tiene un `[schedule]` que ejecuta una macro de enlace cada
minuto (algunas imágenes lo traen), dele al nodo de k-link un programador
vacío para que no se enlace solo: `scheduler = sched-klink` más una sección
`[sched-klink]` vacía.

**Analog_Bridge de DVSwitch** — apunte su sección `[USRP]` a k-link de la
misma forma.

**Par de prueba** — `python3 -m klink.usrp_peer --send voz.wav --record vuelta.wav`
hace el papel de ASL: envía un WAV y graba lo que vuelve.

## Configuración

```ini
[bluetooth]
mac = AA:BB:CC:DD:EE:FF

[usrp]
listen_host = 0.0.0.0
listen_port = 34001
remote_host = 127.0.0.1
remote_port = 32001
talkgroup = 0

[ptt]
tx_timeout = 180          ; límite máximo de una transmisión
net_hang = 0.5            ; dejar de transmitir tras este silencio de la red
rx_ignore_after_tx = 2.0  ; el adaptador abre una llamada de ~1 s al soltar

[soundcard]
enabled = no
vox_threshold_db = -45    ; nivel que activa la transmisión
vox_hang = 1.0            ; silencio que la suelta
vox_preroll = 0.3         ; audio guardado de antes de activarse el VOX
control = vox             ; vox, o serial: PTT/COS por /dev/ttyKLINK0
serial_device = ttyKLINK0
serial_ptt_pin = rts      ; rts o dtr
serial_cos_pins = cts,dcd ; líneas activas mientras la radio recibe

[web]
enabled = yes
port = 8077
password = <aleatoria>
```

Semidúplex: mientras la radio recibe, el audio de la red se descarta.

## Solución de problemas

- **Audio de RX entrecortado o robótico**: alcance del Bluetooth. Mantenga el
  adaptador cerca del equipo; la Raspberry Pi comparte un solo chip para Wi-Fi
  y Bluetooth (en la Pi 3B y la Zero 2 W, mejor usar cable de red). Con ~6 %
  de tramas mSBC dañadas la voz se corta; junto a la Pi fue 0,6 %.
- **Radio trabada en TX**: k-link siempre suelta FF/REWIND con otra tecla (si
  no, BlueZ sigue repitiendo la pulsación) y desconecta el adaptador si no
  puede dejar de transmitir; desconectar siempre corta la transmisión.
- **Sin nodos de audio** (`k-link status` no muestra llamada al transmitir):
  compruebe que PipeWire maneja el Bluetooth (`wpctl status` lista el
  adaptador) y el ajuste de WirePlumber sin pantalla de más arriba.
- **Por qué k-link reconecta el audio del adaptador**: en el rol Hands-Free,
  PipeWire presenta el adaptador como una llamada telefónica cuyo audio sigue
  al altavoz y micrófono por defecto (la radio sonaría por los altavoces del
  equipo y su micrófono transmitiría). k-link dirige esos flujos a un nodo
  silencioso interno (que además da el reloj de audio) y corta cualquier otro
  enlace.

## Licencia

Apache-2.0
