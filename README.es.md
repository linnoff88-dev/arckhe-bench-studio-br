<div align="center">

# Bench Studio

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

### Deja de alquilar la capa. Haz tuya la capa creativa.

Un estudio creativo local primero para imÃ¡genes, videos, sitios web, PDF diseÃ±ados y flujos de trabajo con agentes de IA.

[![MIT License](https://img.shields.io/badge/license-MIT-6D7CFF.svg)](LICENSE)
![Node 22.5+](https://img.shields.io/badge/node-22.5%2B-171A21.svg)
![73 model routes](https://img.shields.io/badge/model_routes-73-6D7CFF.svg)
![5 providers](https://img.shields.io/badge/providers-5-6D7CFF.svg)
![MCP ready](https://img.shields.io/badge/MCP-ready-171A21.svg)

**Este README instala, ejecuta y mantiene el estudio.** QuÃ© es y por quÃ©
funciona asÃ­ se explica en **[docs/ABOUT.md](docs/ABOUT.md)**; los detalles
internos estÃ¡n en **[docs/COMO-FUNCIONA.md](docs/COMO-FUNCIONA.md)**.

**[InstalaciÃ³n local](#install-a--local-machine)** Â· **[InstalaciÃ³n en VPS](#install-b--vps-reachable-from-outside)** Â· **[Mantenerlo en ejecuciÃ³n](#keep-it-running-systemd)** Â· **[Actualizar](#updating-an-existing-install)** Â· **[Claves de API](#api-keys-what-is-required-and-how-to-change-them)** Â· **[ContraseÃ±as](#passwords)** Â· **[Modos](#creation-modes-and-their-sub-controls)** Â· **[Mantenimiento](#maintenance)** Â· **[Acceso remoto](#remote-access-reference-remotesh)** Â· **[Seguridad](#security-and-privacy)**

</div>

## ðŸ“– GuÃ­a de uso

GuÃ­a completa en portuguÃ©s (landing + paso a paso): **https://linnoff88-dev.github.io/

![Bench Studio model catalog](docs/bench-studio-models.png)

Bench Studio reÃºne **73 rutas seleccionadas de imÃ¡genes y video en 5 proveedores**, refinamiento de prompts,
controles segÃºn capacidades, custodia local de archivos y un registro transparente de costos
en una sola interfaz. El mismo sistema estÃ¡ disponible para Claude, Codex, Cursor
y otros clientes compatibles mediante MCP.

Tus claves permanecen en el servidor de tu mÃ¡quina. Puedes editar tus prompts antes
de gastar. Tus resultados se guardan tambiÃ©n localmente. Tus costos se registran en
unidades reales, en lugar de desaparecer en crÃ©ditos misteriosos.

> [!NOTE]
> Esta es la distribuciÃ³n pÃºblica saneada. No incluye historial de generaciÃ³n,
> archivos subidos, base de datos privada, rutas personales, credenciales ni
> artefactos de compilaciÃ³n locales. Tu archivo comienza vacÃ­o.

## Los cinco verbos

Todo lo que normalmente necesitas es un script en la raÃ­z. Sin banderas que memorizar ni
secuencias que debas ejecutar correctamente.

| Verbo | QuÃ© hace |
| --- | --- |
| `./instalar.sh` (o `./install.sh`) | Primera instalaciÃ³n: comprueba Node, instala dependencias, crea `.env` y ejecuta el doctor. Se detiene si falta algÃºn requisito. |
| `./atualizar.sh` | Todo lo que implica una actualizaciÃ³n: descarga, instala, recompila, verifica y reinicia. Un solo comando. |
| `./start.sh` / `./start.sh --mobile` | Lo inicia en segundo plano y confirma que realmente estÃ© activo; tambiÃ©n inicia la interfaz para telÃ©fono si lo pides. |
| `./stop.sh` | Detiene las interfaces y el servidor **de este proyecto**, y nada mÃ¡s en la mÃ¡quina. |
| `./resolver.sh` | *Â«No funciona, Â¿y ahora quÃ©?Â»* Comprueba quÃ© falla realmente, en el orden en que suele fallar, y corrige lo que es seguro corregir. `--so-ver` solo informa. |

AdemÃ¡s, `./mobile.sh [subir|parar|status]` cuando solo importa la interfaz para
telÃ©fono: es un proceso independiente de la interfaz de escritorio y se puede
gestionar por separado.

**Por quÃ© `./atualizar.sh` y no simplemente `npm run update`.** La lÃ³gica de
actualizaciÃ³n que se ejecuta es la copia **en disco**, es decir, la anterior.
Una mejora al actualizador solo entra en efecto la *prÃ³xima* vez que actualizas.
AsÃ­ fue como una vez un VPS actualizÃ³ sus archivos y no se reiniciÃ³: la versiÃ³n
instalada allÃ­ todavÃ­a no sabÃ­a cÃ³mo hacerlo. `./atualizar.sh` invierte el orden:
primero descarga y despuÃ©s ejecuta la lÃ³gica reciÃ©n obtenida, asÃ­ que una pasada
siempre basta.

### Primera actualizaciÃ³n de una instalaciÃ³n anterior

Cualquier instalaciÃ³n anterior a la 1.13.7 se encuentra con esto una sola vez.
El actualizador de esa mÃ¡quina todavÃ­a no reinicia y, normalmente, la mÃ¡quina ya
modificÃ³ o ensuciÃ³ algÃºn archivo al ejecutarse. Desde la carpeta del proyecto:

```bash
git checkout -- stop.sh package-lock.json server/providers/kie.models.json
rm -f nohup.out
./atualizar.sh
./stop.sh && ./start.sh --mobile     # solo hace falta la primera vez
```

A partir de entonces, actualizar esa mÃ¡quina es solo `./atualizar.sh`.

Si se niega y menciona archivos que no reconoces, ese es justamente el objetivo:
no sobrescribirÃ¡ tu trabajo. DescÃ¡rtalos (`git checkout -- <file>`) si no los
modificaste intencionalmente, o usa `git stash` si sÃ­ lo hiciste.

## InstalaciÃ³n rÃ¡pida

Seis scripts en la raÃ­z cubren todo el ciclo de una instalaciÃ³n. EjecÃºtalos en
este orden; cada uno se detiene ante un problema, en vez de dejarte con una interfaz
que se abre pero no responde a nada.

```bash
# 1. obtener el cÃ³digo
git clone https://github.com/linnoff88-dev/bench-studio-br.git
cd bench-studio-br

# 2. instalar â€” comprueba Node, instala dependencias, crea .env y ejecuta el doctor
./instalar.sh

# 3. iniciar â€” en segundo plano y confirma que los puertos realmente respondan
./start.sh --mobile        # sin --mobile, solo la interfaz de escritorio

# 4. a partir de aquÃ­, actualizar requiere un solo comando
./atualizar.sh

# cuando algo parezca estar mal
./resolver.sh              # diagnostica y corrige lo que es seguro corregir
./resolver.sh --so-ver     # solo diagnostica, no modifica nada

# detenerlo o gestionar solo la interfaz para telÃ©fono
./stop.sh
./mobile.sh [subir|parar|status]
```

QuÃ© garantiza cada uno:

- **`./instalar.sh`** se niega a continuar con Node anterior a 22.5 â€”cuando el
  servidor no puede iniciarseâ€” e indica exactamente cÃ³mo actualizar.
- **`./start.sh`** escribe en `~/bench.log` (`BENCH_LOG` lo sobrescribe), espera
  al puerto y muestra `/api/health`. `authRequired` significa que el servidor
  **estÃ¡ funcionando** y pide la contraseÃ±a que configuraste.
- **`./atualizar.sh`** descarga, instala, recompila, verifica y reinicia. Descarga
  *antes* de ejecutar la lÃ³gica de actualizaciÃ³n, a propÃ³sito; consulta
  [Los cinco verbos](#los-cinco-verbos).
- **`./resolver.sh`** comprueba las cosas en el orden en que realmente fallan y
  se detiene en Node si ese es el problema, porque nada mÃ¡s importa hasta que se
  solucione. Nunca abre un puerto del firewall por ti: la exposiciÃ³n es decisiÃ³n tuya.
- **`./stop.sh`** solo afecta los procesos iniciados desde *esta* carpeta.
- **`./mobile.sh`** existe porque la interfaz para telÃ©fono es un proceso separado. Se
  niega a iniciarse mientras la API no estÃ© activa, en vez de abrir una pantalla
  sin nada con quÃ© comunicarse.

Los nombres en inglÃ©s tambiÃ©n funcionan â€”`install.sh`, `npm run update`, `npm run doctor`
ejecutan el mismo cÃ³digo por debajoâ€”, pero los scripts de arriba son el procedimiento documentado.

Publicar en la red requiere dos pasos mÃ¡s, en este orden; consulta
[InstalaciÃ³n B](#install-b--vps-reachable-from-outside):

```bash
npm run set-password        # la contraseÃ±a va ANTES de abrir el puerto
./scripts/remote.sh open
```

---

## Antes de empezar: quÃ© necesitas

- **Node.js 22.5+** (se recomienda 24; el estudio usa `node:sqlite`) y npm.
  No se requiere nada mÃ¡s para iniciarlo. Comprueba `node -v` **antes** de instalar:
  una instalaciÃ³n nueva de Ubuntu suele incluir Node 20, y con la versiÃ³n 20 el
  servidor no puede iniciarse (consulta [Cuando la interfaz se abre, pero no carga nada](#when-the-interface-opens-but-nothing-loads)).
  Para pasar el sistema a Node 24 sin mantener varias versiones instaladas a la vez:

  ```bash
  curl -fsSL https://deb.nodesource.com/setup_24.x | sudo bash -
  sudo apt install -y nodejs
  node -v && npm -v
  ```

  Eso reemplaza el Node del sistema. Para mantener varias versiones instaladas a la
  vez, usa nvm: `nvm install 24 && nvm use 24`. En ambos casos, si instalaste
  `node_modules` con la versiÃ³n anterior, vuelve a instalarlo: `rm -rf node_modules && npm install`.
- **Un proveedor para generar contenido.** Todos son opcionales y funcionan
  independientemente: si falta una clave, esos modelos quedan marcados como no
  disponibles con el motivo y la soluciÃ³n, y el estudio sigue iniciando.

| Proveedor | Modelos | Costo | QuÃ© necesitas |
|---|---|---|---|
| [fal.ai](https://fal.ai/dashboard/keys) | 37 | dÃ³lares, precios en tiempo real | `FAL_KEY` |
| [Kling](https://klingai.com) | 26 | crÃ©ditos del plan | `npm i -g @klingai/cli-global && kling login` |
| [Agnes AI](https://apihub.agnes-ai.com) | 4 | cero | `AGNES_API_KEY` |
| [kie.ai](https://kie.ai/api-key) | 4 | crÃ©ditos | `KIE_API_KEY` |
| [ARCKHÉimg](https://github.com/linnoff88-dev/ARCKHÉimg) | 2 | cero (tu GPU) | un servidor local en ejecuciÃ³n |

Opcional, pero vale la pena: una clave de [Google AI Studio](https://aistudio.google.com/apikey)
o [OpenRouter](https://openrouter.ai/keys) para refinar prompts (sin una,
el prompt se envÃ­a tal cual y Agnes rechaza todo lo que no estÃ© en inglÃ©s);
Google Chrome para imprimir PDF; una sesiÃ³n iniciada en Codex o Claude Code para
crear sitios web y documentos con agentes.

**Luego elige tu camino. Son independientes a propÃ³sito: sigue uno, de principio a fin.**

| Tu situaciÃ³n | Ve a |
|---|---|
| Se ejecuta en la mÃ¡quina que tienes delante | [InstalaciÃ³n A â€” mÃ¡quina local](#install-a--local-machine) |
| Se ejecuta en un VPS o una mÃ¡quina a la que accedes por la red | [InstalaciÃ³n B â€” VPS, accesible desde fuera](#install-b--vps-reachable-from-outside) |
| Funciona y quieres que sobreviva a los reinicios | [Mantenerlo en ejecuciÃ³n](#keep-it-running-systemd) |
| Funciona y quieres actualizarlo | [Actualizar una instalaciÃ³n existente](#updating-an-existing-install) |

---

## InstalaciÃ³n A â€” mÃ¡quina local

Para tu propia laptop o computadora de escritorio. No se publica nada en la red:
ambos puertos responden solo en `127.0.0.1`.

```bash
# 0. requisitos, ANTES que nada â€” Node 22.5+ es obligatorio
node -v

# 1. cÃ³digo y dependencias (el clon NO incluye node_modules)
git clone https://github.com/linnoff88-dev/bench-studio-br.git
cd bench-studio-br
npm install
npm run doctor          # Node, npm, git, dependencias, .env, puertos, repo â€” todo de una vez

# 2. archivo de credenciales (.env estÃ¡ en gitignore, asÃ­ que el clon no lo incluye)
cp .env.example .env
#    completa lo que tengas â€” o dÃ©jalo vacÃ­o y usa despuÃ©s la pantalla Config

# 3. iniciar
npm run dev
```

Abre **[http://localhost:5200](http://localhost:5200)**. No hay contraseÃ±a:
hablar con tu propia mÃ¡quina no deberÃ­a requerir una.

| Servicio | DirecciÃ³n |
| --- | --- |
| Studio | `http://localhost:5200` |
| API local | `http://localhost:8787` |
| Resumen de salud y capacidades | `http://localhost:8787/api/health` |

Â¿Te falta una clave? El botÃ³n **Config** (arriba a la derecha) muestra todos los
ajustes â€”presentes o faltantes, el origen del valor y sus Ãºltimos 4 caracteresâ€”,
prueba cada proveedor y escribe `.env` por ti. Consulta [Claves de API](#api-keys-what-is-required-and-how-to-change-them).

Si un puerto estÃ¡ ocupado, el estudio **falla y lo indica** en vez de cambiar
silenciosamente al siguiente: una segunda interfaz que ningÃºn firewall permite
es peor que un error claro:

```bash
PORT=8790 BENCH_API_PORT=8790 BENCH_WEB_PORT=5201 npm run dev
```

Eso es toda la instalaciÃ³n local. Las secciones de abajo son para el caso de red
y no aplican a tu caso.

---

## InstalaciÃ³n B â€” VPS, accesible desde fuera

Los mismos primeros pasos, mÃ¡s tres que solo importan cuando alguien mÃ¡s puede
acceder al puerto. Sigue los pasos en orden; ninguno es opcional.

```bash
# 0. PRIMERO NODE. Una instalaciÃ³n nueva de Ubuntu incluye Node 20 y el servidor no puede iniciarse con esa versiÃ³n.
node -v                                   # se requiere 22.5+; se recomienda 24
#    Si es anterior, reemplaza el Node del sistema (el camino mÃ¡s simple, una sola versiÃ³n):
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo bash -
sudo apt install -y nodejs
node -v && npm -v
#    Â¿Necesitas varias versiones instaladas a la vez? nvm install 24 && nvm use 24
#    (despuÃ©s lee la nota sobre PATH de systemd en "Mantenerlo en ejecuciÃ³n")

# 1. cÃ³digo y dependencias
git clone https://github.com/linnoff88-dev/bench-studio-br.git
cd bench-studio-br

# 2. instalar y comprobar todos los requisitos â€” se detiene ante cualquier problema
./instalar.sh

# 3. credenciales
cp .env.example .env      # completa tus claves; ELIMINA las lÃ­neas para las que
                          # no tengas clave â€” una clave declarada pero vacÃ­a
                          # falla como "invalid credentials", y te lleva a
                          # buscar el problema equivocado

# 4. CONTRASEÃ‘A, antes de abrir el puerto â€” este orden importa; consulta abajo
npm run set-password

# 5. publicar la interfaz + regla del firewall
./scripts/remote.sh open

# 6. iniciarlo para que siga activo cuando termine tu sesiÃ³n SSH
./start.sh --mobile        # en segundo plano, espera los puertos e informa quÃ© respondiÃ³

# 7. verificar â€” primero la mÃ¡quina, despuÃ©s el navegador
./scripts/remote.sh status
ss -tlnp | grep 5200                      # debe mostrar 0.0.0.0:5200
curl -s localhost:8787/api/health         # {"ok":true,...} o authRequired
grep -c "\[server\]" ~/bench.log          # cero = el servidor nunca se iniciÃ³
```

Sobre el paso 7: `authRequired` significa que el **servidor estÃ¡ funcionando** y
pide la contraseÃ±a que configuraste en el paso 4. Lo que no estÃ¡ bien es tener
cero lÃ­neas `[server]` en el registro: significa que solo se iniciÃ³ Vite, la
interfaz se abrirÃ¡ y todas las llamadas `/api/` fallarÃ¡n con `ECONNREFUSED`. Ve a
[Cuando la interfaz se abre, pero no carga nada](#when-the-interface-opens-but-nothing-loads).

El paso 6 debe mostrar `0.0.0.0:5200`. Si muestra `127.0.0.1:5200`, la interfaz
no detectÃ³ `BENCH_WEB_HOST`: actualiza primero (consulta
[Actualizar](#updating-an-existing-install)); una versiÃ³n anterior a 2026-08-18
tenÃ­a ese error y `remote.sh` podÃ­a indicar OPEN mientras el socket seguÃ­a local.

DespuÃ©s abre `http://<your-ip>:5200` en tu navegador.

**Por quÃ© la contraseÃ±a va antes que el puerto.** Solo se puede configurar desde
la propia mÃ¡quina: `POST /api/config/password` responde 403 a cualquier solicitud
que no venga de loopback, tenga sesiÃ³n o no. Eso impide que quien encuentre un
puerto abierto establezca su propia contraseÃ±a y te deje fuera. Una vez abierto
el puerto, ya no se puede cerrar esa brecha desde el otro lado: por eso la
instalaciÃ³n es el momento. `remote.sh open` te ofrece configurarla y te indica
claramente si la rechazas. Las reglas completas estÃ¡n en [ContraseÃ±as](#passwords).

**QuÃ© se mantiene privado.** Solo se expone la interfaz (5200). La API (8787) â€”
el puerto que escribe archivos y gasta dineroâ€” permanece en loopback. La opciÃ³n
explÃ­cita para desactivarlo es `BENCH_API_HOST=0.0.0.0`, y deberÃ­as tener un motivo.

**Para volver a cerrarlo**, cuando termine la prueba:

```bash
./scripts/remote.sh close
# despuÃ©s reinicia el estudio para cerrar realmente el socket abierto
```

Lee [Dejarlo en ejecuciÃ³n de forma segura](#leaving-it-up-safely) antes de
dejarlo activo mÃ¡s de una tarde: el trÃ¡fico es HTTP sin cifrar y se puede leer
durante el trÃ¡nsito, hasta que algo delante de Ã©l termine TLS.

---

## Mantenerlo en ejecuciÃ³n (systemd)

Las dos instalaciones anteriores dejan un proceso que iniciaste manualmente.
Sobrevive al fin de tu sesiÃ³n SSH (gracias a `setsid nohup`), pero **no a un
reinicio**, y `systemctl restart bench-studio` falla con *Unit not found* porque
este proyecto no instala ningÃºn servicio. Un script lo crea:

```bash
./scripts/install-service.sh
```

Escribe `/etc/systemd/system/bench-studio.service`, recarga systemd, elimina
cualquier proceso que todavÃ­a use el puerto y habilita e inicia la unidad. Ejecuta
el estudio como el **propietario del repositorio**, en lugar de como quien escribiÃ³
`sudo`, y fija el directorio de Node en el `PATH` de la unidad: el `PATH` de systemd
es mÃ­nimo y, sin esto, Node instalado con nvm falla con `npm: command not
found` en un lugar donde solo el journal te lo indicarÃ­a.

```bash
sudo systemctl restart bench-studio    # ahora ya existe
sudo journalctl -u bench-studio -f     # registros
./scripts/install-service.sh --print   # ver la unidad sin instalarla
./scripts/install-service.sh --remove  # deshabilitarla y eliminarla
```

## La interfaz para telÃ©fono (puerto 5300)

Una segunda interfaz, deliberadamente sencilla, para telÃ©fono. **No** vuelve a
implementar el estudio: se comunica con la misma API en 8787, mediante las mismas
rutas que usa la versiÃ³n de escritorio. No se modificÃ³ nada en `src/` para crearla
ni se aÃ±adiÃ³ ninguna ruta al servidor: si funciona en escritorio, aquÃ­ tambiÃ©n.

```bash
npm run mobile        # http://<your-lan-ip>:5300
npm run build:mobile  # compilaciÃ³n estÃ¡tica en dist-mobile/
```

En un VPS nginx la sirve en **`/m`** en el mismo dominio, junto a la versiÃ³n de
escritorio; consulta [ProducciÃ³n](#production-two-steps-and-what-each-one-buys-you).
Sin un segundo puerto ni un segundo certificado.

Dos pantallas, y nada mÃ¡s. **Crear**: modo (con sus controles secundarios), imagen o
video, proveedor, modelo, prompt, refinar, adjuntar desde la galerÃ­a o cÃ¡mara, el
precio antes de confirmar y un botÃ³n grande para generar. **GalerÃ­a**: 30 resultados
a la vez con la opciÃ³n Â«cargar mÃ¡sÂ», filtros por tipo, proveedor y modelo, y toque
para abrir en pantalla completa.

Lo que deliberadamente no incluye: el catÃ¡logo de modelos, proyectos ni configuraciÃ³n.
Se quedan en escritorio, donde hay espacio.

Conviene conocer tres decisiones, porque cada una surgiÃ³ de algo que fallÃ³ durante
las pruebas:

- **La cuadrÃ­cula nunca monta un `<video>`.** Treinta reproductores precargando
  metadatos congelaban incluso un navegador de escritorio, y en un telÃ©fono
  tambiÃ©n consumirÃ­an el plan de datos solo para mostrar miniaturas. Las
  miniaturas de video son marcadores de posiciÃ³n; el archivo solo se descarga
  cuando lo tocas.
- **Los modelos que requieren una imagen bajan al final de la lista**, salvo que
  hayas adjuntado una o estÃ©s en modo Reframe, donde la imagen *es* la entrada.
  La primera versiÃ³n elegÃ­a de forma predeterminada un modelo de ediciÃ³n sin
  nada que editar, y la solicitud simplemente quedaba colgada.
- **Se vincula a `0.0.0.0` de forma predeterminada**, a diferencia de la interfaz
  de escritorio. Una interfaz mÃ³vil que solo responde en loopback no sirve:
  el telÃ©fono nunca es la mÃ¡quina que ejecuta el estudio. `BENCH_MOBILE_HOST` lo
  sobrescribe.

### Instalarlo en el telÃ©fono (PWA)

Todo estÃ¡ listo: manifiesto, iconos y un service worker que solo guarda en cachÃ©
la estructura bÃ¡sica. Nunca se guarda en cachÃ© nada de `/api`, `/media`, `/inputs`,
`/previews` ni `/projects`: un registro desactualizado mostrarÃ­a una galerÃ­a antigua
como si estuviera al dÃ­a.

Pero **para instalarlo se necesita HTTPS**, y ahÃ­ es donde muchos tropiezan. Chrome
solo ofrece la opciÃ³n Â«InstalarÂ» en un contexto seguro: HTTPS o `localhost`.
Acceder al estudio en `http://192.168.1.x:5300` no cumple ninguna de esas
condiciones, asÃ­ que el service worker nunca se registra y no aparece la opciÃ³n.
Por eso el worker solo se registra en compilaciones de producciÃ³n: en desarrollo
guardarÃ­a mÃ³dulos desactualizados en cachÃ© y harÃ­a parecer que Vite no funciona.

| DÃ³nde lo abres | QuÃ© obtienes |
| --- | --- |
| `http://<lan-ip>:5300` (dev) | Funciona plenamente. Sin instalaciÃ³n ni uso sin conexiÃ³n. |
| `http://localhost:5300` en la propia mÃ¡quina | Se puede instalar; Ãºtil para verificar la PWA. |
| `https://your.domain/m` (VPS, paso 2) | Se puede instalar en el telÃ©fono, estructura bÃ¡sica disponible sin conexiÃ³n e icono propio. |
| iPhone con HTTP sin cifrar | *Agregar a pantalla de inicio* sigue funcionando: icono y pantalla completa, pero sin service worker. |

AsÃ­ que, si quieres instalarla de verdad en un telÃ©fono, ponla detrÃ¡s de nginx,
como en el paso 2. Un tÃºnel (cloudflared, ngrok) o Tailscale tambiÃ©n proporciona
un origen HTTPS vÃ¡lido si quieres probarla antes de configurar un dominio.

## ProducciÃ³n: dos pasos y lo que te aporta cada uno

Todo lo anterior ejecuta `npm run dev`: un servidor de **desarrollo** publicado
en la red. Funciona, pero ese servidor no se diseÃ±Ã³ para eso. Pasar a producciÃ³n
requiere dos pasos y puedes detenerte despuÃ©s del primero.

### Paso 1 â€” el mismo comando, bajo systemd

```bash
./scripts/install-service.sh
```

Esto te permite iniciar al arrancar, **reiniciar automÃ¡ticamente si falla** y
consultar los registros con `journalctl`, en vez de depender de un `~/bench.log`
que nadie rota. Se acabÃ³ `setsid nohup`. Sigue siendo el servidor de desarrollo
de Vite: este paso soluciona *Â«se cayÃ³ y nadie lo notÃ³Â»*, y nada mÃ¡s. Si el estudio
solo necesita permanecer activo mientras lo pruebas, detente aquÃ­.

### Paso 2 â€” un artefacto compilado detrÃ¡s de nginx, con TLS

Dos scripts, en este orden:

```bash
./scripts/production-build.sh                                    # 1. compilar + cambiar la unidad
./scripts/production-nginx.sh --domain your.domain --email you@your.domain   # 2. nginx + certificado
```

`production-build.sh` ejecuta el doctor, compila **ambas** interfaces â€”`dist/`
para escritorio y `dist-mobile/` para telÃ©fono, esta Ãºltima con la base `/m/`
para resolver sus recursos bajo esa rutaâ€” y cambia la unidad de systemd para
ejecutar `npm run server`, solo la API. **Entre ambos scripts, la interfaz queda
fuera de servicio a propÃ³sito**: la aplicaciÃ³n Express sirve `/media`, `/inputs`,
`/previews` y `/projects`, pero nunca `dist/`. Alguien debe servir esos archivos
y ese alguien es nginx.

`production-nginx.sh` escribe la configuraciÃ³n del sitio, recarga nginx, abre
los puertos 80/443, cierra el 5200 y ejecuta certbot. El sitio sirve la versiÃ³n
de escritorio en `/`, la interfaz para telÃ©fono en `/m` (y redirige `/m` a `/m/`)
y envÃ­a `/api`, `/media`, `/inputs`, `/previews` y `/projects` al proceso Node.
Hay tres detalles deliberados y fÃ¡ciles de configurar mal manualmente: `/m/` usa
`alias`, no `root`; con `root` nginx buscarÃ­a `dist-mobile/m/...` y responderÃ­a
404 a todo. `/m/sw.js` se sirve con `no-store`, o una versiÃ³n nueva de la aplicaciÃ³n
quedarÃ­a atrapada detrÃ¡s del service worker de ayer. El telÃ©fono comparte el
certificado y la API de escritorio, asÃ­ que no hace falta abrir un segundo puerto.
Dos valores de esa configuraciÃ³n son deliberados: se permiten cargas de hasta
128 MB (nginx tiene un lÃ­mite predeterminado de 1 MB, que rechazarÃ­a una imagen
de referencia normal con un 413 que parece un error del estudio) y el proxy espera
hasta 15 minutos (el lÃ­mite predeterminado de 60s cortarÃ­a una generaciÃ³n de video
activa con un 504). RevÃ­salo primero con `--print`, que no escribe nada.

**Lo que aporta realmente el paso 2, en orden de importancia:**

1. **HTTPS.** Actualmente el trÃ¡fico es HTTP sin cifrar: tu contraseÃ±a del estudio y
   todo lo que escribas se puede leer durante el trÃ¡nsito. En un VPS pÃºblico, este
   argumento basta por sÃ­ solo.
2. **Menos exposiciÃ³n.** El servidor de desarrollo entrega el cÃ³digo fuente y los
   mapas de cÃ³digo; la compilaciÃ³n sirve un paquete minificado. Menos superficie de
   ataque y menos memoria inactiva.
3. **PÃ¡ginas mÃ¡s rÃ¡pidas.** Un paquete con hash, comprimido y guardado en cachÃ© por nginx,
   en vez de mÃ³dulos servidos uno por uno.
4. **Comportamiento predecible.** Lo que estÃ¡ activo es un artefacto fijo que solo
   cambia cuando tÃº lo indicas, en lugar de un servidor que observa tus archivos.

**Lo que cuesta.** Cada actualizaciÃ³n ahora requiere una nueva compilaciÃ³n:
`npm run update` la hace por ti cuando existe `dist/` (o `dist-mobile/`), pero
si compilas manualmente, recuerda hacerlo o el navegador seguirÃ¡ mostrando el
paquete antiguo. TambiÃ©n tendrÃ¡s que mantener una configuraciÃ³n de nginx y un
certificado; a cambio, pierdes la recarga en vivo, que en un servidor es una ventaja.

TLS requiere un **dominio que apunte a la mÃ¡quina**: Let's Encrypt no emite
certificados para una IP sin dominio. Si no tienes uno, ejecuta con `--no-tls` y
ten presente que la contraseÃ±a seguirÃ¡ viajando sin cifrar.

Para volver atrÃ¡s, usa un comando: `./scripts/install-service.sh --serve dev`.

## Actualizar una instalaciÃ³n existente

**Un comando, independientemente de cÃ³mo inicies el estudio:**

```bash
cd bench-studio-br
./atualizar.sh
```

Usa `./atualizar.sh`, no ejecutes `npm run update` directamente. La lÃ³gica que se
ejecuta es la copia **en disco**, es decir, la anterior; por lo tanto, una mejora
al actualizador solo entrarÃ­a en efecto la *prÃ³xima* vez. `./atualizar.sh` primero
descarga y luego ejecuta la lÃ³gica reciÃ©n obtenida, por eso una pasada siempre
basta. (TambiÃ©n elimina automÃ¡ticamente los archivos que la mÃ¡quina reescribe y
el `nohup.out` que, de otro modo, bloquearÃ­an `git pull` con un mensaje que
asusta a cualquiera que solo querÃ­a actualizar).

Esa es toda la actualizaciÃ³n. El proceso:

1. descarta los dos archivos que la mÃ¡quina reescribe automÃ¡ticamente:
   `server/providers/kie.models.json` (el servidor reescribe `generated_at` en
   cada inicio) y `package-lock.json` (npm install), ademÃ¡s de los resultados
   de compilaciÃ³n (`dist/`, `dist-mobile/`, `node_modules/`), que vuelve a generar;
2. solo avanza mediante fast-forward, nunca hace merge;
3. reinstala dependencias si cambiÃ³ `package.json` o falta `node_modules`;
4. vuelve a compilar `dist/` y `dist-mobile/` si existen; en producciÃ³n, el navegador
   recibe el paquete compilado, asÃ­ que omitir este paso deja en pantalla la aplicaciÃ³n
   de ayer;
5. ejecuta `npm run doctor`;
6. **reinicia** y vuelve exactamente a lo que estaba en ejecuciÃ³n: el servicio de
   systemd, si existe; de lo contrario, `stop.sh` + `start.sh`. Si la interfaz
   estaba publicada en la red, vuelve a estar publicada, y la interfaz para telÃ©fono
   tambiÃ©n vuelve si estaba activa.

Si tienes cualquier otro cambio local, el proceso **se detiene y te muestra los
archivos** en vez de sobrescribirlos: `git stash`, actualiza y luego `git stash pop`.
Usa `--no-restart` (`npm run update -- --no-restart`) para actualizar los archivos
sin tocar el proceso activo.

El paso 6 existe porque omitirlo es la forma mÃ¡s segura de concluir que una
soluciÃ³n no funcionÃ³: cÃ³digo nuevo en disco, cÃ³digo antiguo en memoria.

Un `git pull` normal tambiÃ©n funciona, pero en una mÃ¡quina que ya ejecutÃ³ el
estudio suele abortar con *Â«local changes would be overwrittenÂ»* en esos mismos
dos archivos; `npm run update` se ocupa de eso.

```bash
# equivalente manual, si prefieres ver cada paso
git checkout -- package-lock.json server/providers/kie.models.json
git pull
npm install       # no hace nada si nada cambiÃ³
npm run build     # en la prÃ¡ctica no hace nada si nunca sirves dist/
npm run doctor    # confirma que la mÃ¡quina siga cumpliendo los requisitos
```

DespuÃ©s reinÃ­cialo **de la misma forma en que lo iniciaste**. Este proyecto no
instala ningÃºn servicio, asÃ­ que `systemctl restart bench-studio` solo funciona
si creaste esa unidad por tu cuenta; consulta *Ejecutarlo como servicio* en
Mantenimiento. Si lo iniciaste manualmente:

```bash
pkill -f 'server/server.mjs'   # detiene el estudio (servidor + interfaz)
npm run dev                    # o el comando que uses para mantenerlo activo
```

Â¿No sabes cÃ³mo estÃ¡ en ejecuciÃ³n? Esto te lo indica:

```bash
ps -o pid,lstart,args -p $(pgrep -f 'server/server.mjs') 2>/dev/null
systemctl list-units --type=service | grep -i bench   # si no muestra nada, no hay unidad
```

Por quÃ© `npm run build` aparece en la lista aunque la mayorÃ­a use `npm run dev`:
`dist/` no estÃ¡ versionado, asÃ­ que `git pull` nunca actualiza un sitio que se sirve
precompilado. Ejecutar la compilaciÃ³n cuando no hace falta cuesta tres segundos
y deja una carpeta sin usar; omitirla cuando sÃ­ hacÃ­a falta deja la interfaz
congelada en la versiÃ³n anterior mientras el servidor se actualiza por debajo.
Parece un error, pero no lo es. Compilar siempre es el error mÃ¡s barato.

*(Si de todos modos quieres saberlo: si el comando que mantiene activo el estudio es
`npm run dev`, Vite sirve el cÃ³digo fuente y no hace falta compilar. Si un servidor web
responde en el puerto 80/443 y reenvÃ­a solicitudes al estudio, sirve `dist/` y la
compilaciÃ³n es obligatoria.)*

**Un cambio puede afectar una instalaciÃ³n existente:** la API ahora se vincula a
loopback de forma predeterminada (`BENCH_API_HOST`). Antes escuchaba en todas las
interfaces, lo que significaba que publicar la interfaz tambiÃ©n publicaba el
puerto 8787, el que escribe archivos y gasta dinero. Esto no afecta a un proxy
inverso en la misma mÃ¡quina que se comunica con `127.0.0.1:8787`. Cualquier acceso
al 8787 desde otro host dejarÃ¡ de funcionar; la opciÃ³n explÃ­cita para desactivarlo
es `BENCH_API_HOST=0.0.0.0` en `.env`.

`server/capabilities.json` estÃ¡ versionado, pero no requiere pasos manuales:
se reconstruye automÃ¡ticamente cuando cambian las entradas declaradas de un
modelo. DespuÃ©s de reiniciar en una mÃ¡quina accesible desde fuera, `./scripts/remote.sh status`
te indica en una lÃ­nea si el puerto estÃ¡ abierto, en quÃ© direcciÃ³n, con o sin
contraseÃ±a y si el firewall estÃ¡ activo.

### Cambios recientes

| Ãrea | Cambio |
| --- | --- |
| Cuadros de referencia | Los modelos que aceptan un primer y Ãºltimo cuadro ahora muestran dos selectores con nombre y nÃºmero, en vez de una lista anÃ³nima: 10 rutas, incluida la de Kling (`--tailImage`, una opciÃ³n del lado de la CLI que nunca aparece en `who_am_i`). |
| Selector de modelos | Filtra por proveedor; la bÃºsqueda ya no cancela el filtro de resultados: los tres criterios se combinan y aparece una salida cuando la lista queda vacÃ­a. Cambiar entre imagen y video ya no cierra el panel, y la lista se abre desplazada hasta el modelo en uso. |
| Capacidad | Cada modelo indica quÃ© acepta antes de adjuntar: *1 imagen de referencia*, *hasta 10*, *primer + Ãºltimo cuadro*. Se obtiene del esquema del endpoint, no de una lista escrita manualmente. |
| Costo | Una unidad de facturaciÃ³n desconocida ya no cuenta como una unidad. Seedance 2.5 cobra en Â«1000 tokensÂ» y antes mostraba un precio fijo de $0.0214 tanto para un clip de 5s como para uno de 30s; ahora se indica que no se puede cotizar y se muestra claramente el precio por unidad. |
| Archivos adjuntos | Las referencias de `/previews` o `/projects` llegaban al proveedor como una ruta sin procesar (`image must be a public http(s) URL`). Ahora se resuelven las cuatro rutas estÃ¡ticas, y si una no se puede resolver, falla aquÃ­ e indica el archivo faltante. |
| Errores | La CLI de Kling escribe todos los errores en stderr y deja stdout vacÃ­o. Ese flujo se descartaba, asÃ­ que todos los errores se mostraban como Â«session expiredÂ». Ahora se captura y se muestra. |
| Acceso remoto | `scripts/remote.sh`, las secciones anteriores y `docs/ACESSO-REMOTO.md`. Ya no se anuncia que el estudio publicado *con* una contraseÃ±a carece de autenticaciÃ³n. |
| CatÃ¡logo | Sin miniaturas de muestra; encabezados de secciÃ³n mÃ¡s grandes, un color por ruta; filtros y controles para todo el catÃ¡logo separados. |

## Claves de API: quÃ© se necesita y cÃ³mo cambiarlas

**No es necesario tenerlas todas.** El estudio se inicia con lo que haya y el
catÃ¡logo explica quÃ© no estÃ¡ disponible y por quÃ©. Para generar cualquier cosa
necesitas **uno** de estos cinco proveedores; todo lo demÃ¡s es complementario.

| Quieresâ€¦ | MÃ­nimo |
| --- | --- |
| Iniciar el estudio, explorar el catÃ¡logo y usar MCP | solo Node |
| Generar imÃ¡genes o video con la configuraciÃ³n Ãºtil mÃ¡s econÃ³mica | `AGNES_API_KEY` (nivel gratuito; solo prompts en inglÃ©s) |
| Generar con el catÃ¡logo mÃ¡s amplio | `FAL_KEY` (37 rutas, facturaciÃ³n en dÃ³lares) |
| Generar en tu propia GPU | un [ARCKHÉimg](https://github.com/linnoff88-dev/ARCKHÉimg) activo en `ARCKHÉIMG_URL` |
| Refinar y traducir prompts | `GOOGLE_API_KEY` **o** `OPENROUTER_API_KEY` |
| Usar la ruta propia de Kling | ninguna clave: `npm i -g @klingai/cli-global && kling login` |

Vale la pena explicar el refinamiento de prompts: sin ningÃºn refinador, tu idea
se envÃ­a tal cual y Agnes rechaza directamente el portuguÃ©s. Es opcional en el
cÃ³digo, pero en la prÃ¡ctica casi obligatorio.

`.env.example` documenta las 17 variables: quÃ© habilita cada una, cÃ³mo se factura
y dÃ³nde crearla. Es la referencia; esta tabla solo muestra el camino mÃ¡s corto.

### Tres maneras de definir una clave, un orden de precedencia

```
exportada en tu shell   >   .env del proyecto   >   ~/.env
```

Por eso la pantalla Config advierte sobre valores *enmascarados*: escribir una clave
en `.env` no cambia nada si tu shell ya la exporta; debes reiniciar sin esa
exportaciÃ³n. Un guardado que no hace nada en silencio es peor que una negativa.

1. **La pantalla Config** (botÃ³n arriba a la derecha): muestra todas las variables,
   si estÃ¡n presentes, de dÃ³nde viene el valor y sus Ãºltimos 4 caracteres; prueba
   cada proveedor y escribe `.env` por ti con permisos `600`. Nunca muestra el valor
   y solo acepta escrituras desde la mÃ¡quina donde se ejecuta el estudio.
2. **`.env` en el proyecto**: ejecuta `cp .env.example .env` y luego edÃ­talo. Este es
   el archivo que escribe la pantalla Config y el que modifica `remote.sh`.
3. **Exportada en el shell**: Ãºtil para una ejecuciÃ³n puntual o cuando un gestor de
   secretos la inyecta:
   ```bash
   FAL_KEY=... npm run dev
   ```

### Rotar o reemplazar una clave

```bash
# 1. cambiar el valor (pantalla Config o editar .env)
# 2. reiniciar: las claves se leen al arrancar
# reinicia el estudio como sea que lo ejecutes (consulta Actualizar una instalaciÃ³n existente)
# 3. confirmar desde la mÃ¡quina
curl -s localhost:8787/api/health | head
```

La pantalla Config incluye un botÃ³n **Test** para cada proveedor. Hace una llamada
real e informa quÃ© respuesta recibiÃ³; es la forma mÃ¡s rÃ¡pida de distinguir una
clave incorrecta de un saldo vacÃ­o. La falta de una clave o una clave invÃ¡lida
no rompe el estudio: los modelos de ese proveedor quedan marcados como no
disponibles, con el motivo y la soluciÃ³n, y el resto sigue funcionando.

Para eliminar una clave, sigue los mismos pasos: borra el campo o la lÃ­nea,
reinicia y esos modelos volverÃ¡n a estar no disponibles.

### Kling es la excepciÃ³n

Se autentica mediante OAuth con su propia CLI, no con una clave en `.env`:

```bash
npm i -g @klingai/cli-global
kling login
node server/providers/kling_sync.mjs   # vuelve a leer la lista de modelos de la cuenta
```

El token estÃ¡ en `~/.kling/`. Si la sesiÃ³n vence, las generaciones fallan con el
mensaje de la CLI y `kling login` lo resuelve.

## ContraseÃ±as

El estudio se distribuye **sin contraseÃ±a**, a propÃ³sito: hablar con tu propia
mÃ¡quina no deberÃ­a requerir iniciar sesiÃ³n. Esta secciÃ³n aplica desde el momento
en que deja de ser solo tu mÃ¡quina.

```bash
npm run set-password              # establecer o reemplazar; tiene efecto inmediato
npm run set-password -- --remove  # eliminar
```

- **Solo puede ejecutarse en la propia mÃ¡quina**, desde el teclado o por SSH.
  `POST /api/config/password` responde 403 a cualquier solicitud que no venga de
  loopback, tenga sesiÃ³n o no. No es un descuido, sino una medida de protecciÃ³n:
  impide que quien encuentre un puerto abierto establezca una contraseÃ±a propia
  y deje afuera al propietario. La pantalla Config lo explica en vez de mostrar
  un campo inactivo.
- **Se guarda como un hash scrypt** en `BENCH_PASSWORD`. Nadie puede leer tu
  contraseÃ±a desde `.env`.
- **No hace falta reiniciar** para establecerla o cambiarla. Todas las demÃ¡s
  sesiones se cierran de inmediato.
- **Â¿La olvidaste?** Elimina la lÃ­nea `BENCH_PASSWORD` de `.env` y reinicia. Esta
  recuperaciÃ³n existe a propÃ³sito: quien tiene ese archivo ya tiene las claves
  de los proveedores que contiene, asÃ­ que proteger la contraseÃ±a mÃ¡s que el
  archivo donde estÃ¡ no protegerÃ­a nada.
- **EstablÃ©cela antes de abrir el puerto**, no despuÃ©s; consulta el orden en la
  siguiente secciÃ³n. `./scripts/remote.sh open` te ofrece hacerlo y te indica
  claramente si lo rechazas.

La contraseÃ±a protege la API y tus archivos generados. La estructura de la
interfaz sigue disponible para quien acceda al puerto, pero sin una sesiÃ³n no
muestra nada. Ocultar tambiÃ©n esa estructura es tarea de un proxy inverso, no
de este proceso.

## Modos de creaciÃ³n y sus controles secundarios

La pestaÃ±a **Modes** permite editar cÃ³mo redacta prompts el estudio, sin tocar el cÃ³digo.

Un modo tiene dos partes, que se incorporan a la solicitud en momentos distintos:

```
tu idea original â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                                           â”œâ”€â–º refinador â”€â–º prompt final â”€â–º modelo
brief â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º instrucciÃ³n del sistema â”€â”˜                   â–²
                                                               â”‚
controles secundarios â”€â”€â”€â”€â–º "Creative direction: ..." â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

- **El brief nunca aparece en el prompt.** Es la instrucciÃ³n que recibe el
  *refinador*: la regla para reescribir tu idea. EscrÃ­bela como una directriz
  (Â«mantÃ©n un creador, un producto y un entornoÂ»), no como una descripciÃ³n de escena.
- **Los controles secundarios sÃ­ aparecen literalmente.** Cada uno aporta
  `field: value` y el conjunto se agrega como `Creative direction: creator: a woman in her 20s;
  setting: a real home setting.` Por eso los valores de fÃ¡brica estÃ¡n en inglÃ©s:
  el modelo los lee. Solo se traduce la etiqueta. En un modo creado por ti,
  tanto la etiqueta como el valor son texto tuyo, en el idioma que uses.

### Editar, ocultar y restaurar

Todos los modos se pueden editar, **incluidos los siete de fÃ¡brica** (Freeform, UGC,
Unboxing, Hyper Motion, TV Spot, Product Still, Ad with Headline):

| AcciÃ³n | QuÃ© sucede |
| --- | --- |
| **Editar** un modo de fÃ¡brica | tu versiÃ³n se superpone como una modificaciÃ³n; el original permanece intacto en el cÃ³digo |
| **Ocultar** un modo de fÃ¡brica | desaparece de la barra de creaciÃ³n y pasa a *Hidden* en la pestaÃ±a Modes; no se elimina nada |
| **Restaurar** | deshace tanto la ediciÃ³n como la ocultaciÃ³n con un solo clic |
| **Eliminar** un modo creado por ti | lo elimina de verdad |

Todo lo que cambias se guarda en `data/modes.json`. Si eliminas ese archivo, el
estudio vuelve a su estado de fÃ¡brica, independientemente de cuÃ¡nto lo hayas cambiado.

### Â¿CuÃ¡ntos controles secundarios puede tener un modo?

**No hay lÃ­mite.** Unboxing viene con tres (`view`, `surface`, `moment`) y UGC
con cuatro, pero eso es una decisiÃ³n editorial, no un lÃ­mite: agrega tantos
campos como quieras a cualquier modo, incluidos los de fÃ¡brica, y tantas
opciones como quieras en cada uno. Todo es texto libre.

Conviene saber dos cosas antes de agregar diez:

- Cada valor seleccionado termina en el prompt. Quince campos generan un
  pÃ¡rrafo de indicaciones que compite con tu propia idea por la atenciÃ³n del
  modelo; por eso los modos de fÃ¡brica se limitan a tres o cuatro, no porque
  fuera imposible agregar mÃ¡s.
- Un campo sin opciones se descarta al guardar: un selector sin opciones solo
  serÃ­a un control inactivo en pantalla.

En el editor, cada opciÃ³n ocupa **su propia lÃ­nea**: escrÃ­bela, presiona Enter y
ya estarÃ¡ lista la siguiente lÃ­nea vacÃ­a. Antes todas las opciones iban en un
solo campo separadas por comas, lo que hacÃ­a imposible incluir una coma dentro
de un valor. `de cima, mÃ£os abrindo` es una indicaciÃ³n vÃ¡lida que antes se dividÃ­a en dos.

## Cuando la interfaz se abre, pero no carga nada

El Ãºnico fallo que parece un problema de red, pero no lo es. El sÃ­ntoma: la pÃ¡gina
responde en `:5200` y **todas** las llamadas `/api/` fallan con `ECONNREFUSED` en
el registro del proxy de Vite.

`npm run dev` inicia el servidor y Vite en paralelo. Cuando el servidor falla,
Vite sigue iniciÃ¡ndose, asÃ­ que la interfaz se abre pero no tiene con quÃ©
comunicarse. Casi siempre la causa es Node: la base de datos importa
`node:sqlite`, que solo existe desde Node 22.5, y con Node 20 el proceso termina
de inmediato con `ERR_UNKNOWN_BUILTIN_MODULE`.

```bash
node -v                              # si es anterior a 22.5, esa es la respuesta
grep -c "\[server\]" ~/bench.log     # cero lÃ­neas del servidor = nunca se iniciÃ³
```

Desde la versiÃ³n 1.6.4, `npm run dev` se niega a iniciar con una versiÃ³n antigua
de Node e indica quÃ© instalar, en vez de terminar con un stack trace. Si tienes
la versiÃ³n silenciosa, actualiza Node como se indica en [quÃ© necesitas](#before-anything-what-you-need).

### Antes de depurar nada: quÃ© mÃ¡quina y quÃ© puerto

La mayor parte del tiempo perdido en un VPS no se debe a un error: se pierde
depurando el host equivocado. Siempre empieza con estas dos comprobaciones:

```bash
hostname            # Â¿es esta la mÃ¡quina que realmente sirve el estudio?
curl -s ifconfig.me # Â¿es esta la IP a la que resuelve tu dominio?
```

Si tienes mÃ¡s de un servidor, es muy posible actualizar uno, reiniciarlo,
verificarlo y estar mirando el otro en el navegador durante todo el proceso.
Confirma la versiÃ³n mediante el **proceso en ejecuciÃ³n**, nunca mediante los archivos:

```bash
curl -s localhost:8787/api/health   # {"ok":true,"version":"â€¦"}  o authRequired
```

`authRequired` significa que el servidor estÃ¡ funcionando y pide la contraseÃ±a que configuraste.

**Un dominio que resuelve a otra mÃ¡quina no puede obtener un certificado.**
Let's Encrypt valida accediendo a la IP a la que resuelve el dominio. Si
`dig +short your.domain` no coincide con `curl -s ifconfig.me` en la mÃ¡quina del
estudio, `production-nginx.sh` fallarÃ¡ durante el paso de certbot, y ninguna
bandera puede resolverlo. Corrige primero el registro DNS o apunta un subdominio
nuevo a la mÃ¡quina correcta; eso no afecta lo que ya funciona.

### La interfaz para telÃ©fono no responde

Es un **proceso separado** del de escritorio. Actualizar, reiniciar o abrir la
versiÃ³n de escritorio no dice nada sobre ella.

```bash
ss -tlnp | grep -E '5200|5300'   # Â¿estÃ¡ 5300 presente y en 0.0.0.0, no en 127.0.0.1?
```

- **No hay nada en 5300**: nunca se iniciÃ³. `./start.sh --mobile` inicia ambas
  interfaces y `./mobile.sh subir` inicia solo la de telÃ©fono. `./atualizar.sh`
  vuelve a iniciar lo que ya estaba en ejecuciÃ³n, que no es lo mismo que
  iniciarlo por primera vez.
- **Responde por IP, pero no por nombre**: `403 Blocked request. This host is not
  allowed` viene de Vite, que rechaza un encabezado `Host` desconocido (protecciÃ³n
  contra la revinculaciÃ³n de DNS). Como la IP funciona, parece un problema de DNS
  o del firewall, pero no es ninguno de los dos. Corregido en 1.15.11; si tienes
  una instalaciÃ³n anterior, actualÃ­zala.
- **EstÃ¡ en 5300, pero no se puede acceder desde el telÃ©fono**: firewall:
  `ufw allow 5300/tcp`.
- **Se iniciÃ³ y fallÃ³**: el motivo estÃ¡ en el registro. La forma mÃ¡s rÃ¡pida de
  leerlo es ejecutarlo en primer plano, donde nada oculta el error:

```bash
cd <project> && npm run mobile 2>&1 | head -30
```

`Missing script: mobile` y la ausencia de la carpeta `mobile/` significan lo
mismo: la descarga no se completÃ³. Ejecuta `npm run update` y lee toda la salida;
el proceso se detiene e indica los archivos cuando un cambio local podrÃ­a sobrescribirse.

En producciÃ³n detrÃ¡s de nginx, nada de esto aplica: la interfaz para telÃ©fono se
sirve en `/m` bajo el mismo dominio y el puerto 5300 no se usa.

### Los fallos que encontramos, segÃºn el sÃ­ntoma

Cada lÃ­nea de abajo nos costÃ³ tiempo real en una mÃ¡quina real. `npm run doctor`
ahora detecta los primeros cuatro antes de que causen problemas.

| SÃ­ntoma | Causa real | SoluciÃ³n | Desde |
| --- | --- | --- | --- |
| La interfaz se abre, todas las llamadas `/api/` devuelven `ECONNREFUSED` y no hay lÃ­neas `[server]` en el registro | Node 20: el servidor termina al importar `node:sqlite`, pero Vite se inicia de todos modos | Node 22.5+: ahora `npm run dev` se niega a iniciar en vez de fallar en silencio | 1.6.4 |
| `Upload failed: fal rejected the current API credentials` al convertir imagen a imagen, mientras que texto a imagen funciona | La ruta de carga enviaba todas las referencias de proveedores a fal. En texto a imagen no se carga ningÃºn archivo, asÃ­ que solo fallaba la ruta de referencias | Ahora las referencias usan como alternativa la copia local en `/inputs/`; la carga a fal es opcional | 1.6.2 |
| El mismo 401, con el mensaje `Invalid Authorization header format` | Una lÃ­nea `.env` que declaraba `FAL_KEY=` sin valor: el encabezado se enviaba como `Key ` | Elimina la lÃ­nea en vez de dejarla vacÃ­a. `npm run doctor` lo detecta | 1.6.5 |
| El modelo cambiÃ³ solo despuÃ©s de adjuntar una imagen | Era un atajo deliberado: un modelo de texto a X delegaba el trabajo a su variante compatible con imÃ¡genes, pero lo hacÃ­a en silencio | Ahora pregunta antes, en un cuadro de diÃ¡logo de la aplicaciÃ³n | 1.6.3 |
| `git pull`: *Â«local changes would be overwrittenÂ»* en archivos que nunca tocaste | La mÃ¡quina los reescribe: `kie.models.json` (al iniciar) y `package-lock.json` (npm install) | `npm run update` descarta exactamente esos dos, y nada mÃ¡s | 1.7.5 |
| Una soluciÃ³n que Â«no funcionÃ³Â» en el VPS | Se descargÃ³ en una **mÃ¡quina distinta** de la que sirve el estudio | Ejecuta `hostname` primero. Confirma la versiÃ³n mediante el proceso en ejecuciÃ³n â€”`curl -s localhost:8787/api/health`â€”, no solo con los archivos | â€” |
| Una soluciÃ³n que Â«no funcionÃ³Â» en la mÃ¡quina correcta | La actualizaciÃ³n dejÃ³ cÃ³digo nuevo en disco y el proceso anterior en memoria | `npm run update` ahora tambiÃ©n reinicia (desde 1.13.7) | 1.13.7 |
| `<domain>:5300` nunca responde | El dominio resuelve a una mÃ¡quina que no ejecuta el estudio | Compara `dig +short <domain>` con `curl -s ifconfig.me` en el host del estudio | â€” |
| `<domain>:5300` responde `403 Blocked request`, pero la IP funciona | Vite rechaza un encabezado `Host` desconocido | Actualiza: a la configuraciÃ³n del telÃ©fono le faltaba `allowedHosts` | 1.15.11 |
| `./algo.sh: command not found` | Unix no busca en la carpeta actual | AÃ±ade el prefijo: `./atualizar.sh` | â€” |
| `git pull` bloqueado por un archivo que nunca editaste | Solo cambiÃ³ el **permiso** (`old mode 100755 / new mode 100644`); git lo considera un cambio | `git checkout -- <file>` o simplemente `./atualizar.sh` | â€” |
| Actualizaste, pero el proceso todavÃ­a muestra la versiÃ³n anterior | La actualizaciÃ³n descargÃ³ y luego saliÃ³ diciendo Â«already up to dateÂ» | `./atualizar.sh` ahora tambiÃ©n compara la versiÃ³n en ejecuciÃ³n | 1.15.12 |
| certbot falla en un dominio que te pertenece | Lo mismo: el registro apunta a otro lugar | Corrige el registro A o usa un subdominio que apunte a la mÃ¡quina del estudio | â€” |
| `authRequired` en `/api/health` | Hay una contraseÃ±a configurada; el servidor estÃ¡ funcionando | Inicia sesiÃ³n desde la interfaz | â€” |
| El puerto 5200 no es accesible desde fuera | Falta una regla del firewall | `./scripts/remote.sh open` | â€” |

Dos hÃ¡bitos habrÃ­an evitado la mayorÃ­a de estos problemas: leer la versiÃ³n del
**proceso en ejecuciÃ³n**, no de los archivos en disco, y comprobar `node -v`
antes de sospechar de la red.

## Mantenimiento

Cuidados rutinarios, mÃ¡s o menos en orden de frecuencia.

| Tarea | Comando |
| --- | --- |
| Actualizar la instalaciÃ³n | `npm run update`, luego reinicia |
| Pasar a producciÃ³n (compilaciÃ³n + nginx + TLS) | `./scripts/production-build.sh` y luego `./scripts/production-nginx.sh --domain â€¦` |
| Comprobar requisitos (Node, dependencias, puertos, claves) | `npm run doctor` |
| Â¿EstÃ¡ funcionando bien? | `curl -s localhost:8787/api/health` |
| Â¿EstÃ¡ expuesto y de quÃ© forma? | `./scripts/remote.sh status` |
| Buscar nuevos endpoints de proveedores | `npm run catalog:sync` |
| Reconstruir el registro de modelos | `npm run registry` |
| Reconstruir el manifiesto de entradas | `npm run capabilities` |
| Comprobar el contrato de MCP | `npm run test:mcp` |
| Ejecutar la suite rÃ¡pida de pruebas | `npm run test:contracts` |
| ComprobaciÃ³n completa antes del lanzamiento | `npm run test:release` (necesita `FAL_KEY`; consulta Problemas conocidos) |

Â¿Necesitas que sobreviva a un reinicio? Consulta [Mantenerlo en ejecuciÃ³n](#keep-it-running-systemd).

**DÃ³nde se guardan tus datos.** Todo estÃ¡ en `data/`, que estÃ¡ en gitignore:
`data/outputs` (contenido multimedia generado, guardado tambiÃ©n localmente porque
las URL de los proveedores vencen), `data/inputs` (lo que adjuntaste), `data/previews`,
`data/projects` (compilaciones de sitios web y documentos) y `data/bench.db`
(historial, gastos y comprobaciones de capacidades). Haz una copia de esa carpeta
para respaldar todo el estudio; `BENCH_DATA_DIR` permite trasladarla a otro lugar,
por ejemplo a un disco con mÃ¡s espacio.

**El disco se llena con el uso.** El video generado ocupa la mayor parte.
Eliminar archivos de `data/outputs` libera espacio y conserva la entrada del
registro: la fila mantiene el costo y el modelo que lo generÃ³, y solo desaparece
la copia local.

**El catÃ¡logo se actualiza automÃ¡ticamente.** El intervalo es el selector `auto`
en la lÃ­nea del tÃ­tulo del catÃ¡logo (manual, 1h, 6h, 24h, semanal); `Refresh catalog`
al lado lo actualiza en ese momento. `server/capabilities.json` estÃ¡ versionado,
pero se invalida automÃ¡ticamente: cuando cambian las entradas declaradas de un
modelo, se reconstruye en el siguiente inicio.

**Si la interfaz parece desactualizada despuÃ©s de actualizar**, normalmente se
debe a la compilaciÃ³n: `dist/` no estÃ¡ versionado, asÃ­ que un sitio precompilado
sigue sirviendo el paquete antiguo hasta ejecutar `npm run build`. Consulta
*Actualizar una instalaciÃ³n existente*.

## Referencia de acceso remoto (`remote.sh`)

El paso a paso para una instalaciÃ³n en red estÃ¡ en
[InstalaciÃ³n B](#install-b--vps-reachable-from-outside). Esta secciÃ³n es la
referencia del script que utiliza.

```bash
./scripts/remote.sh open                    # publica la interfaz en la IP de esta mÃ¡quina
./scripts/remote.sh open --ip 203.0.113.7   # ...pero solo para esa direcciÃ³n
./scripts/remote.sh open --firewall         # tambiÃ©n habilita ufw (primero permite SSH)
./scripts/remote.sh close                   # vuelve al acceso local Ãºnicamente
./scripts/remote.sh status                  # abierto o cerrado, y con quÃ© protecciÃ³n
```

**QuÃ© modifica, y nada mÃ¡s:**

- `.env`: `BENCH_WEB_HOST=0.0.0.0` y `BENCH_API_HOST=127.0.0.1`, con permisos `600`
- `ufw`: primero `allow OpenSSH` y despuÃ©s `allow <port>/tcp`
- `data/remote.state`: el puerto, el valor anterior de `BENCH_WEB_HOST`, si se creÃ³
  la regla, cualquier restricciÃ³n de IP y cuÃ¡ndo

**Decisiones de diseÃ±o del script:**

- **`close` lee el archivo de estado**, asÃ­ deshace lo que hizo *esa* ejecuciÃ³n de
  `open` y no lo que suele hacer `open`.
- **La regla SSH se permite antes de cualquier `ufw enable` y nunca se elimina.**
  Borrarla es la forma de quedar fuera de tu propio servidor.
- **Es idempotente.** Ejecutarlo dos veces no rompe nada.
- **No habilita el firewall por sÃ­ solo.** Si ufw estÃ¡ instalado pero inactivo,
  lo indica y ofrece `--firewall`, en vez de cambiar la polÃ­tica de la mÃ¡quina.
- **Nunca publica la API.** El puerto 8787 permanece en loopback.

**Es necesario reiniciar despuÃ©s de `open` y de `close`**, porque ambos modifican
`.env` y el proceso lee al iniciarse el host al que debe vincularse. Hasta que
reinicies, el archivo dice una cosa y el socket activo hace otra; `status` lo indica.

> **Si actualizas desde una versiÃ³n anterior a 2026-08-18:** `open` podÃ­a indicar
> OPEN, escribir `.env`, agregar la regla del firewall y aun asÃ­ la interfaz
> solo respondÃ­a en `127.0.0.1`. Vite no carga `.env` en `process.env` al evaluar
> su configuraciÃ³n, asÃ­ que `vite.config.js` nunca veÃ­a `BENCH_WEB_HOST`: el
> servidor leÃ­a el archivo, pero la interfaz no. Ahora lo lee directamente de
> `.env`, con la misma precedencia.

Las reglas de contraseÃ±as aplicables a todo esto estÃ¡n en [ContraseÃ±as](#passwords);
el orden de protecciÃ³n estÃ¡ en [Dejarlo en ejecuciÃ³n de forma segura](#leaving-it-up-safely).

## Dejarlo en ejecuciÃ³n de forma segura

MÃ¡s o menos en orden de lo que realmente te protege:

1. **Establece una contraseÃ±a al instalar.** Si la mÃ¡quina serÃ¡ accesible,
   inclÃºyela como parte de la configuraciÃ³n: `npm install`, luego
   `npm run set-password` y despuÃ©s `./scripts/remote.sh open`. En ese orden,
   el estudio nunca queda abierto sin contraseÃ±a y nunca necesitas usar por red
   una pantalla para contraseÃ±as que solo funciona localmente.
2. **MantÃ©n la API en loopback.** Es la opciÃ³n predeterminada.
   `BENCH_API_HOST=0.0.0.0` es una opciÃ³n para desactivarlo y deberÃ­as tener un motivo.
3. **Limita quiÃ©n puede acceder.** `./scripts/remote.sh open --ip <your-ip>` es
   mejor que dejar un puerto abierto. Una direcciÃ³n de Tailscale es mejor que
   ambas opciones y no requiere ningÃºn puerto.
4. **Activa el firewall.** `./scripts/remote.sh open --firewall` permite primero
   SSH y despuÃ©s habilita ufw. Comprueba tambiÃ©n el panel de firewall del
   proveedor de VPS: estÃ¡ delante de ufw y no se puede gestionar desde la mÃ¡quina.
5. **Termina HTTPS en un servicio frontal.** Apunta un dominio a la mÃ¡quina y
   coloca nginx o Caddy delante, con un certificado de Let's Encrypt. Configura
   el proxy para `/api`, `/media`, `/previews`, `/inputs` y `/projects` hacia
   `127.0.0.1:8787`, y sirve el `dist/` de `npm run build` como sitio. DespuÃ©s
   cierra por completo el puerto 5200. Si haces esto, configura el proxy para
   enviar `X-Forwarded-For`: la regla de acceso exclusivo desde la mÃ¡quina
   depende de ese encabezado.
6. **EjecÃºtalo con su propio usuario, no como root**, bajo una unidad de systemd
   y con `.env` en permisos `600`, tal como lo escribe el estudio.
7. **CiÃ©rralo cuando termine la prueba.** `./scripts/remote.sh close`. Una
   exposiciÃ³n olvidada es la que te cuesta crÃ©ditos de proveedores.

## DocumentaciÃ³n

| Documento | QuÃ© cubre |
|---|---|
| [`docs/ABOUT.md`](docs/ABOUT.md) | QuÃ© es el estudio, el razonamiento detrÃ¡s de cada decisiÃ³n y quÃ© cosas deliberadamente no hace: todo lo que este README explicaba antes entre los pasos de instalaciÃ³n |
| [`docs/COMO-FUNCIONA.md`](docs/COMO-FUNCIONA.md) | CÃ³mo funciona el sistema internamente: el contrato de proveedores, las particularidades medidas por proveedor, las categorÃ­as de costos, disponibilidad frente a selecciÃ³n, la cadena de refinamiento, el creador y el modelo de seguridad |
| [`docs/ACESSO-REMOTO.md`](docs/ACESSO-REMOTO.md) | Acceso remoto y VPS: por quÃ© la contraseÃ±a va antes que el puerto, quÃ© modifica `remote.sh`, el orden de protecciÃ³n y quÃ© sigue pendiente |
| [`docs/KIE-MODELOS.md`](docs/KIE-MODELOS.md) | AnÃ¡lisis del catÃ¡logo de kie.ai (169 modelos): identificadores reales de la API, entradas de cada uno, cuÃ¡les tienen cuadro inicial y final, y por quÃ© solo hay cuatro registrados |
| [`docs/HISTORICO.md`](docs/HISTORICO.md) | Todo lo que se creÃ³ sobre el kit original y cada error encontrado; distingue los que ya existÃ­an de los introducidos en el proceso |
| [`CHANGELOG.md`](CHANGELOG.md) | VersiÃ³n por versiÃ³n |
| [`.env.example`](.env.example) | Los 16 ajustes, quÃ© habilita cada uno y dÃ³nde obtener la clave |
| [`SECURITY.md`](SECURITY.md) | Modelo de amenazas e informes |

## Comandos Ãºtiles

| Comando | PropÃ³sito |
| --- | --- |
| `npm run dev` | Iniciar la API local y la interfaz web. |
| `npm run build` | Compilar la aplicaciÃ³n web de producciÃ³n. |
| `npm run registry` | Reconstruir el registro seleccionado de modelos. |
| `npm run capabilities` | Reconstruir el manifiesto de capacidades. |
| `npm run catalog:sync` | Actualizar el descubrimiento de proveedores y los datos de precios. |
| `npm run mcp` | Iniciar el servidor MCP de stdio. |
| `npm run set-password` | Establecer o cambiar la contraseÃ±a del estudio (`-- --remove` la elimina). |
| `npm run test:contracts` | Ejecutar las pruebas de API, persistencia y contratos de modelos. |
| `npm run test:mcp` | Probar el descubrimiento MCP y el comportamiento de los archivos multimedia. |
| `npm run test:e2e` | Ejecutar recorridos en el navegador y comprobaciones de accesibilidad (necesita ejecutar `npx playwright install chromium` una vez). |
| `npm run test:release` | Ejecutar la comprobaciÃ³n completa antes del lanzamiento. |

## Seguridad y privacidad

**ConfiguraciÃ³n predeterminada.** Ambos puertos se vinculan a loopback y **no
hay contraseÃ±a**: hablar con tu propia mÃ¡quina no deberÃ­a requerir una. Nada sale
de tu mÃ¡quina excepto las llamadas a los proveedores que configuraste.

**Claves.** Se leen del lado del servidor y nunca se devuelven a la interfaz.
La pantalla Config muestra si estÃ¡n presentes, su origen y los Ãºltimos 4
caracteres; nunca muestra el valor. `.env` se escribe con permisos exclusivos
para el propietario (`600`) y estÃ¡ en gitignore.

**ContraseÃ±a opcional.** Configura `BENCH_PASSWORD` y la API requerirÃ¡ una sesiÃ³n.
Es un hash scrypt, solo se puede configurar desde la propia mÃ¡quina y, si la
olvidas, puedes recuperarla eliminando la lÃ­nea; las reglas completas estÃ¡n en
[ContraseÃ±as](#passwords).

**La configuraciÃ³n solo se puede modificar desde la mÃ¡quina.** Incluso con una
sesiÃ³n vÃ¡lida, se rechazan las solicitudes `POST` a los endpoints de
configuraciÃ³n que provengan de la red: para cambiar las claves hay que estar en
la mÃ¡quina. Esto tambiÃ©n se aplica al proxy de desarrollo: la API solo confÃ­a en
un origen reenviado si el socket ya estÃ¡ en loopback, asÃ­ que una solicitud de
la red no puede falsificarlo.

**ExposiciÃ³n.** `./scripts/remote.sh open` publica la interfaz en tu red.
Es mejor acceder al estudio mediante Tailscale o detrÃ¡s de un proxy inverso con
contraseÃ±a que dejar un puerto abierto. El proveedor puede conservar los
archivos multimedia generados segÃºn sus condiciones, y la creaciÃ³n de sitios web
puede invocar un agente de programaciÃ³n autenticado localmente; revisa el cÃ³digo
generado antes de publicarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir
el servicio.
- El proveedor externo puede conservar los archivos multimedia generados segÃºn
  sus condiciones.
- La creaciÃ³n de sitios web y documentos puede invocar un agente de programaciÃ³n
  autenticado localmente. Revisa el cÃ³digo generado antes de publicarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir
el servicio.

## Idioma / Language

La interfaz estÃ¡ disponible en **portuguÃ©s (pt-BR) e inglÃ©s**. El idioma se
elige en este orden: `?lang=pt-BR` en la URL â†’ la opciÃ³n guardada en este
navegador â†’ el idioma de tu navegador â†’ pt-BR. Usa el botÃ³n **PT/EN** a la
derecha de la barra superior para cambiar cuando quieras; la opciÃ³n queda guardada.

La interfaz es **bilingÃ¼e (pt-BR / en)**, con el portuguÃ©s como idioma
predeterminado. Si el navegador estÃ¡ en otro idioma, cambia automÃ¡ticamente
al inglÃ©s. El botÃ³n **PT/EN** a la derecha de la barra superior permite cambiar
el idioma en cualquier momento.

La jerga como *prompt*, *seed*, *upscale*, *engine* y *provider* se mantiene
deliberadamente en inglÃ©s: es el vocabulario que encontrarÃ¡s en cualquier otra
herramienta, y puedes ver su explicaciÃ³n al pasar el cursor.

Los valores enviados a los modelos **no** cambian de idioma. Los submodos de
escena, los enums de parÃ¡metros y el prompt final siempre se generan en inglÃ©s,
que es el idioma en que estos modelos rinden mejor.

Las traducciones estÃ¡n en `src/i18n/pt-BR.js` y `src/i18n/en.js`; no se escribe
ninguna frase dentro del JSX. Para agregar un idioma, copia uno de los dos
archivos, regÃ­stralo en `src/i18n/index.jsx` y listo.

## Problemas conocidos

Estado real de la suite de pruebas en la versiÃ³n 1.5.2, para que sepas quÃ© ves
cuando `npm run test:release` no aparece completamente en verde:

| Prueba | Estado |
| --- | --- |
| `an attachment follows compatible modelsâ€¦` (escritorio + telÃ©fono) | Falla. Es anterior al trabajo de i18n de este fork; el modelo que busca no se ofrece si tu catÃ¡logo es diferente. |
| `creator visual contract stays stable` (telÃ©fono) | Falla. La referencia confirmada se capturÃ³ en macOS; en Linux se representa una tipografÃ­a distinta. |
| `invalid generation and project requestsâ€¦` (`tests/api.test.mjs`) | Necesita una `FAL_KEY` activa; sin ella, el modelo que evalÃºa informa Â«unavailableÂ» antes del caso que se estÃ¡ probando. |
| `every workspace has no serious accessibility violations` | Pasa si se puede acceder a los proveedores. Si la mayorÃ­a de los modelos no estÃ¡n disponibles, las tarjetas atenuadas quedan por debajo del umbral de contraste AA. |

`npm run test:contracts`, `npm run test:mcp` y las otras 25 pruebas de extremo
a extremo pasan. Se agradecen las correcciones.

Tres limitaciones del producto, expuestas claramente:

- **Seedance 2.5 no se puede cotizar.** Cobra en Â«1000 tokensÂ» segÃºn una fÃ³rmula
  que fal no publica, asÃ­ que el estudio muestra el precio unitario e indica
  que el total solo se conoce despuÃ©s de generar. Adivinar el total antes llevÃ³
  a mostrar $0.0214 tanto para un clip de 5 segundos como para uno de 30.
- **kie.ai ofrece cuatro modelos.** La lista se escribe manualmente porque kie
  no publica una API de precios por modelo. Veo 3.1, Sora 2, Wan y Suno existen
  allÃ­, pero no estÃ¡n registrados aquÃ­. Para agregar uno, incluye una entrada
  en `kie.models.json` y un precio en `PRICE`.
- **La pantalla Config de solo lectura estÃ¡ a medio terminar**; consulta la
  tabla en `docs/ACESSO-REMOTO.md`.

## Fork y licencia

Este es un fork de **[promptadvisers/bench-studio-public](https://github.com/promptadvisers/bench-studio-public)** (MIT).
Este fork agrega lo siguiente al proyecto original:

- Cuatro proveedores adicionales a fal: **Agnes AI** (costo cero), **kie.ai**,
  **Kling** (CLI oficial / OAuth) e **ARCKHÉimg** (tu propia GPU local).
- Una **contraseÃ±a opcional para el estudio** (hash scrypt) y una advertencia
  sobre la exposiciÃ³n en la LAN.
- La pantalla **Config**: quÃ© claves estÃ¡n presentes, de dÃ³nde proviene cada una
  y quÃ© habilita, sin enviar nunca secretos al navegador.
- La **interfaz bilingÃ¼e** descrita arriba.

Los derechos de autor del proyecto original y la [Licencia MIT](LICENSE) se
conservan sin cambios. Los errores de este fork son nuestros, no del proyecto
original: repÃ³rtalos aquÃ­.

---

<div align="center">

**Los modelos hacen el trabajo pesado. Bench hace visible y tuya la capa que los rodea.**

</div>
