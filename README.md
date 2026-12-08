# respondedor-ig

Un bot para el Instagram de tu negocio que vive en **tus** cuentas, no en las de un tercero.

```
 alguien comenta «LINK» en tu post ──> le llega un DM con el link
 alguien te escribe por privado    ──> le contesta la IA, con tu forma de hablar,
                                       y lo lleva a tu formulario o tu tienda
 contestás vos a mano               ──> el bot se calla 24 h en esa conversación
```

Tiene una pantalla para ver todo: los mensajes en vivo, los contactos, las automatizaciones y cuánta gente tocó cada link. La pantalla está en inglés; Claude te guía la primera vez.

La IA se entrena con **tu** negocio: Claude te hace preguntas y lee las conversaciones de WhatsApp con clientes que vos elijas, para aprender qué te preguntan, qué te objetan y cómo contestás.

## Cuánto sale

| qué | cuánto | para qué |
|---|---|---|
| Cloudflare, plan Workers Paid | USD 5 por mes + impuestos | es donde corre el bot. Cobra fijo, no por contacto |
| Claude (la IA) | por uso, con el tope que vos pongas | cada conversación cuesta centavos. Cargás crédito por adelantado y sin recarga automática: si se acaba, la IA se apaga y nada más |
| Meta e Instagram | gratis | |

Sin la IA, el bot funciona igual (comentario → DM con link): solo pagás Cloudflare.

## Qué necesitás

- Una compu con **Windows 10 o 11**, o una **Mac**, con **Google Chrome**.
- Una **cuenta profesional de Instagram** (empresa o creador). Se cambia gratis desde la app: Configuración → Tipo de cuenta y herramientas.
- La **cuenta de Facebook** que maneja ese Instagram. Si no tenés página de Facebook vinculada, la instalación te ayuda a crearla.
- Una **cuenta de Claude** (Pro o superior) para usar Claude Code.
- Una **tarjeta** para Cloudflare y para el crédito de la IA.
- Un rato: la primera instalación lleva cerca de una hora.

## Paso 0: instalar Claude Code (una sola vez)

Esto es lo único que hacés sin ayuda. Después Claude hace el resto.

**En Windows:** tocá la tecla Windows, escribí `PowerShell` y abrilo. Pegá esto y apretá Enter (si te pregunta algo, aceptá):

```powershell
winget install --id OpenJS.NodeJS.LTS -e; winget install --id Git.Git -e; irm https://claude.ai/install.ps1 | iex
```

Cerrá PowerShell y abrilo de nuevo. Después pegá:

```powershell
cd $HOME; git clone https://github.com/qvantastudio-wq/respondedor-ig.git; cd respondedor-ig; claude
```

**En Mac:** instalá Node desde [nodejs.org](https://nodejs.org) (el botón LTS). Abrí la app Terminal y pegá:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Cerrá la Terminal, abrila de nuevo y pegá (si te pide instalar las herramientas de desarrollo, aceptá y volvé a pegarlo):

```bash
cd ~ && git clone https://github.com/qvantastudio-wq/respondedor-ig.git && cd respondedor-ig && claude
```

**La primera vez que se abre Claude Code** te pide entrar con tu cuenta de Claude: seguí lo que dice.

**La extensión de Chrome:** buscá «Claude» en la [Chrome Web Store](https://chromewebstore.google.com), agregala a Chrome y entrá con la misma cuenta. Después, en Claude Code, escribí `/chrome` y elegí que quede activada siempre.

## Paso 1: decile a Claude qué hacer

Con Claude Code abierto en la carpeta `respondedor-ig`, escribí:

```
instalá respondedor-ig
```

Claude va a hacer casi todo solo, en tu Chrome. Vos solo hacés lo que es tuyo:

```
 CLAUDE                                       VOS (Claude te dice qué y dónde)
 ─────────────────────────────────────────    ─────────────────────────────────────────
 navega Cloudflare, Meta y Claude             escribís tus contraseñas y los códigos
 crea la app de Meta y la configura           ponés la tarjeta y confirmás los pagos
 corre los comandos de instalación            tocás «Permitir» y «Aceptar» las condiciones
 copia los datos que no son secretos          pegás 2 claves en un archivo que Claude te abre
 prueba que lleguen los mensajes              aceptás la invitación en la app de Instagram
```

Cuando termine, para enseñarle a la IA cómo es tu negocio:

```
entrená el bot
```

## Tus datos

Todo lo tuyo (el guion de la IA, lo que sabe de tu negocio, tus claves y tus contraseñas) queda en tu compu y en tus cuentas. Nunca se sube a este repositorio. Las conversaciones de WhatsApp que lee Claude se borran después de leerlas.

## Después

| qué querés | qué le decís a Claude, o qué corrés |
|---|---|
| ver si todo anda | `npm run check` |
| traer la versión nueva | `npm run update` |
| cambiar lo que dice la IA | «entrená el bot» de nuevo |
| algo no anda | contale a Claude qué pasa: las guías de `docs/` dicen cómo arreglar casi todo |

---

Mantenido por [Qvanta](https://qvanta.com.ar). Licencia MIT (ver `LICENSE`).
