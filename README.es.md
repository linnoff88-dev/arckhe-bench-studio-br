<div align="center">

# Bench Studio

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

### Deja de alquilar la capa. Haz tuya la capa creativa.

Un estudio creativo local primero para imêÂ¡genes, videos, sitios web, PDF diseêÂ±ados y flujos de trabajo con agentes de IA.

[![MIT License](https://img.shields.io/badge/license-MIT-6D7CFF.svg)](LICENSE)
![Node 22.5+](https://img.shields.io/badge/node-22.5%2B-171A21.svg)
![73 model routes](https://img.shields.io/badge/model_routes-73-6D7CFF.svg)
![5 providers](https://img.shields.io/badge/providers-5-6D7CFF.svg)
![MCP ready](https://img.shields.io/badge/MCP-ready-171A21.svg)

**Este README instala, ejecuta y mantiene el estudio.** QuêÂ© es y por quêÂ©
funciona asêÂ­ se explica en **[docs/ABOUT.md](docs/ABOUT.md)**; los detalles
internos estêÂ¡n en **[docs/COMO-FUNCIONA.md](docs/COMO-FUNCIONA.md)**.

**[InstalaciêÂ³n local](#install-a--local-machine)** êÂ· **[InstalaciêÂ³n en VPS](#install-b--vps-reachable-from-outside)** êÂ· **[Mantenerlo en ejecuciêÂ³n](#keep-it-running-systemd)** êÂ· **[Actualizar](#updating-an-existing-install)** êÂ· **[Claves de API](#api-keys-what-is-required-and-how-to-change-them)** êÂ· **[ContraseêÂ±as](#passwords)** êÂ· **[Modos](#creation-modes-and-their-sub-controls)** êÂ· **[Mantenimiento](#maintenance)** êÂ· **[Acceso remoto](#remote-access-reference-remotesh)** êÂ· **[Seguridad](#security-and-privacy)**

</div>

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa en portuguêÂ©s (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-bench-studio-br/

![Bench Studio model catalog](docs/bench-studio-models.png)

Bench Studio reêÂºne **73 rutas seleccionadas de imêÂ¡genes y video en 5 proveedores**, refinamiento de prompts,
controles segêÂºn capacidades, custodia local de archivos y un registro transparente de costos
en una sola interfaz. El mismo sistema estêÂ¡ disponible para Claude, Codex, Cursor
y otros clientes compatibles mediante MCP.

Tus claves permanecen en el servidor de tu mêÂ¡quina. Puedes editar tus prompts antes
de gastar. Tus resultados se guardan tambiêÂ©n localmente. Tus costos se registran en
unidades reales, en lugar de desaparecer en crêÂ©ditos misteriosos.

> [!NOTE]
> Esta es la distribuciêÂ³n pêÂºblica saneada. No incluye historial de generaciêÂ³n,
> archivos subidos, base de datos privada, rutas personales, credenciales ni
> artefactos de compilaciêÂ³n locales. Tu archivo comienza vacêÂ­o.

## Los cinco verbos

Todo lo que normalmente necesitas es un script en la raêÂ­z. Sin banderas que memorizar ni
secuencias que debas ejecutar correctamente.

| Verbo | QuêÂ© hace |
| --- | --- |
| `./instalar.sh` (o `./install.sh`) | Primera instalaciêÂ³n: comprueba Node, instala dependencias, crea `.env` y ejecuta el doctor. Se detiene si falta algêÂºn requisito. |
| `./atualizar.sh` | Todo lo que implica una actualizaciêÂ³n: descarga, instala, recompila, verifica y reinicia. Un solo comando. |
| `./start.sh` / `./start.sh --mobile` | Lo inicia en segundo plano y confirma que realmente estêÂ© activo; tambiêÂ©n inicia la interfaz para telêÂ©fono si lo pides. |
| `./stop.sh` | Detiene las interfaces y el servidor **de este proyecto**, y nada mêÂ¡s en la mêÂ¡quina. |
| `./resolver.sh` | *êÂ«No funciona, êÂ¿y ahora quêÂ©?êÂ»* Comprueba quêÂ© falla realmente, en el orden en que suele fallar, y corrige lo que es seguro corregir. `--so-ver` solo informa. |

AdemêÂ¡s, `./mobile.sh [subir|parar|status]` cuando solo importa la interfaz para
telêÂ©fono: es un proceso independiente de la interfaz de escritorio y se puede
gestionar por separado.

**Por quêÂ© `./atualizar.sh` y no simplemente `npm run update`.** La lêÂ³gica de
actualizaciêÂ³n que se ejecuta es la copia **en disco**, es decir, la anterior.
Una mejora al actualizador solo entra en efecto la *prêÂ³xima* vez que actualizas.
AsêÂ­ fue como una vez un VPS actualizêÂ³ sus archivos y no se reiniciêÂ³: la versiêÂ³n
instalada allêÂ­ todavêÂ­a no sabêÂ­a cêÂ³mo hacerlo. `./atualizar.sh` invierte el orden:
primero descarga y despuêÂ©s ejecuta la lêÂ³gica reciêÂ©n obtenida, asêÂ­ que una pasada
siempre basta.

### Primera actualizaciêÂ³n de una instalaciêÂ³n anterior

Cualquier instalaciêÂ³n anterior a la 1.13.7 se encuentra con esto una sola vez.
El actualizador de esa mêÂ¡quina todavêÂ­a no reinicia y, normalmente, la mêÂ¡quina ya
modificêÂ³ o ensuciêÂ³ algêÂºn archivo al ejecutarse. Desde la carpeta del proyecto:

```bash
git checkout -- stop.sh package-lock.json server/providers/kie.models.json
rm -f nohup.out
./atualizar.sh
./stop.sh && ./start.sh --mobile     # solo hace falta la primera vez
```

A partir de entonces, actualizar esa mêÂ¡quina es solo `./atualizar.sh`.

Si se niega y menciona archivos que no reconoces, ese es justamente el objetivo:
no sobrescribirêÂ¡ tu trabajo. DescêÂ¡rtalos (`git checkout -- <file>`) si no los
modificaste intencionalmente, o usa `git stash` si sêÂ­ lo hiciste.

## InstalaciêÂ³n rêÂ¡pida

Seis scripts en la raêÂ­z cubren todo el ciclo de una instalaciêÂ³n. EjecêÂºtalos en
este orden; cada uno se detiene ante un problema, en vez de dejarte con una interfaz
que se abre pero no responde a nada.

```bash
# 1. obtener el cêÂ³digo
git clone https://github.com/linnoff88-dev/arckhe-bench-studio-br.git
cd bench-studio-br

# 2. instalar ê¢â¬â comprueba Node, instala dependencias, crea .env y ejecuta el doctor
./instalar.sh

# 3. iniciar ê¢â¬â en segundo plano y confirma que los puertos realmente respondan
./start.sh --mobile        # sin --mobile, solo la interfaz de escritorio

# 4. a partir de aquêÂ­, actualizar requiere un solo comando
./atualizar.sh

# cuando algo parezca estar mal
./resolver.sh              # diagnostica y corrige lo que es seguro corregir
./resolver.sh --so-ver     # solo diagnostica, no modifica nada

# detenerlo o gestionar solo la interfaz para telêÂ©fono
./stop.sh
./mobile.sh [subir|parar|status]
```

QuêÂ© garantiza cada uno:

- **`./instalar.sh`** se niega a continuar con Node anterior a 22.5 ê¢â¬âcuando el
  servidor no puede iniciarseê¢â¬â e indica exactamente cêÂ³mo actualizar.
- **`./start.sh`** escribe en `~/bench.log` (`BENCH_LOG` lo sobrescribe), espera
  al puerto y muestra `/api/health`. `authRequired` significa que el servidor
  **estêÂ¡ funcionando** y pide la contraseêÂ±a que configuraste.
- **`./atualizar.sh`** descarga, instala, recompila, verifica y reinicia. Descarga
  *antes* de ejecutar la lêÂ³gica de actualizaciêÂ³n, a propêÂ³sito; consulta
  [Los cinco verbos](#los-cinco-verbos).
- **`./resolver.sh`** comprueba las cosas en el orden en que realmente fallan y
  se detiene en Node si ese es el problema, porque nada mêÂ¡s importa hasta que se
  solucione. Nunca abre un puerto del firewall por ti: la exposiciêÂ³n es decisiêÂ³n tuya.
- **`./stop.sh`** solo afecta los procesos iniciados desde *esta* carpeta.
- **`./mobile.sh`** existe porque la interfaz para telêÂ©fono es un proceso separado. Se
  niega a iniciarse mientras la API no estêÂ© activa, en vez de abrir una pantalla
  sin nada con quêÂ© comunicarse.

Los nombres en inglêÂ©s tambiêÂ©n funcionan ê¢â¬â`install.sh`, `npm run update`, `npm run doctor`
ejecutan el mismo cêÂ³digo por debajoê¢â¬â, pero los scripts de arriba son el procedimiento documentado.

Publicar en la red requiere dos pasos mêÂ¡s, en este orden; consulta
[InstalaciêÂ³n B](#install-b--vps-reachable-from-outside):

```bash
npm run set-password        # la contraseêÂ±a va ANTES de abrir el puerto
./scripts/remote.sh open
```

---

## Antes de empezar: quêÂ© necesitas

- **Node.js 22.5+** (se recomienda 24; el estudio usa `node:sqlite`) y npm.
  No se requiere nada mêÂ¡s para iniciarlo. Comprueba `node -v` **antes** de instalar:
  una instalaciêÂ³n nueva de Ubuntu suele incluir Node 20, y con la versiêÂ³n 20 el
  servidor no puede iniciarse (consulta [Cuando la interfaz se abre, pero no carga nada](#when-the-interface-opens-but-nothing-loads)).
  Para pasar el sistema a Node 24 sin mantener varias versiones instaladas a la vez:

  ```bash
  curl -fsSL https://deb.nodesource.com/setup_24.x | sudo bash -
  sudo apt install -y nodejs
  node -v && npm -v
  ```

  Eso reemplaza el Node del sistema. Para mantener varias versiones instaladas a la
  vez, usa nvm: `nvm install 24 && nvm use 24`. En ambos casos, si instalaste
  `node_modules` con la versiêÂ³n anterior, vuelve a instalarlo: `rm -rf node_modules && npm install`.
- **Un proveedor para generar contenido.** Todos son opcionales y funcionan
  independientemente: si falta una clave, esos modelos quedan marcados como no
  disponibles con el motivo y la soluciêÂ³n, y el estudio sigue iniciando.

| Proveedor | Modelos | Costo | QuêÂ© necesitas |
|---|---|---|---|
| [fal.ai](https://fal.ai/dashboard/keys) | 37 | dêÂ³lares, precios en tiempo real | `FAL_KEY` |
| [Kling](https://klingai.com) | 26 | crêÂ©ditos del plan | `npm i -g @klingai/cli-global && kling login` |
| [Agnes AI](https://apihub.agnes-ai.com) | 4 | cero | `AGNES_API_KEY` |
| [kie.ai](https://kie.ai/api-key) | 4 | crêÂ©ditos | `KIE_API_KEY` |
| [ARCKHêimg](https://github.com/linnoff88-dev/ARCKHêimg) | 2 | cero (tu GPU) | un servidor local en ejecuciêÂ³n |

Opcional, pero vale la pena: una clave de [Google AI Studio](https://aistudio.google.com/apikey)
o [OpenRouter](https://openrouter.ai/keys) para refinar prompts (sin una,
el prompt se envêÂ­a tal cual y Agnes rechaza todo lo que no estêÂ© en inglêÂ©s);
Google Chrome para imprimir PDF; una sesiêÂ³n iniciada en Codex o Claude Code para
crear sitios web y documentos con agentes.

**Luego elige tu camino. Son independientes a propêÂ³sito: sigue uno, de principio a fin.**

| Tu situaciêÂ³n | Ve a |
|---|---|
| Se ejecuta en la mêÂ¡quina que tienes delante | [InstalaciêÂ³n A ê¢â¬â mêÂ¡quina local](#install-a--local-machine) |
| Se ejecuta en un VPS o una mêÂ¡quina a la que accedes por la red | [InstalaciêÂ³n B ê¢â¬â VPS, accesible desde fuera](#install-b--vps-reachable-from-outside) |
| Funciona y quieres que sobreviva a los reinicios | [Mantenerlo en ejecuciêÂ³n](#keep-it-running-systemd) |
| Funciona y quieres actualizarlo | [Actualizar una instalaciêÂ³n existente](#updating-an-existing-install) |

---

## InstalaciêÂ³n A ê¢â¬â mêÂ¡quina local

Para tu propia laptop o computadora de escritorio. No se publica nada en la red:
ambos puertos responden solo en `127.0.0.1`.

```bash
# 0. requisitos, ANTES que nada ê¢â¬â Node 22.5+ es obligatorio
node -v

# 1. cêÂ³digo y dependencias (el clon NO incluye node_modules)
git clone https://github.com/linnoff88-dev/arckhe-bench-studio-br.git
cd bench-studio-br
npm install
npm run doctor          # Node, npm, git, dependencias, .env, puertos, repo ê¢â¬â todo de una vez

# 2. archivo de credenciales (.env estêÂ¡ en gitignore, asêÂ­ que el clon no lo incluye)
cp .env.example .env
#    completa lo que tengas ê¢â¬â o dêÂ©jalo vacêÂ­o y usa despuêÂ©s la pantalla Config

# 3. iniciar
npm run dev
```

Abre **[http://localhost:5200](http://localhost:5200)**. No hay contraseêÂ±a:
hablar con tu propia mêÂ¡quina no deberêÂ­a requerir una.

| Servicio | DirecciêÂ³n |
| --- | --- |
| Studio | `http://localhost:5200` |
| API local | `http://localhost:8787` |
| Resumen de salud y capacidades | `http://localhost:8787/api/health` |

êÂ¿Te falta una clave? El botêÂ³n **Config** (arriba a la derecha) muestra todos los
ajustes ê¢â¬âpresentes o faltantes, el origen del valor y sus êÂºltimos 4 caracteresê¢â¬â,
prueba cada proveedor y escribe `.env` por ti. Consulta [Claves de API](#api-keys-what-is-required-and-how-to-change-them).

Si un puerto estêÂ¡ ocupado, el estudio **falla y lo indica** en vez de cambiar
silenciosamente al siguiente: una segunda interfaz que ningêÂºn firewall permite
es peor que un error claro:

```bash
PORT=8790 BENCH_API_PORT=8790 BENCH_WEB_PORT=5201 npm run dev
```

Eso es toda la instalaciêÂ³n local. Las secciones de abajo son para el caso de red
y no aplican a tu caso.

---

## InstalaciêÂ³n B ê¢â¬â VPS, accesible desde fuera

Los mismos primeros pasos, mêÂ¡s tres que solo importan cuando alguien mêÂ¡s puede
acceder al puerto. Sigue los pasos en orden; ninguno es opcional.

```bash
# 0. PRIMERO NODE. Una instalaciêÂ³n nueva de Ubuntu incluye Node 20 y el servidor no puede iniciarse con esa versiêÂ³n.
node -v                                   # se requiere 22.5+; se recomienda 24
#    Si es anterior, reemplaza el Node del sistema (el camino mêÂ¡s simple, una sola versiêÂ³n):
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo bash -
sudo apt install -y nodejs
node -v && npm -v
#    êÂ¿Necesitas varias versiones instaladas a la vez? nvm install 24 && nvm use 24
#    (despuêÂ©s lee la nota sobre PATH de systemd en "Mantenerlo en ejecuciêÂ³n")

# 1. cêÂ³digo y dependencias
git clone https://github.com/linnoff88-dev/arckhe-bench-studio-br.git
cd bench-studio-br

# 2. instalar y comprobar todos los requisitos ê¢â¬â se detiene ante cualquier problema
./instalar.sh

# 3. credenciales
cp .env.example .env      # completa tus claves; ELIMINA las lêÂ­neas para las que
                          # no tengas clave ê¢â¬â una clave declarada pero vacêÂ­a
                          # falla como "invalid credentials", y te lleva a
                          # buscar el problema equivocado

# 4. CONTRASEêâA, antes de abrir el puerto ê¢â¬â este orden importa; consulta abajo
npm run set-password

# 5. publicar la interfaz + regla del firewall
./scripts/remote.sh open

# 6. iniciarlo para que siga activo cuando termine tu sesiêÂ³n SSH
./start.sh --mobile        # en segundo plano, espera los puertos e informa quêÂ© respondiêÂ³

# 7. verificar ê¢â¬â primero la mêÂ¡quina, despuêÂ©s el navegador
./scripts/remote.sh status
ss -tlnp | grep 5200                      # debe mostrar 0.0.0.0:5200
curl -s localhost:8787/api/health         # {"ok":true,...} o authRequired
grep -c "\[server\]" ~/bench.log          # cero = el servidor nunca se iniciêÂ³
```

Sobre el paso 7: `authRequired` significa que el **servidor estêÂ¡ funcionando** y
pide la contraseêÂ±a que configuraste en el paso 4. Lo que no estêÂ¡ bien es tener
cero lêÂ­neas `[server]` en el registro: significa que solo se iniciêÂ³ Vite, la
interfaz se abrirêÂ¡ y todas las llamadas `/api/` fallarêÂ¡n con `ECONNREFUSED`. Ve a
[Cuando la interfaz se abre, pero no carga nada](#when-the-interface-opens-but-nothing-loads).

El paso 6 debe mostrar `0.0.0.0:5200`. Si muestra `127.0.0.1:5200`, la interfaz
no detectêÂ³ `BENCH_WEB_HOST`: actualiza primero (consulta
[Actualizar](#updating-an-existing-install)); una versiêÂ³n anterior a 2026-08-18
tenêÂ­a ese error y `remote.sh` podêÂ­a indicar OPEN mientras el socket seguêÂ­a local.

DespuêÂ©s abre `http://<your-ip>:5200` en tu navegador.

**Por quêÂ© la contraseêÂ±a va antes que el puerto.** Solo se puede configurar desde
la propia mêÂ¡quina: `POST /api/config/password` responde 403 a cualquier solicitud
que no venga de loopback, tenga sesiêÂ³n o no. Eso impide que quien encuentre un
puerto abierto establezca su propia contraseêÂ±a y te deje fuera. Una vez abierto
el puerto, ya no se puede cerrar esa brecha desde el otro lado: por eso la
instalaciêÂ³n es el momento. `remote.sh open` te ofrece configurarla y te indica
claramente si la rechazas. Las reglas completas estêÂ¡n en [ContraseêÂ±as](#passwords).

**QuêÂ© se mantiene privado.** Solo se expone la interfaz (5200). La API (8787) ê¢â¬â
el puerto que escribe archivos y gasta dineroê¢â¬â permanece en loopback. La opciêÂ³n
explêÂ­cita para desactivarlo es `BENCH_API_HOST=0.0.0.0`, y deberêÂ­as tener un motivo.

**Para volver a cerrarlo**, cuando termine la prueba:

```bash
./scripts/remote.sh close
# despuêÂ©s reinicia el estudio para cerrar realmente el socket abierto
```

Lee [Dejarlo en ejecuciêÂ³n de forma segura](#leaving-it-up-safely) antes de
dejarlo activo mêÂ¡s de una tarde: el trêÂ¡fico es HTTP sin cifrar y se puede leer
durante el trêÂ¡nsito, hasta que algo delante de êÂ©l termine TLS.

---

## Mantenerlo en ejecuciêÂ³n (systemd)

Las dos instalaciones anteriores dejan un proceso que iniciaste manualmente.
Sobrevive al fin de tu sesiêÂ³n SSH (gracias a `setsid nohup`), pero **no a un
reinicio**, y `systemctl restart bench-studio` falla con *Unit not found* porque
este proyecto no instala ningêÂºn servicio. Un script lo crea:

```bash
./scripts/install-service.sh
```

Escribe `/etc/systemd/system/bench-studio.service`, recarga systemd, elimina
cualquier proceso que todavêÂ­a use el puerto y habilita e inicia la unidad. Ejecuta
el estudio como el **propietario del repositorio**, en lugar de como quien escribiêÂ³
`sudo`, y fija el directorio de Node en el `PATH` de la unidad: el `PATH` de systemd
es mêÂ­nimo y, sin esto, Node instalado con nvm falla con `npm: command not
found` en un lugar donde solo el journal te lo indicarêÂ­a.

```bash
sudo systemctl restart bench-studio    # ahora ya existe
sudo journalctl -u bench-studio -f     # registros
./scripts/install-service.sh --print   # ver la unidad sin instalarla
./scripts/install-service.sh --remove  # deshabilitarla y eliminarla
```

## La interfaz para telêÂ©fono (puerto 5300)

Una segunda interfaz, deliberadamente sencilla, para telêÂ©fono. **No** vuelve a
implementar el estudio: se comunica con la misma API en 8787, mediante las mismas
rutas que usa la versiêÂ³n de escritorio. No se modificêÂ³ nada en `src/` para crearla
ni se aêÂ±adiêÂ³ ninguna ruta al servidor: si funciona en escritorio, aquêÂ­ tambiêÂ©n.

```bash
npm run mobile        # http://<your-lan-ip>:5300
npm run build:mobile  # compilaciêÂ³n estêÂ¡tica en dist-mobile/
```

En un VPS nginx la sirve en **`/m`** en el mismo dominio, junto a la versiêÂ³n de
escritorio; consulta [ProducciêÂ³n](#production-two-steps-and-what-each-one-buys-you).
Sin un segundo puerto ni un segundo certificado.

Dos pantallas, y nada mêÂ¡s. **Crear**: modo (con sus controles secundarios), imagen o
video, proveedor, modelo, prompt, refinar, adjuntar desde la galerêÂ­a o cêÂ¡mara, el
precio antes de confirmar y un botêÂ³n grande para generar. **GalerêÂ­a**: 30 resultados
a la vez con la opciêÂ³n êÂ«cargar mêÂ¡sêÂ», filtros por tipo, proveedor y modelo, y toque
para abrir en pantalla completa.

Lo que deliberadamente no incluye: el catêÂ¡logo de modelos, proyectos ni configuraciêÂ³n.
Se quedan en escritorio, donde hay espacio.

Conviene conocer tres decisiones, porque cada una surgiêÂ³ de algo que fallêÂ³ durante
las pruebas:

- **La cuadrêÂ­cula nunca monta un `<video>`.** Treinta reproductores precargando
  metadatos congelaban incluso un navegador de escritorio, y en un telêÂ©fono
  tambiêÂ©n consumirêÂ­an el plan de datos solo para mostrar miniaturas. Las
  miniaturas de video son marcadores de posiciêÂ³n; el archivo solo se descarga
  cuando lo tocas.
- **Los modelos que requieren una imagen bajan al final de la lista**, salvo que
  hayas adjuntado una o estêÂ©s en modo Reframe, donde la imagen *es* la entrada.
  La primera versiêÂ³n elegêÂ­a de forma predeterminada un modelo de ediciêÂ³n sin
  nada que editar, y la solicitud simplemente quedaba colgada.
- **Se vincula a `0.0.0.0` de forma predeterminada**, a diferencia de la interfaz
  de escritorio. Una interfaz mêÂ³vil que solo responde en loopback no sirve:
  el telêÂ©fono nunca es la mêÂ¡quina que ejecuta el estudio. `BENCH_MOBILE_HOST` lo
  sobrescribe.

### Instalarlo en el telêÂ©fono (PWA)

Todo estêÂ¡ listo: manifiesto, iconos y un service worker que solo guarda en cachêÂ©
la estructura bêÂ¡sica. Nunca se guarda en cachêÂ© nada de `/api`, `/media`, `/inputs`,
`/previews` ni `/projects`: un registro desactualizado mostrarêÂ­a una galerêÂ­a antigua
como si estuviera al dêÂ­a.

Pero **para instalarlo se necesita HTTPS**, y ahêÂ­ es donde muchos tropiezan. Chrome
solo ofrece la opciêÂ³n êÂ«InstalarêÂ» en un contexto seguro: HTTPS o `localhost`.
Acceder al estudio en `http://192.168.1.x:5300` no cumple ninguna de esas
condiciones, asêÂ­ que el service worker nunca se registra y no aparece la opciêÂ³n.
Por eso el worker solo se registra en compilaciones de producciêÂ³n: en desarrollo
guardarêÂ­a mêÂ³dulos desactualizados en cachêÂ© y harêÂ­a parecer que Vite no funciona.

| DêÂ³nde lo abres | QuêÂ© obtienes |
| --- | --- |
| `http://<lan-ip>:5300` (dev) | Funciona plenamente. Sin instalaciêÂ³n ni uso sin conexiêÂ³n. |
| `http://localhost:5300` en la propia mêÂ¡quina | Se puede instalar; êÂºtil para verificar la PWA. |
| `https://your.domain/m` (VPS, paso 2) | Se puede instalar en el telêÂ©fono, estructura bêÂ¡sica disponible sin conexiêÂ³n e icono propio. |
| iPhone con HTTP sin cifrar | *Agregar a pantalla de inicio* sigue funcionando: icono y pantalla completa, pero sin service worker. |

AsêÂ­ que, si quieres instalarla de verdad en un telêÂ©fono, ponla detrêÂ¡s de nginx,
como en el paso 2. Un têÂºnel (cloudflared, ngrok) o Tailscale tambiêÂ©n proporciona
un origen HTTPS vêÂ¡lido si quieres probarla antes de configurar un dominio.

## ProducciêÂ³n: dos pasos y lo que te aporta cada uno

Todo lo anterior ejecuta `npm run dev`: un servidor de **desarrollo** publicado
en la red. Funciona, pero ese servidor no se diseêÂ±êÂ³ para eso. Pasar a producciêÂ³n
requiere dos pasos y puedes detenerte despuêÂ©s del primero.

### Paso 1 ê¢â¬â el mismo comando, bajo systemd

```bash
./scripts/install-service.sh
```

Esto te permite iniciar al arrancar, **reiniciar automêÂ¡ticamente si falla** y
consultar los registros con `journalctl`, en vez de depender de un `~/bench.log`
que nadie rota. Se acabêÂ³ `setsid nohup`. Sigue siendo el servidor de desarrollo
de Vite: este paso soluciona *êÂ«se cayêÂ³ y nadie lo notêÂ³êÂ»*, y nada mêÂ¡s. Si el estudio
solo necesita permanecer activo mientras lo pruebas, detente aquêÂ­.

### Paso 2 ê¢â¬â un artefacto compilado detrêÂ¡s de nginx, con TLS

Dos scripts, en este orden:

```bash
./scripts/production-build.sh                                    # 1. compilar + cambiar la unidad
./scripts/production-nginx.sh --domain your.domain --email you@your.domain   # 2. nginx + certificado
```

`production-build.sh` ejecuta el doctor, compila **ambas** interfaces ê¢â¬â`dist/`
para escritorio y `dist-mobile/` para telêÂ©fono, esta êÂºltima con la base `/m/`
para resolver sus recursos bajo esa rutaê¢â¬â y cambia la unidad de systemd para
ejecutar `npm run server`, solo la API. **Entre ambos scripts, la interfaz queda
fuera de servicio a propêÂ³sito**: la aplicaciêÂ³n Express sirve `/media`, `/inputs`,
`/previews` y `/projects`, pero nunca `dist/`. Alguien debe servir esos archivos
y ese alguien es nginx.

`production-nginx.sh` escribe la configuraciêÂ³n del sitio, recarga nginx, abre
los puertos 80/443, cierra el 5200 y ejecuta certbot. El sitio sirve la versiêÂ³n
de escritorio en `/`, la interfaz para telêÂ©fono en `/m` (y redirige `/m` a `/m/`)
y envêÂ­a `/api`, `/media`, `/inputs`, `/previews` y `/projects` al proceso Node.
Hay tres detalles deliberados y fêÂ¡ciles de configurar mal manualmente: `/m/` usa
`alias`, no `root`; con `root` nginx buscarêÂ­a `dist-mobile/m/...` y responderêÂ­a
404 a todo. `/m/sw.js` se sirve con `no-store`, o una versiêÂ³n nueva de la aplicaciêÂ³n
quedarêÂ­a atrapada detrêÂ¡s del service worker de ayer. El telêÂ©fono comparte el
certificado y la API de escritorio, asêÂ­ que no hace falta abrir un segundo puerto.
Dos valores de esa configuraciêÂ³n son deliberados: se permiten cargas de hasta
128 MB (nginx tiene un lêÂ­mite predeterminado de 1 MB, que rechazarêÂ­a una imagen
de referencia normal con un 413 que parece un error del estudio) y el proxy espera
hasta 15 minutos (el lêÂ­mite predeterminado de 60s cortarêÂ­a una generaciêÂ³n de video
activa con un 504). RevêÂ­salo primero con `--print`, que no escribe nada.

**Lo que aporta realmente el paso 2, en orden de importancia:**

1. **HTTPS.** Actualmente el trêÂ¡fico es HTTP sin cifrar: tu contraseêÂ±a del estudio y
   todo lo que escribas se puede leer durante el trêÂ¡nsito. En un VPS pêÂºblico, este
   argumento basta por sêÂ­ solo.
2. **Menos exposiciêÂ³n.** El servidor de desarrollo entrega el cêÂ³digo fuente y los
   mapas de cêÂ³digo; la compilaciêÂ³n sirve un paquete minificado. Menos superficie de
   ataque y menos memoria inactiva.
3. **PêÂ¡ginas mêÂ¡s rêÂ¡pidas.** Un paquete con hash, comprimido y guardado en cachêÂ© por nginx,
   en vez de mêÂ³dulos servidos uno por uno.
4. **Comportamiento predecible.** Lo que estêÂ¡ activo es un artefacto fijo que solo
   cambia cuando têÂº lo indicas, en lugar de un servidor que observa tus archivos.

**Lo que cuesta.** Cada actualizaciêÂ³n ahora requiere una nueva compilaciêÂ³n:
`npm run update` la hace por ti cuando existe `dist/` (o `dist-mobile/`), pero
si compilas manualmente, recuerda hacerlo o el navegador seguirêÂ¡ mostrando el
paquete antiguo. TambiêÂ©n tendrêÂ¡s que mantener una configuraciêÂ³n de nginx y un
certificado; a cambio, pierdes la recarga en vivo, que en un servidor es una ventaja.

TLS requiere un **dominio que apunte a la mêÂ¡quina**: Let's Encrypt no emite
certificados para una IP sin dominio. Si no tienes uno, ejecuta con `--no-tls` y
ten presente que la contraseêÂ±a seguirêÂ¡ viajando sin cifrar.

Para volver atrêÂ¡s, usa un comando: `./scripts/install-service.sh --serve dev`.

## Actualizar una instalaciêÂ³n existente

**Un comando, independientemente de cêÂ³mo inicies el estudio:**

```bash
cd bench-studio-br
./atualizar.sh
```

Usa `./atualizar.sh`, no ejecutes `npm run update` directamente. La lêÂ³gica que se
ejecuta es la copia **en disco**, es decir, la anterior; por lo tanto, una mejora
al actualizador solo entrarêÂ­a en efecto la *prêÂ³xima* vez. `./atualizar.sh` primero
descarga y luego ejecuta la lêÂ³gica reciêÂ©n obtenida, por eso una pasada siempre
basta. (TambiêÂ©n elimina automêÂ¡ticamente los archivos que la mêÂ¡quina reescribe y
el `nohup.out` que, de otro modo, bloquearêÂ­an `git pull` con un mensaje que
asusta a cualquiera que solo querêÂ­a actualizar).

Esa es toda la actualizaciêÂ³n. El proceso:

1. descarta los dos archivos que la mêÂ¡quina reescribe automêÂ¡ticamente:
   `server/providers/kie.models.json` (el servidor reescribe `generated_at` en
   cada inicio) y `package-lock.json` (npm install), ademêÂ¡s de los resultados
   de compilaciêÂ³n (`dist/`, `dist-mobile/`, `node_modules/`), que vuelve a generar;
2. solo avanza mediante fast-forward, nunca hace merge;
3. reinstala dependencias si cambiêÂ³ `package.json` o falta `node_modules`;
4. vuelve a compilar `dist/` y `dist-mobile/` si existen; en producciêÂ³n, el navegador
   recibe el paquete compilado, asêÂ­ que omitir este paso deja en pantalla la aplicaciêÂ³n
   de ayer;
5. ejecuta `npm run doctor`;
6. **reinicia** y vuelve exactamente a lo que estaba en ejecuciêÂ³n: el servicio de
   systemd, si existe; de lo contrario, `stop.sh` + `start.sh`. Si la interfaz
   estaba publicada en la red, vuelve a estar publicada, y la interfaz para telêÂ©fono
   tambiêÂ©n vuelve si estaba activa.

Si tienes cualquier otro cambio local, el proceso **se detiene y te muestra los
archivos** en vez de sobrescribirlos: `git stash`, actualiza y luego `git stash pop`.
Usa `--no-restart` (`npm run update -- --no-restart`) para actualizar los archivos
sin tocar el proceso activo.

El paso 6 existe porque omitirlo es la forma mêÂ¡s segura de concluir que una
soluciêÂ³n no funcionêÂ³: cêÂ³digo nuevo en disco, cêÂ³digo antiguo en memoria.

Un `git pull` normal tambiêÂ©n funciona, pero en una mêÂ¡quina que ya ejecutêÂ³ el
estudio suele abortar con *êÂ«local changes would be overwrittenêÂ»* en esos mismos
dos archivos; `npm run update` se ocupa de eso.

```bash
# equivalente manual, si prefieres ver cada paso
git checkout -- package-lock.json server/providers/kie.models.json
git pull
npm install       # no hace nada si nada cambiêÂ³
npm run build     # en la prêÂ¡ctica no hace nada si nunca sirves dist/
npm run doctor    # confirma que la mêÂ¡quina siga cumpliendo los requisitos
```

DespuêÂ©s reinêÂ­cialo **de la misma forma en que lo iniciaste**. Este proyecto no
instala ningêÂºn servicio, asêÂ­ que `systemctl restart bench-studio` solo funciona
si creaste esa unidad por tu cuenta; consulta *Ejecutarlo como servicio* en
Mantenimiento. Si lo iniciaste manualmente:

```bash
pkill -f 'server/server.mjs'   # detiene el estudio (servidor + interfaz)
npm run dev                    # o el comando que uses para mantenerlo activo
```

êÂ¿No sabes cêÂ³mo estêÂ¡ en ejecuciêÂ³n? Esto te lo indica:

```bash
ps -o pid,lstart,args -p $(pgrep -f 'server/server.mjs') 2>/dev/null
systemctl list-units --type=service | grep -i bench   # si no muestra nada, no hay unidad
```

Por quêÂ© `npm run build` aparece en la lista aunque la mayorêÂ­a use `npm run dev`:
`dist/` no estêÂ¡ versionado, asêÂ­ que `git pull` nunca actualiza un sitio que se sirve
precompilado. Ejecutar la compilaciêÂ³n cuando no hace falta cuesta tres segundos
y deja una carpeta sin usar; omitirla cuando sêÂ­ hacêÂ­a falta deja la interfaz
congelada en la versiêÂ³n anterior mientras el servidor se actualiza por debajo.
Parece un error, pero no lo es. Compilar siempre es el error mêÂ¡s barato.

*(Si de todos modos quieres saberlo: si el comando que mantiene activo el estudio es
`npm run dev`, Vite sirve el cêÂ³digo fuente y no hace falta compilar. Si un servidor web
responde en el puerto 80/443 y reenvêÂ­a solicitudes al estudio, sirve `dist/` y la
compilaciêÂ³n es obligatoria.)*

**Un cambio puede afectar una instalaciêÂ³n existente:** la API ahora se vincula a
loopback de forma predeterminada (`BENCH_API_HOST`). Antes escuchaba en todas las
interfaces, lo que significaba que publicar la interfaz tambiêÂ©n publicaba el
puerto 8787, el que escribe archivos y gasta dinero. Esto no afecta a un proxy
inverso en la misma mêÂ¡quina que se comunica con `127.0.0.1:8787`. Cualquier acceso
al 8787 desde otro host dejarêÂ¡ de funcionar; la opciêÂ³n explêÂ­cita para desactivarlo
es `BENCH_API_HOST=0.0.0.0` en `.env`.

`server/capabilities.json` estêÂ¡ versionado, pero no requiere pasos manuales:
se reconstruye automêÂ¡ticamente cuando cambian las entradas declaradas de un
modelo. DespuêÂ©s de reiniciar en una mêÂ¡quina accesible desde fuera, `./scripts/remote.sh status`
te indica en una lêÂ­nea si el puerto estêÂ¡ abierto, en quêÂ© direcciêÂ³n, con o sin
contraseêÂ±a y si el firewall estêÂ¡ activo.

### Cambios recientes

| êÂrea | Cambio |
| --- | --- |
| Cuadros de referencia | Los modelos que aceptan un primer y êÂºltimo cuadro ahora muestran dos selectores con nombre y nêÂºmero, en vez de una lista anêÂ³nima: 10 rutas, incluida la de Kling (`--tailImage`, una opciêÂ³n del lado de la CLI que nunca aparece en `who_am_i`). |
| Selector de modelos | Filtra por proveedor; la bêÂºsqueda ya no cancela el filtro de resultados: los tres criterios se combinan y aparece una salida cuando la lista queda vacêÂ­a. Cambiar entre imagen y video ya no cierra el panel, y la lista se abre desplazada hasta el modelo en uso. |
| Capacidad | Cada modelo indica quêÂ© acepta antes de adjuntar: *1 imagen de referencia*, *hasta 10*, *primer + êÂºltimo cuadro*. Se obtiene del esquema del endpoint, no de una lista escrita manualmente. |
| Costo | Una unidad de facturaciêÂ³n desconocida ya no cuenta como una unidad. Seedance 2.5 cobra en êÂ«1000 tokensêÂ» y antes mostraba un precio fijo de $0.0214 tanto para un clip de 5s como para uno de 30s; ahora se indica que no se puede cotizar y se muestra claramente el precio por unidad. |
| Archivos adjuntos | Las referencias de `/previews` o `/projects` llegaban al proveedor como una ruta sin procesar (`image must be a public http(s) URL`). Ahora se resuelven las cuatro rutas estêÂ¡ticas, y si una no se puede resolver, falla aquêÂ­ e indica el archivo faltante. |
| Errores | La CLI de Kling escribe todos los errores en stderr y deja stdout vacêÂ­o. Ese flujo se descartaba, asêÂ­ que todos los errores se mostraban como êÂ«session expiredêÂ». Ahora se captura y se muestra. |
| Acceso remoto | `scripts/remote.sh`, las secciones anteriores y `docs/ACESSO-REMOTO.md`. Ya no se anuncia que el estudio publicado *con* una contraseêÂ±a carece de autenticaciêÂ³n. |
| CatêÂ¡logo | Sin miniaturas de muestra; encabezados de secciêÂ³n mêÂ¡s grandes, un color por ruta; filtros y controles para todo el catêÂ¡logo separados. |

## Claves de API: quêÂ© se necesita y cêÂ³mo cambiarlas

**No es necesario tenerlas todas.** El estudio se inicia con lo que haya y el
catêÂ¡logo explica quêÂ© no estêÂ¡ disponible y por quêÂ©. Para generar cualquier cosa
necesitas **uno** de estos cinco proveedores; todo lo demêÂ¡s es complementario.

| Quieresê¢â¬Â¦ | MêÂ­nimo |
| --- | --- |
| Iniciar el estudio, explorar el catêÂ¡logo y usar MCP | solo Node |
| Generar imêÂ¡genes o video con la configuraciêÂ³n êÂºtil mêÂ¡s econêÂ³mica | `AGNES_API_KEY` (nivel gratuito; solo prompts en inglêÂ©s) |
| Generar con el catêÂ¡logo mêÂ¡s amplio | `FAL_KEY` (37 rutas, facturaciêÂ³n en dêÂ³lares) |
| Generar en tu propia GPU | un [ARCKHêimg](https://github.com/linnoff88-dev/ARCKHêimg) activo en `ARCKHêIMG_URL` |
| Refinar y traducir prompts | `GOOGLE_API_KEY` **o** `OPENROUTER_API_KEY` |
| Usar la ruta propia de Kling | ninguna clave: `npm i -g @klingai/cli-global && kling login` |

Vale la pena explicar el refinamiento de prompts: sin ningêÂºn refinador, tu idea
se envêÂ­a tal cual y Agnes rechaza directamente el portuguêÂ©s. Es opcional en el
cêÂ³digo, pero en la prêÂ¡ctica casi obligatorio.

`.env.example` documenta las 17 variables: quêÂ© habilita cada una, cêÂ³mo se factura
y dêÂ³nde crearla. Es la referencia; esta tabla solo muestra el camino mêÂ¡s corto.

### Tres maneras de definir una clave, un orden de precedencia

```
exportada en tu shell   >   .env del proyecto   >   ~/.env
```

Por eso la pantalla Config advierte sobre valores *enmascarados*: escribir una clave
en `.env` no cambia nada si tu shell ya la exporta; debes reiniciar sin esa
exportaciêÂ³n. Un guardado que no hace nada en silencio es peor que una negativa.

1. **La pantalla Config** (botêÂ³n arriba a la derecha): muestra todas las variables,
   si estêÂ¡n presentes, de dêÂ³nde viene el valor y sus êÂºltimos 4 caracteres; prueba
   cada proveedor y escribe `.env` por ti con permisos `600`. Nunca muestra el valor
   y solo acepta escrituras desde la mêÂ¡quina donde se ejecuta el estudio.
2. **`.env` en el proyecto**: ejecuta `cp .env.example .env` y luego edêÂ­talo. Este es
   el archivo que escribe la pantalla Config y el que modifica `remote.sh`.
3. **Exportada en el shell**: êÂºtil para una ejecuciêÂ³n puntual o cuando un gestor de
   secretos la inyecta:
   ```bash
   FAL_KEY=... npm run dev
   ```

### Rotar o reemplazar una clave

```bash
# 1. cambiar el valor (pantalla Config o editar .env)
# 2. reiniciar: las claves se leen al arrancar
# reinicia el estudio como sea que lo ejecutes (consulta Actualizar una instalaciêÂ³n existente)
# 3. confirmar desde la mêÂ¡quina
curl -s localhost:8787/api/health | head
```

La pantalla Config incluye un botêÂ³n **Test** para cada proveedor. Hace una llamada
real e informa quêÂ© respuesta recibiêÂ³; es la forma mêÂ¡s rêÂ¡pida de distinguir una
clave incorrecta de un saldo vacêÂ­o. La falta de una clave o una clave invêÂ¡lida
no rompe el estudio: los modelos de ese proveedor quedan marcados como no
disponibles, con el motivo y la soluciêÂ³n, y el resto sigue funcionando.

Para eliminar una clave, sigue los mismos pasos: borra el campo o la lêÂ­nea,
reinicia y esos modelos volverêÂ¡n a estar no disponibles.

### Kling es la excepciêÂ³n

Se autentica mediante OAuth con su propia CLI, no con una clave en `.env`:

```bash
npm i -g @klingai/cli-global
kling login
node server/providers/kling_sync.mjs   # vuelve a leer la lista de modelos de la cuenta
```

El token estêÂ¡ en `~/.kling/`. Si la sesiêÂ³n vence, las generaciones fallan con el
mensaje de la CLI y `kling login` lo resuelve.

## ContraseêÂ±as

El estudio se distribuye **sin contraseêÂ±a**, a propêÂ³sito: hablar con tu propia
mêÂ¡quina no deberêÂ­a requerir iniciar sesiêÂ³n. Esta secciêÂ³n aplica desde el momento
en que deja de ser solo tu mêÂ¡quina.

```bash
npm run set-password              # establecer o reemplazar; tiene efecto inmediato
npm run set-password -- --remove  # eliminar
```

- **Solo puede ejecutarse en la propia mêÂ¡quina**, desde el teclado o por SSH.
  `POST /api/config/password` responde 403 a cualquier solicitud que no venga de
  loopback, tenga sesiêÂ³n o no. No es un descuido, sino una medida de protecciêÂ³n:
  impide que quien encuentre un puerto abierto establezca una contraseêÂ±a propia
  y deje afuera al propietario. La pantalla Config lo explica en vez de mostrar
  un campo inactivo.
- **Se guarda como un hash scrypt** en `BENCH_PASSWORD`. Nadie puede leer tu
  contraseêÂ±a desde `.env`.
- **No hace falta reiniciar** para establecerla o cambiarla. Todas las demêÂ¡s
  sesiones se cierran de inmediato.
- **êÂ¿La olvidaste?** Elimina la lêÂ­nea `BENCH_PASSWORD` de `.env` y reinicia. Esta
  recuperaciêÂ³n existe a propêÂ³sito: quien tiene ese archivo ya tiene las claves
  de los proveedores que contiene, asêÂ­ que proteger la contraseêÂ±a mêÂ¡s que el
  archivo donde estêÂ¡ no protegerêÂ­a nada.
- **EstablêÂ©cela antes de abrir el puerto**, no despuêÂ©s; consulta el orden en la
  siguiente secciêÂ³n. `./scripts/remote.sh open` te ofrece hacerlo y te indica
  claramente si lo rechazas.

La contraseêÂ±a protege la API y tus archivos generados. La estructura de la
interfaz sigue disponible para quien acceda al puerto, pero sin una sesiêÂ³n no
muestra nada. Ocultar tambiêÂ©n esa estructura es tarea de un proxy inverso, no
de este proceso.

## Modos de creaciêÂ³n y sus controles secundarios

La pestaêÂ±a **Modes** permite editar cêÂ³mo redacta prompts el estudio, sin tocar el cêÂ³digo.

Un modo tiene dos partes, que se incorporan a la solicitud en momentos distintos:

```
tu idea original ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                                           ê¢âÅê¢ââ¬ê¢âÂº refinador ê¢ââ¬ê¢âÂº prompt final ê¢ââ¬ê¢âÂº modelo
brief ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂº instrucciêÂ³n del sistema ê¢ââ¬ê¢âË                   ê¢âÂ²
                                                               ê¢ââ
controles secundarios ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂº "Creative direction: ..." ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
```

- **El brief nunca aparece en el prompt.** Es la instrucciêÂ³n que recibe el
  *refinador*: la regla para reescribir tu idea. EscrêÂ­bela como una directriz
  (êÂ«mantêÂ©n un creador, un producto y un entornoêÂ»), no como una descripciêÂ³n de escena.
- **Los controles secundarios sêÂ­ aparecen literalmente.** Cada uno aporta
  `field: value` y el conjunto se agrega como `Creative direction: creator: a woman in her 20s;
  setting: a real home setting.` Por eso los valores de fêÂ¡brica estêÂ¡n en inglêÂ©s:
  el modelo los lee. Solo se traduce la etiqueta. En un modo creado por ti,
  tanto la etiqueta como el valor son texto tuyo, en el idioma que uses.

### Editar, ocultar y restaurar

Todos los modos se pueden editar, **incluidos los siete de fêÂ¡brica** (Freeform, UGC,
Unboxing, Hyper Motion, TV Spot, Product Still, Ad with Headline):

| AcciêÂ³n | QuêÂ© sucede |
| --- | --- |
| **Editar** un modo de fêÂ¡brica | tu versiêÂ³n se superpone como una modificaciêÂ³n; el original permanece intacto en el cêÂ³digo |
| **Ocultar** un modo de fêÂ¡brica | desaparece de la barra de creaciêÂ³n y pasa a *Hidden* en la pestaêÂ±a Modes; no se elimina nada |
| **Restaurar** | deshace tanto la ediciêÂ³n como la ocultaciêÂ³n con un solo clic |
| **Eliminar** un modo creado por ti | lo elimina de verdad |

Todo lo que cambias se guarda en `data/modes.json`. Si eliminas ese archivo, el
estudio vuelve a su estado de fêÂ¡brica, independientemente de cuêÂ¡nto lo hayas cambiado.

### êÂ¿CuêÂ¡ntos controles secundarios puede tener un modo?

**No hay lêÂ­mite.** Unboxing viene con tres (`view`, `surface`, `moment`) y UGC
con cuatro, pero eso es una decisiêÂ³n editorial, no un lêÂ­mite: agrega tantos
campos como quieras a cualquier modo, incluidos los de fêÂ¡brica, y tantas
opciones como quieras en cada uno. Todo es texto libre.

Conviene saber dos cosas antes de agregar diez:

- Cada valor seleccionado termina en el prompt. Quince campos generan un
  pêÂ¡rrafo de indicaciones que compite con tu propia idea por la atenciêÂ³n del
  modelo; por eso los modos de fêÂ¡brica se limitan a tres o cuatro, no porque
  fuera imposible agregar mêÂ¡s.
- Un campo sin opciones se descarta al guardar: un selector sin opciones solo
  serêÂ­a un control inactivo en pantalla.

En el editor, cada opciêÂ³n ocupa **su propia lêÂ­nea**: escrêÂ­bela, presiona Enter y
ya estarêÂ¡ lista la siguiente lêÂ­nea vacêÂ­a. Antes todas las opciones iban en un
solo campo separadas por comas, lo que hacêÂ­a imposible incluir una coma dentro
de un valor. `de cima, mêÂ£os abrindo` es una indicaciêÂ³n vêÂ¡lida que antes se dividêÂ­a en dos.

## Cuando la interfaz se abre, pero no carga nada

El êÂºnico fallo que parece un problema de red, pero no lo es. El sêÂ­ntoma: la pêÂ¡gina
responde en `:5200` y **todas** las llamadas `/api/` fallan con `ECONNREFUSED` en
el registro del proxy de Vite.

`npm run dev` inicia el servidor y Vite en paralelo. Cuando el servidor falla,
Vite sigue iniciêÂ¡ndose, asêÂ­ que la interfaz se abre pero no tiene con quêÂ©
comunicarse. Casi siempre la causa es Node: la base de datos importa
`node:sqlite`, que solo existe desde Node 22.5, y con Node 20 el proceso termina
de inmediato con `ERR_UNKNOWN_BUILTIN_MODULE`.

```bash
node -v                              # si es anterior a 22.5, esa es la respuesta
grep -c "\[server\]" ~/bench.log     # cero lêÂ­neas del servidor = nunca se iniciêÂ³
```

Desde la versiêÂ³n 1.6.4, `npm run dev` se niega a iniciar con una versiêÂ³n antigua
de Node e indica quêÂ© instalar, en vez de terminar con un stack trace. Si tienes
la versiêÂ³n silenciosa, actualiza Node como se indica en [quêÂ© necesitas](#before-anything-what-you-need).

### Antes de depurar nada: quêÂ© mêÂ¡quina y quêÂ© puerto

La mayor parte del tiempo perdido en un VPS no se debe a un error: se pierde
depurando el host equivocado. Siempre empieza con estas dos comprobaciones:

```bash
hostname            # êÂ¿es esta la mêÂ¡quina que realmente sirve el estudio?
curl -s ifconfig.me # êÂ¿es esta la IP a la que resuelve tu dominio?
```

Si tienes mêÂ¡s de un servidor, es muy posible actualizar uno, reiniciarlo,
verificarlo y estar mirando el otro en el navegador durante todo el proceso.
Confirma la versiêÂ³n mediante el **proceso en ejecuciêÂ³n**, nunca mediante los archivos:

```bash
curl -s localhost:8787/api/health   # {"ok":true,"version":"ê¢â¬Â¦"}  o authRequired
```

`authRequired` significa que el servidor estêÂ¡ funcionando y pide la contraseêÂ±a que configuraste.

**Un dominio que resuelve a otra mêÂ¡quina no puede obtener un certificado.**
Let's Encrypt valida accediendo a la IP a la que resuelve el dominio. Si
`dig +short your.domain` no coincide con `curl -s ifconfig.me` en la mêÂ¡quina del
estudio, `production-nginx.sh` fallarêÂ¡ durante el paso de certbot, y ninguna
bandera puede resolverlo. Corrige primero el registro DNS o apunta un subdominio
nuevo a la mêÂ¡quina correcta; eso no afecta lo que ya funciona.

### La interfaz para telêÂ©fono no responde

Es un **proceso separado** del de escritorio. Actualizar, reiniciar o abrir la
versiêÂ³n de escritorio no dice nada sobre ella.

```bash
ss -tlnp | grep -E '5200|5300'   # êÂ¿estêÂ¡ 5300 presente y en 0.0.0.0, no en 127.0.0.1?
```

- **No hay nada en 5300**: nunca se iniciêÂ³. `./start.sh --mobile` inicia ambas
  interfaces y `./mobile.sh subir` inicia solo la de telêÂ©fono. `./atualizar.sh`
  vuelve a iniciar lo que ya estaba en ejecuciêÂ³n, que no es lo mismo que
  iniciarlo por primera vez.
- **Responde por IP, pero no por nombre**: `403 Blocked request. This host is not
  allowed` viene de Vite, que rechaza un encabezado `Host` desconocido (protecciêÂ³n
  contra la revinculaciêÂ³n de DNS). Como la IP funciona, parece un problema de DNS
  o del firewall, pero no es ninguno de los dos. Corregido en 1.15.11; si tienes
  una instalaciêÂ³n anterior, actualêÂ­zala.
- **EstêÂ¡ en 5300, pero no se puede acceder desde el telêÂ©fono**: firewall:
  `ufw allow 5300/tcp`.
- **Se iniciêÂ³ y fallêÂ³**: el motivo estêÂ¡ en el registro. La forma mêÂ¡s rêÂ¡pida de
  leerlo es ejecutarlo en primer plano, donde nada oculta el error:

```bash
cd <project> && npm run mobile 2>&1 | head -30
```

`Missing script: mobile` y la ausencia de la carpeta `mobile/` significan lo
mismo: la descarga no se completêÂ³. Ejecuta `npm run update` y lee toda la salida;
el proceso se detiene e indica los archivos cuando un cambio local podrêÂ­a sobrescribirse.

En producciêÂ³n detrêÂ¡s de nginx, nada de esto aplica: la interfaz para telêÂ©fono se
sirve en `/m` bajo el mismo dominio y el puerto 5300 no se usa.

### Los fallos que encontramos, segêÂºn el sêÂ­ntoma

Cada lêÂ­nea de abajo nos costêÂ³ tiempo real en una mêÂ¡quina real. `npm run doctor`
ahora detecta los primeros cuatro antes de que causen problemas.

| SêÂ­ntoma | Causa real | SoluciêÂ³n | Desde |
| --- | --- | --- | --- |
| La interfaz se abre, todas las llamadas `/api/` devuelven `ECONNREFUSED` y no hay lêÂ­neas `[server]` en el registro | Node 20: el servidor termina al importar `node:sqlite`, pero Vite se inicia de todos modos | Node 22.5+: ahora `npm run dev` se niega a iniciar en vez de fallar en silencio | 1.6.4 |
| `Upload failed: fal rejected the current API credentials` al convertir imagen a imagen, mientras que texto a imagen funciona | La ruta de carga enviaba todas las referencias de proveedores a fal. En texto a imagen no se carga ningêÂºn archivo, asêÂ­ que solo fallaba la ruta de referencias | Ahora las referencias usan como alternativa la copia local en `/inputs/`; la carga a fal es opcional | 1.6.2 |
| El mismo 401, con el mensaje `Invalid Authorization header format` | Una lêÂ­nea `.env` que declaraba `FAL_KEY=` sin valor: el encabezado se enviaba como `Key ` | Elimina la lêÂ­nea en vez de dejarla vacêÂ­a. `npm run doctor` lo detecta | 1.6.5 |
| El modelo cambiêÂ³ solo despuêÂ©s de adjuntar una imagen | Era un atajo deliberado: un modelo de texto a X delegaba el trabajo a su variante compatible con imêÂ¡genes, pero lo hacêÂ­a en silencio | Ahora pregunta antes, en un cuadro de diêÂ¡logo de la aplicaciêÂ³n | 1.6.3 |
| `git pull`: *êÂ«local changes would be overwrittenêÂ»* en archivos que nunca tocaste | La mêÂ¡quina los reescribe: `kie.models.json` (al iniciar) y `package-lock.json` (npm install) | `npm run update` descarta exactamente esos dos, y nada mêÂ¡s | 1.7.5 |
| Una soluciêÂ³n que êÂ«no funcionêÂ³êÂ» en el VPS | Se descargêÂ³ en una **mêÂ¡quina distinta** de la que sirve el estudio | Ejecuta `hostname` primero. Confirma la versiêÂ³n mediante el proceso en ejecuciêÂ³n ê¢â¬â`curl -s localhost:8787/api/health`ê¢â¬â, no solo con los archivos | ê¢â¬â |
| Una soluciêÂ³n que êÂ«no funcionêÂ³êÂ» en la mêÂ¡quina correcta | La actualizaciêÂ³n dejêÂ³ cêÂ³digo nuevo en disco y el proceso anterior en memoria | `npm run update` ahora tambiêÂ©n reinicia (desde 1.13.7) | 1.13.7 |
| `<domain>:5300` nunca responde | El dominio resuelve a una mêÂ¡quina que no ejecuta el estudio | Compara `dig +short <domain>` con `curl -s ifconfig.me` en el host del estudio | ê¢â¬â |
| `<domain>:5300` responde `403 Blocked request`, pero la IP funciona | Vite rechaza un encabezado `Host` desconocido | Actualiza: a la configuraciêÂ³n del telêÂ©fono le faltaba `allowedHosts` | 1.15.11 |
| `./algo.sh: command not found` | Unix no busca en la carpeta actual | AêÂ±ade el prefijo: `./atualizar.sh` | ê¢â¬â |
| `git pull` bloqueado por un archivo que nunca editaste | Solo cambiêÂ³ el **permiso** (`old mode 100755 / new mode 100644`); git lo considera un cambio | `git checkout -- <file>` o simplemente `./atualizar.sh` | ê¢â¬â |
| Actualizaste, pero el proceso todavêÂ­a muestra la versiêÂ³n anterior | La actualizaciêÂ³n descargêÂ³ y luego saliêÂ³ diciendo êÂ«already up to dateêÂ» | `./atualizar.sh` ahora tambiêÂ©n compara la versiêÂ³n en ejecuciêÂ³n | 1.15.12 |
| certbot falla en un dominio que te pertenece | Lo mismo: el registro apunta a otro lugar | Corrige el registro A o usa un subdominio que apunte a la mêÂ¡quina del estudio | ê¢â¬â |
| `authRequired` en `/api/health` | Hay una contraseêÂ±a configurada; el servidor estêÂ¡ funcionando | Inicia sesiêÂ³n desde la interfaz | ê¢â¬â |
| El puerto 5200 no es accesible desde fuera | Falta una regla del firewall | `./scripts/remote.sh open` | ê¢â¬â |

Dos hêÂ¡bitos habrêÂ­an evitado la mayorêÂ­a de estos problemas: leer la versiêÂ³n del
**proceso en ejecuciêÂ³n**, no de los archivos en disco, y comprobar `node -v`
antes de sospechar de la red.

## Mantenimiento

Cuidados rutinarios, mêÂ¡s o menos en orden de frecuencia.

| Tarea | Comando |
| --- | --- |
| Actualizar la instalaciêÂ³n | `npm run update`, luego reinicia |
| Pasar a producciêÂ³n (compilaciêÂ³n + nginx + TLS) | `./scripts/production-build.sh` y luego `./scripts/production-nginx.sh --domain ê¢â¬Â¦` |
| Comprobar requisitos (Node, dependencias, puertos, claves) | `npm run doctor` |
| êÂ¿EstêÂ¡ funcionando bien? | `curl -s localhost:8787/api/health` |
| êÂ¿EstêÂ¡ expuesto y de quêÂ© forma? | `./scripts/remote.sh status` |
| Buscar nuevos endpoints de proveedores | `npm run catalog:sync` |
| Reconstruir el registro de modelos | `npm run registry` |
| Reconstruir el manifiesto de entradas | `npm run capabilities` |
| Comprobar el contrato de MCP | `npm run test:mcp` |
| Ejecutar la suite rêÂ¡pida de pruebas | `npm run test:contracts` |
| ComprobaciêÂ³n completa antes del lanzamiento | `npm run test:release` (necesita `FAL_KEY`; consulta Problemas conocidos) |

êÂ¿Necesitas que sobreviva a un reinicio? Consulta [Mantenerlo en ejecuciêÂ³n](#keep-it-running-systemd).

**DêÂ³nde se guardan tus datos.** Todo estêÂ¡ en `data/`, que estêÂ¡ en gitignore:
`data/outputs` (contenido multimedia generado, guardado tambiêÂ©n localmente porque
las URL de los proveedores vencen), `data/inputs` (lo que adjuntaste), `data/previews`,
`data/projects` (compilaciones de sitios web y documentos) y `data/bench.db`
(historial, gastos y comprobaciones de capacidades). Haz una copia de esa carpeta
para respaldar todo el estudio; `BENCH_DATA_DIR` permite trasladarla a otro lugar,
por ejemplo a un disco con mêÂ¡s espacio.

**El disco se llena con el uso.** El video generado ocupa la mayor parte.
Eliminar archivos de `data/outputs` libera espacio y conserva la entrada del
registro: la fila mantiene el costo y el modelo que lo generêÂ³, y solo desaparece
la copia local.

**El catêÂ¡logo se actualiza automêÂ¡ticamente.** El intervalo es el selector `auto`
en la lêÂ­nea del têÂ­tulo del catêÂ¡logo (manual, 1h, 6h, 24h, semanal); `Refresh catalog`
al lado lo actualiza en ese momento. `server/capabilities.json` estêÂ¡ versionado,
pero se invalida automêÂ¡ticamente: cuando cambian las entradas declaradas de un
modelo, se reconstruye en el siguiente inicio.

**Si la interfaz parece desactualizada despuêÂ©s de actualizar**, normalmente se
debe a la compilaciêÂ³n: `dist/` no estêÂ¡ versionado, asêÂ­ que un sitio precompilado
sigue sirviendo el paquete antiguo hasta ejecutar `npm run build`. Consulta
*Actualizar una instalaciêÂ³n existente*.

## Referencia de acceso remoto (`remote.sh`)

El paso a paso para una instalaciêÂ³n en red estêÂ¡ en
[InstalaciêÂ³n B](#install-b--vps-reachable-from-outside). Esta secciêÂ³n es la
referencia del script que utiliza.

```bash
./scripts/remote.sh open                    # publica la interfaz en la IP de esta mêÂ¡quina
./scripts/remote.sh open --ip 203.0.113.7   # ...pero solo para esa direcciêÂ³n
./scripts/remote.sh open --firewall         # tambiêÂ©n habilita ufw (primero permite SSH)
./scripts/remote.sh close                   # vuelve al acceso local êÂºnicamente
./scripts/remote.sh status                  # abierto o cerrado, y con quêÂ© protecciêÂ³n
```

**QuêÂ© modifica, y nada mêÂ¡s:**

- `.env`: `BENCH_WEB_HOST=0.0.0.0` y `BENCH_API_HOST=127.0.0.1`, con permisos `600`
- `ufw`: primero `allow OpenSSH` y despuêÂ©s `allow <port>/tcp`
- `data/remote.state`: el puerto, el valor anterior de `BENCH_WEB_HOST`, si se creêÂ³
  la regla, cualquier restricciêÂ³n de IP y cuêÂ¡ndo

**Decisiones de diseêÂ±o del script:**

- **`close` lee el archivo de estado**, asêÂ­ deshace lo que hizo *esa* ejecuciêÂ³n de
  `open` y no lo que suele hacer `open`.
- **La regla SSH se permite antes de cualquier `ufw enable` y nunca se elimina.**
  Borrarla es la forma de quedar fuera de tu propio servidor.
- **Es idempotente.** Ejecutarlo dos veces no rompe nada.
- **No habilita el firewall por sêÂ­ solo.** Si ufw estêÂ¡ instalado pero inactivo,
  lo indica y ofrece `--firewall`, en vez de cambiar la polêÂ­tica de la mêÂ¡quina.
- **Nunca publica la API.** El puerto 8787 permanece en loopback.

**Es necesario reiniciar despuêÂ©s de `open` y de `close`**, porque ambos modifican
`.env` y el proceso lee al iniciarse el host al que debe vincularse. Hasta que
reinicies, el archivo dice una cosa y el socket activo hace otra; `status` lo indica.

> **Si actualizas desde una versiêÂ³n anterior a 2026-08-18:** `open` podêÂ­a indicar
> OPEN, escribir `.env`, agregar la regla del firewall y aun asêÂ­ la interfaz
> solo respondêÂ­a en `127.0.0.1`. Vite no carga `.env` en `process.env` al evaluar
> su configuraciêÂ³n, asêÂ­ que `vite.config.js` nunca veêÂ­a `BENCH_WEB_HOST`: el
> servidor leêÂ­a el archivo, pero la interfaz no. Ahora lo lee directamente de
> `.env`, con la misma precedencia.

Las reglas de contraseêÂ±as aplicables a todo esto estêÂ¡n en [ContraseêÂ±as](#passwords);
el orden de protecciêÂ³n estêÂ¡ en [Dejarlo en ejecuciêÂ³n de forma segura](#leaving-it-up-safely).

## Dejarlo en ejecuciêÂ³n de forma segura

MêÂ¡s o menos en orden de lo que realmente te protege:

1. **Establece una contraseêÂ±a al instalar.** Si la mêÂ¡quina serêÂ¡ accesible,
   inclêÂºyela como parte de la configuraciêÂ³n: `npm install`, luego
   `npm run set-password` y despuêÂ©s `./scripts/remote.sh open`. En ese orden,
   el estudio nunca queda abierto sin contraseêÂ±a y nunca necesitas usar por red
   una pantalla para contraseêÂ±as que solo funciona localmente.
2. **MantêÂ©n la API en loopback.** Es la opciêÂ³n predeterminada.
   `BENCH_API_HOST=0.0.0.0` es una opciêÂ³n para desactivarlo y deberêÂ­as tener un motivo.
3. **Limita quiêÂ©n puede acceder.** `./scripts/remote.sh open --ip <your-ip>` es
   mejor que dejar un puerto abierto. Una direcciêÂ³n de Tailscale es mejor que
   ambas opciones y no requiere ningêÂºn puerto.
4. **Activa el firewall.** `./scripts/remote.sh open --firewall` permite primero
   SSH y despuêÂ©s habilita ufw. Comprueba tambiêÂ©n el panel de firewall del
   proveedor de VPS: estêÂ¡ delante de ufw y no se puede gestionar desde la mêÂ¡quina.
5. **Termina HTTPS en un servicio frontal.** Apunta un dominio a la mêÂ¡quina y
   coloca nginx o Caddy delante, con un certificado de Let's Encrypt. Configura
   el proxy para `/api`, `/media`, `/previews`, `/inputs` y `/projects` hacia
   `127.0.0.1:8787`, y sirve el `dist/` de `npm run build` como sitio. DespuêÂ©s
   cierra por completo el puerto 5200. Si haces esto, configura el proxy para
   enviar `X-Forwarded-For`: la regla de acceso exclusivo desde la mêÂ¡quina
   depende de ese encabezado.
6. **EjecêÂºtalo con su propio usuario, no como root**, bajo una unidad de systemd
   y con `.env` en permisos `600`, tal como lo escribe el estudio.
7. **CiêÂ©rralo cuando termine la prueba.** `./scripts/remote.sh close`. Una
   exposiciêÂ³n olvidada es la que te cuesta crêÂ©ditos de proveedores.

## DocumentaciêÂ³n

| Documento | QuêÂ© cubre |
|---|---|
| [`docs/ABOUT.md`](docs/ABOUT.md) | QuêÂ© es el estudio, el razonamiento detrêÂ¡s de cada decisiêÂ³n y quêÂ© cosas deliberadamente no hace: todo lo que este README explicaba antes entre los pasos de instalaciêÂ³n |
| [`docs/COMO-FUNCIONA.md`](docs/COMO-FUNCIONA.md) | CêÂ³mo funciona el sistema internamente: el contrato de proveedores, las particularidades medidas por proveedor, las categorêÂ­as de costos, disponibilidad frente a selecciêÂ³n, la cadena de refinamiento, el creador y el modelo de seguridad |
| [`docs/ACESSO-REMOTO.md`](docs/ACESSO-REMOTO.md) | Acceso remoto y VPS: por quêÂ© la contraseêÂ±a va antes que el puerto, quêÂ© modifica `remote.sh`, el orden de protecciêÂ³n y quêÂ© sigue pendiente |
| [`docs/KIE-MODELOS.md`](docs/KIE-MODELOS.md) | AnêÂ¡lisis del catêÂ¡logo de kie.ai (169 modelos): identificadores reales de la API, entradas de cada uno, cuêÂ¡les tienen cuadro inicial y final, y por quêÂ© solo hay cuatro registrados |
| [`docs/HISTORICO.md`](docs/HISTORICO.md) | Todo lo que se creêÂ³ sobre el kit original y cada error encontrado; distingue los que ya existêÂ­an de los introducidos en el proceso |
| [`CHANGELOG.md`](CHANGELOG.md) | VersiêÂ³n por versiêÂ³n |
| [`.env.example`](.env.example) | Los 16 ajustes, quêÂ© habilita cada uno y dêÂ³nde obtener la clave |
| [`SECURITY.md`](SECURITY.md) | Modelo de amenazas e informes |

## Comandos êÂºtiles

| Comando | PropêÂ³sito |
| --- | --- |
| `npm run dev` | Iniciar la API local y la interfaz web. |
| `npm run build` | Compilar la aplicaciêÂ³n web de producciêÂ³n. |
| `npm run registry` | Reconstruir el registro seleccionado de modelos. |
| `npm run capabilities` | Reconstruir el manifiesto de capacidades. |
| `npm run catalog:sync` | Actualizar el descubrimiento de proveedores y los datos de precios. |
| `npm run mcp` | Iniciar el servidor MCP de stdio. |
| `npm run set-password` | Establecer o cambiar la contraseêÂ±a del estudio (`-- --remove` la elimina). |
| `npm run test:contracts` | Ejecutar las pruebas de API, persistencia y contratos de modelos. |
| `npm run test:mcp` | Probar el descubrimiento MCP y el comportamiento de los archivos multimedia. |
| `npm run test:e2e` | Ejecutar recorridos en el navegador y comprobaciones de accesibilidad (necesita ejecutar `npx playwright install chromium` una vez). |
| `npm run test:release` | Ejecutar la comprobaciêÂ³n completa antes del lanzamiento. |

## Seguridad y privacidad

**ConfiguraciêÂ³n predeterminada.** Ambos puertos se vinculan a loopback y **no
hay contraseêÂ±a**: hablar con tu propia mêÂ¡quina no deberêÂ­a requerir una. Nada sale
de tu mêÂ¡quina excepto las llamadas a los proveedores que configuraste.

**Claves.** Se leen del lado del servidor y nunca se devuelven a la interfaz.
La pantalla Config muestra si estêÂ¡n presentes, su origen y los êÂºltimos 4
caracteres; nunca muestra el valor. `.env` se escribe con permisos exclusivos
para el propietario (`600`) y estêÂ¡ en gitignore.

**ContraseêÂ±a opcional.** Configura `BENCH_PASSWORD` y la API requerirêÂ¡ una sesiêÂ³n.
Es un hash scrypt, solo se puede configurar desde la propia mêÂ¡quina y, si la
olvidas, puedes recuperarla eliminando la lêÂ­nea; las reglas completas estêÂ¡n en
[ContraseêÂ±as](#passwords).

**La configuraciêÂ³n solo se puede modificar desde la mêÂ¡quina.** Incluso con una
sesiêÂ³n vêÂ¡lida, se rechazan las solicitudes `POST` a los endpoints de
configuraciêÂ³n que provengan de la red: para cambiar las claves hay que estar en
la mêÂ¡quina. Esto tambiêÂ©n se aplica al proxy de desarrollo: la API solo confêÂ­a en
un origen reenviado si el socket ya estêÂ¡ en loopback, asêÂ­ que una solicitud de
la red no puede falsificarlo.

**ExposiciêÂ³n.** `./scripts/remote.sh open` publica la interfaz en tu red.
Es mejor acceder al estudio mediante Tailscale o detrêÂ¡s de un proxy inverso con
contraseêÂ±a que dejar un puerto abierto. El proveedor puede conservar los
archivos multimedia generados segêÂºn sus condiciones, y la creaciêÂ³n de sitios web
puede invocar un agente de programaciêÂ³n autenticado localmente; revisa el cêÂ³digo
generado antes de publicarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir
el servicio.
- El proveedor externo puede conservar los archivos multimedia generados segêÂºn
  sus condiciones.
- La creaciêÂ³n de sitios web y documentos puede invocar un agente de programaciêÂ³n
  autenticado localmente. Revisa el cêÂ³digo generado antes de publicarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir
el servicio.

## Idioma / Language

La interfaz estêÂ¡ disponible en **portuguêÂ©s (pt-BR) e inglêÂ©s**. El idioma se
elige en este orden: `?lang=pt-BR` en la URL ê¢â â la opciêÂ³n guardada en este
navegador ê¢â â el idioma de tu navegador ê¢â â pt-BR. Usa el botêÂ³n **PT/EN** a la
derecha de la barra superior para cambiar cuando quieras; la opciêÂ³n queda guardada.

La interfaz es **bilingêÂ¼e (pt-BR / en)**, con el portuguêÂ©s como idioma
predeterminado. Si el navegador estêÂ¡ en otro idioma, cambia automêÂ¡ticamente
al inglêÂ©s. El botêÂ³n **PT/EN** a la derecha de la barra superior permite cambiar
el idioma en cualquier momento.

La jerga como *prompt*, *seed*, *upscale*, *engine* y *provider* se mantiene
deliberadamente en inglêÂ©s: es el vocabulario que encontrarêÂ¡s en cualquier otra
herramienta, y puedes ver su explicaciêÂ³n al pasar el cursor.

Los valores enviados a los modelos **no** cambian de idioma. Los submodos de
escena, los enums de parêÂ¡metros y el prompt final siempre se generan en inglêÂ©s,
que es el idioma en que estos modelos rinden mejor.

Las traducciones estêÂ¡n en `src/i18n/pt-BR.js` y `src/i18n/en.js`; no se escribe
ninguna frase dentro del JSX. Para agregar un idioma, copia uno de los dos
archivos, regêÂ­stralo en `src/i18n/index.jsx` y listo.

## Problemas conocidos

Estado real de la suite de pruebas en la versiêÂ³n 1.5.2, para que sepas quêÂ© ves
cuando `npm run test:release` no aparece completamente en verde:

| Prueba | Estado |
| --- | --- |
| `an attachment follows compatible modelsê¢â¬Â¦` (escritorio + telêÂ©fono) | Falla. Es anterior al trabajo de i18n de este fork; el modelo que busca no se ofrece si tu catêÂ¡logo es diferente. |
| `creator visual contract stays stable` (telêÂ©fono) | Falla. La referencia confirmada se capturêÂ³ en macOS; en Linux se representa una tipografêÂ­a distinta. |
| `invalid generation and project requestsê¢â¬Â¦` (`tests/api.test.mjs`) | Necesita una `FAL_KEY` activa; sin ella, el modelo que evalêÂºa informa êÂ«unavailableêÂ» antes del caso que se estêÂ¡ probando. |
| `every workspace has no serious accessibility violations` | Pasa si se puede acceder a los proveedores. Si la mayorêÂ­a de los modelos no estêÂ¡n disponibles, las tarjetas atenuadas quedan por debajo del umbral de contraste AA. |

`npm run test:contracts`, `npm run test:mcp` y las otras 25 pruebas de extremo
a extremo pasan. Se agradecen las correcciones.

Tres limitaciones del producto, expuestas claramente:

- **Seedance 2.5 no se puede cotizar.** Cobra en êÂ«1000 tokensêÂ» segêÂºn una fêÂ³rmula
  que fal no publica, asêÂ­ que el estudio muestra el precio unitario e indica
  que el total solo se conoce despuêÂ©s de generar. Adivinar el total antes llevêÂ³
  a mostrar $0.0214 tanto para un clip de 5 segundos como para uno de 30.
- **kie.ai ofrece cuatro modelos.** La lista se escribe manualmente porque kie
  no publica una API de precios por modelo. Veo 3.1, Sora 2, Wan y Suno existen
  allêÂ­, pero no estêÂ¡n registrados aquêÂ­. Para agregar uno, incluye una entrada
  en `kie.models.json` y un precio en `PRICE`.
- **La pantalla Config de solo lectura estêÂ¡ a medio terminar**; consulta la
  tabla en `docs/ACESSO-REMOTO.md`.

## Fork y licencia

Este es un fork de **[promptadvisers/bench-studio-public](https://github.com/promptadvisers/bench-studio-public)** (MIT).
Este fork agrega lo siguiente al proyecto original:

- Cuatro proveedores adicionales a fal: **Agnes AI** (costo cero), **kie.ai**,
  **Kling** (CLI oficial / OAuth) e **ARCKHêimg** (tu propia GPU local).
- Una **contraseêÂ±a opcional para el estudio** (hash scrypt) y una advertencia
  sobre la exposiciêÂ³n en la LAN.
- La pantalla **Config**: quêÂ© claves estêÂ¡n presentes, de dêÂ³nde proviene cada una
  y quêÂ© habilita, sin enviar nunca secretos al navegador.
- La **interfaz bilingêÂ¼e** descrita arriba.

Los derechos de autor del proyecto original y la [Licencia MIT](LICENSE) se
conservan sin cambios. Los errores de este fork son nuestros, no del proyecto
original: repêÂ³rtalos aquêÂ­.

---

<div align="center">

**Los modelos hacen el trabajo pesado. Bench hace visible y tuya la capa que los rodea.**

</div>
