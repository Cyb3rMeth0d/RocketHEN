<div align="center">

# 🚀 RocketHEN | SPACE EDITION

**Payload todo-en-uno para PlayStation 5 (11.00 – 13.60)**  
*Creado, rediseñado y compilado por **Cyb3rMeth0d***

![PS5](https://img.shields.io/badge/PS5-11.00--13.60-00F0FF?style=for-the-badge)
![Edition](https://img.shields.io/badge/Edition-Space%20Edition-B44CFF?style=for-the-badge)
![Language](https://img.shields.io/badge/Idioma-Castellano-20FFAA?style=for-the-badge)
![Status](https://img.shields.io/badge/Build-RocketHEN.elf-0A1024?style=for-the-badge)

</div>

---

## ✨ ¿Qué es RocketHEN | SPACE EDITION?

**RocketHEN | SPACE EDITION** es una evolución personalizada de `etaHEN 2.5B` adaptada para **PS5 11.00 – 13.60**, con interfaz **100 % en castellano**, **panel HUD en tiempo real** en el menú de inicio, **27 iconos hexagonales propios embebidos** dentro del binario y soporte de fondos animados con **ZhiThemes**.

> **Autor, diseño y compilación:** `Cyb3rMeth0d`  
> **Sin archivos obligatorios que copiar:** el menú XML y los 27 iconos PNG van **embebidos dentro del `.elf`** y se extraen automáticamente al abrir los ajustes de depuración.

---

## 📸 Capturas

<div align="center">

![RocketHEN Space Edition - Menú de inicio y HUD](https://i.ibb.co/TMGwSvnZ/20261230165953.jpg)

</div>

---

## 🧭 Características principales

### 🖥️ Panel HUD en el menú de inicio (XMB)
- Diseño estilo nave espacial: chasis obsidiana translúcido, borde cromado y barras de energía **cyan (`#00F0FF`)** y **violeta (`#B44CFF`)**.
- Muestra en tiempo real:
  - Logotipo **RocketHEN** + etiqueta **SPACE EDITION**
  - **Temperatura del núcleo (`NÚCLEO:`)** con color dinámico: verde (`< 65 °C`), ámbar (`65–74 °C`) y rojo (`>= 75 °C`)
  - **Dirección IP** local
  - Puertos activos: **`FTP: 1337`** y **`ELF: 9021`**
  - Firma **`by Cyb3rMeth0d`**
- Se **oculta automáticamente** al abrir cualquier juego o aplicación y vuelve al regresar al menú de inicio.

### 🎨 Iconografía y menús propios en castellano
- **27 iconos hexagonales alien (`128×128` RGBA)** generados y **embebidos dentro del ELF**.
- Extracción automática a `/user/data/RocketHEN/assets/alien_icons/` la primera vez que se abre el menú.
- Soporte de **edición en vivo del XML**: si existe `/user/data/RocketHEN/assets/RocketHEN_alien.xml` se carga ese archivo; si no, se usa el XML embebido.
- Menús dinámicos traducidos también al castellano:
  - **Complementos y Cargas ELF** (`plugins.xml` y `auto_plugins.xml`)
  - **Instalador PKG en segundo plano** (`custompkginstaller.xml`)
  - **Trucos del Juego** (`cheats.xml`)
  - **Activación de cuenta offline y Uso a distancia** (`remote_play.xml`)
  - **Menú de desarrollo (TestKit)** (`testkit_menu.xml`)

### ⚙️ Componentes integrados
| Componente | Versión | Función |
|---|---|---|
| **kstuff-ng** | `v1.06` | Ejecución de FPKG y homebrews (protegido en FW `>= 11.00`) |
| **elfldr** | `v0.28` | Cargador de payloads ELF (puerto `9021`) |
| **ps5-app-dumper** | `v2.10` | Volcado de aplicaciones y juegos |
| **ps5debug-NG** | `1.3.5` | Servidor de depuración PS5Debug |
| **ShadowMount+** | Integrado | Auto-arranque al iniciar RocketHEN (desactivable desde ajustes o creando `/data/RocketHEN/no_shadowmount`) |
| **ZhiThemes** | Integrado | Soporte de fondos animados (`FondoRocket.mp4`) en la pantalla de inicio |

---

## 📂 Estructura del menú (`RocketHEN | SPACE EDITION`)

1. **Hangar de Paquetes y Contenido**
   - Instalador de Paquetes (PKG)
   - 📦 Instalador PKG en segundo plano (con ruta personalizable)
   - Gestor de Contenido Adicional (DLC)

2. **Núcleo y Cargas ELF**
   - Complementos y Cargas ELF (activar/detener y menú de inicio automático)
   - Inicio automático de **ShadowMount+**
   - Control del núcleo **Kstuff** (pausa manual, pausa/reanudación por juego, retardo, descarga desde GitHub, volver al integrado, auto-carga)

3. **Módulo de Juegos y Trucos**
   - Trucos del Juego (con repositorios RocketHEN PS5 y GoldHEN PS4, descarga y recarga de caché)
   - Juegos PS5 (**webMAN**) desde `/data/RocketHEN/games` o USB
   - Opciones RocketHEN en el menú de juego (`Options`)
   - Permitir `/data` en el entorno aislado de apps

4. **Telemetría y Panel HUD**
   - Panel RocketHEN en el menú de inicio
   - Temperaturas y memoria (CPU, GPU, RAM) en juego
   - Contador de FPS en pantalla
   - Fondo animado `FondoRocket.mp4`
   - Mostrar identificador de título (Title ID) en inicio
   - Recargar menú de inicio (`NPXS40002`) sin reiniciar
   - Configuración avanzada de pantalla (posición del overlay, FPS, GPU, CPU, todos los núcleos, RAM, IP, aviso de Kstuff)

5. **Propulsión y Sistemas**
   - Servidores de red: **FTP (`1337`)**, **Klog (`9081`)**, **DPI (`9090`)**, **DPI V2 (`12800`)**
   - Control manual del ventilador y umbral de temperatura (°C)
   - Acceso FTP a `/dev`
   - Expulsar disco automáticamente al iniciar RocketHEN
   - Almacenamiento externo (HDD/SSD) y activación de licencia Blu-Ray
   - Estabilidad en modo reposo (retardo de activación, detener daemon, cerrar juegos, desactivar auto-inicio)

6. **Controles y Enlaces**
   - Atajos globales del mando DualSense (Trucos, Menú RocketHEN, Juegos webMAN, alternar Kstuff)
   - **Activación de cuenta offline y Uso a distancia** (activa la cuenta localmente, muestra `Account ID` y `PIN` de Remote Play, guardado opcional en USB)
   - Pantalla de apertura automática tras cargar RocketHEN
   - Auto-inicio del menú RocketHEN
   - Modo ligero (solo HEN / Kstuff)

7. **Diagnóstico y Acerca de**
   - ★ **Acerca de RocketHEN** (créditos a `Cyb3rMeth0d`, componentes, base técnica y agradecimientos)
   - Activar PS5Debug (Sistr0 / CTN)
   - Notificación de depuración al liberar aplicaciones
   - Servidor de comandos legacy
   - Entorno de red (`NP`)
   - Menú de desarrollo (`TestKit`)

---

## 📦 Builds incluidos

| Archivo | Descripción |
|---|---|
| `bin/RocketHEN.elf` | **Edición principal Space Edition**: HUD cyan/violeta, 27 iconos embebidos, XML y submenús propios en castellano, ZhiThemes |
| `bin/RocketHEN-Custom.elf` | Edición anterior con `Ajustes RocketHEN` y ZhiThemes |
| `bin/RocketHEN-ZhiThemes.elf` | RocketHEN + ZhiThemes + `FondoRocket.mp4` |
| `bin/RocketHEN-stable.elf` | Versión estable base sin ZhiThemes |

---

## 🚀 Instalación y uso

1. Envía **`RocketHEN.elf`** a tu PS5 mediante tu cargador de payloads habitual (p. ej. `elfldr` en el puerto `9021`).
2. Al cargar RocketHEN:
   - Aparecerá el panel HUD inferior izquierdo en el menú de inicio.
   - Al entrar en **Ajustes → Debug Settings**, los 27 iconos hexagonales se extraerán solos y el menú aparecerá completamente en castellano.
3. *(Opcional)* Archivos de control en `/user/data/RocketHEN/`:
   - `no_hud` — oculta el panel HUD del menú de inicio.
   - `no_game_stats` — oculta el overlay de temperaturas/RAM dentro de juegos.
   - `no_shadowmount` — desactiva el auto-arranque de ShadowMount+.
   - `assets/RocketHEN_alien.xml` — si lo colocas aquí, sustituye al XML embebido para editar el menú en vivo sin recompilar.

> **Nota sobre dos submenús nativos de Sony:** *Gestor de Contenido Adicional (DLC)* y *Almacenamiento externo (HDD/SSD)* son pantallas internas del firmware de PS5; su entrada y su icono en nuestro menú están en castellano, pero su contenido interior depende del idioma del plugin nativo de Sony.

---

## 🛠️ Compilación (WSL + PS5 Payload SDK)

```bash
# 1. (Opcional) Regenerar los 27 iconos PNG y los headers embebidos
python3 "shellui/assets/gen_alien_icons.py"
python3 "shellui/assets/gen_alien_headers.py"

# 2. Compilar RocketHEN.elf sin tocar los demás ELFs
bash "shellui/zt/build_rockethen_alien.sh"
```

Requisitos:
- Entorno **WSL** con `/opt/ps5-payload-sdk` (`prospero-clang++`)
- **Python 3** (stdlib pura, sin dependencias externas para generar los iconos)
- Carpeta de build base `build/wsl-prospero` configurada para `PS5_FW_VERSION=0x1360`

---

## 🙏 Base técnica y agradecimientos

- **Creador, diseño visual, HUD, iconografía y compilación:** **Cyb3rMeth0d**
- **Base:** `etaHEN 2.5B` + port multi-firmware `PS5 11.00–13.60` + `ZhiThemes`
- **Agradecimientos a la escena:**
  - **LM (LightningMods)** — etaHEN / RocketHEN base
  - **Specter** — Byepervisor / SELF Decrypter
  - **astrelsky** — Libhijacker
  - **ChendoChap** — Aportaciones de kernel / exploit
  - **sleirsgoevy** — Kstuff
  - **John Tornblom** — PS5 Payload SDK & elfldr
  - **GronedWaffel** — Port de compatibilidad 11.00–13.60
  - **itsRealZhi** — ZhiThemes

---

<div align="center">

**RocketHEN | SPACE EDITION — by Cyb3rMeth0d**

</div>
