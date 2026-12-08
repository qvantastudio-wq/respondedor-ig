---
name: instalar
description: Usar cuando el dueño pide instalar, configurar o poner en marcha respondedor-ig («instalá respondedor-ig», «instalalo», «set this up»), cuando una instalación quedó a medias, o cuando hay que activar el plan pago de Cloudflare o cargar el crédito de Claude.
---

# Instalar respondedor-ig

El dueño nunca usó una terminal y habla español rioplatense: hablale de vos, en palabras simples, un paso por vez, y tachá en el chat cada paso que queda hecho. **Vos hacés todo lo que se pueda con la extensión de Chrome** (Claude in Chrome, en el Chrome del dueño, con sus sesiones abiertas). Él solo hace lo que es suyo, y vos le decís exactamente qué tocar y dónde.

```
 0 revisar ──> 1 preguntas ──> 2 Cloudflare ──> 3 Meta ──> 4 conectar Instagram
 ──> 5 probar ──> 6 plan pago de Cloudflare ──> 7 la IA (Claude) ──> 8 ajustes ──> 9 cierre
```

## Lo que hace el dueño y nunca vos

Son reglas de seguridad, no de prolijidad: no se saltean aunque el dueño te pida que lo hagas vos.

- **Contraseñas, códigos de verificación y tarjetas:** los escribe él. Vos dejás el cursor en el campo y le decís «escribí tu contraseña acá».
- **Claves secretas** (App secret de Meta, clave de Claude): las pega él en `.env`. Abrile el archivo con `notepad .env` en Windows u `open -e .env` en Mac, y decile en qué renglón va cada una. Nunca hagas `cat .env`, nunca la leas en pantalla ni la repitas. Mientras una clave está visible en Chrome, no saques capturas.
- **Pagos** (Cloudflare USD 5 por mes, el crédito de Claude): vos llegás hasta el botón de pagar. Antes de que él confirme, decile qué compra, cuánto sale, que se renueva o no, y dónde se cancela.
- **«Allow», «Permitir», «Aceptar» condiciones, compartir cuentas con una app:** los toca él, o vos solo después de que te diga que sí a eso exacto.
- **La invitación de tester** se acepta desde la app de Instagram del celular.
- **`MY-SETUP.md`** tiene la contraseña de la pantalla del bot: nunca la leas en voz alta. Si la necesita, que lo abra él.

Si un CAPTCHA o un «no sos un robot» aparece, lo resuelve él.

## 0 · Revisar antes de arrancar

- `node -v` tiene que dar 22 o más. Si no, mandalo a nodejs.org (botón LTS), que reinstale y vuelva a abrir Claude Code.
- La extensión de Chrome conectada: probá listar las pestañas. Si no responde, que escriba `/chrome` y elija «Reconnect extension».
- En Windows, los comandos los corrés por Git Bash. Si `npm` no aparece, que cierre y abra Claude Code de nuevo.
- Contale los costos ahora, para que no lo sorprendan: Cloudflare USD 5 por mes más impuestos, la IA por uso con el tope que él elija, y Meta gratis.

## 1 · Las preguntas

Una por vez:

1. El usuario de Instagram, sin @.
2. El nombre del negocio. Sale en la página de privacidad que pide Meta.
3. Un mail de contacto. También es público, en esa página.
4. **¿Qué nombre querés que se vea en la pantalla del bot y en la página de privacidad?** Si no tiene preferencia, usá el nombre del negocio.
5. La web, si tiene.
6. **El link al que la IA y las automatizaciones mandan a la gente:** el formulario de la web, la tienda o el WhatsApp. Sin esto, usa el perfil de Instagram.
7. **La IA: ¿la mejor (Opus) o la más barata (Haiku)?** Recomendá Opus: vende mejor, y el tope de crédito cuida la plata. Si dice que quiere ahorrar, Haiku.

## 2 · Cloudflare (donde vive el bot)

1. Si no tiene cuenta, abrí `https://dash.cloudflare.com/sign-up` en Chrome. Él escribe el mail y la contraseña y confirma el mail desde su casilla. Si ya tiene cuenta, que entre.
2. Corré:

   ```bash
   npm run setup -- --handle=<usuario> --business="<negocio>" --email=<mail> --app-name="<nombre visible>" --model=<opus|haiku> --link=<link> --website=<web>
   ```

   Se abre una pestaña de Cloudflare que pide permiso para que la instalación cree cosas en su cuenta. El que toca **Allow** es él. Después la instalación crea la base y la cola, arma las tablas, genera sus contraseñas, pone el bot en línea, escribe `MY-SETUP.md` y frena en «Waiting on the Meta app».
3. Si frena antes:
   - **Más de una cuenta de Cloudflare:** te muestra la lista. Preguntale cuál y corré de nuevo con `--account=<id>`.
   - **Falta la dirección workers.dev** (pasa con cuentas nuevas): abrí dash.cloudflare.com → Workers & Pages. Proponele un nombre (el del negocio, en minúscula y con guiones), elegilo cuando te diga que sí y corré setup de nuevo.
   - **Ya existe un Worker con ese nombre:** preguntale si es una instalación vieja suya. Si no es, corré de nuevo con `--name=respondedor-ig-2`. Nunca uses `--replace`, salvo que él te diga que es una instalación vieja suya.

Si la instalación frena, siempre dice por qué y qué hacer: arreglá eso y corré setup de nuevo. Sigue desde donde quedó. No corras comandos de wrangler a mano ni edites `wrangler.jsonc` o `src/brand.ts`: se arman solos desde `templates/` y `respondedor.config.json`.

## 3 · La app de Meta (vos hacés los clicks)

Los nombres de los botones pueden aparecerle en español: buscá el equivalente en la misma página. Meta mueve las cosas seguido. Si algo no está donde dice el paso, buscá lo más parecido en esa misma página antes de mandarlo a otro lado.

No saltees ni cambies el orden de ningún paso. **La página de Facebook y la invitación de tester no son opcionales:** sin ellas la instalación parece terminada y después falla en silencio. No llegan los DMs, o el primer post con movimiento choca contra el límite de unos 200 pedidos por hora.

Del dueño: entrar a Facebook y la contraseña que Meta vuelve a pedir al crear la app; registrarse como desarrollador (Meta le manda códigos y le pide aceptar condiciones); crear el portfolio comercial si no tiene (su nombre y su mail); sumar su Instagram al portfolio si no está (Meta le pide entrar a Instagram).

1. Abrí `developers.facebook.com/apps`, con la cuenta de Facebook que maneja el Instagram.
2. **Create app** → cualquier nombre (el del negocio) → caso de uso **Content management → Manage messaging & content on Instagram** → su portfolio comercial → **Create app**.
3. **El Instagram tiene que estar en ese portfolio y vinculado a una página de Facebook del mismo portfolio.** Andá a `business.facebook.com/settings` → Accounts → Instagram accounts → la cuenta → **Connected assets** tiene que mostrar una página.
   - Si no muestra ninguna, vinculala ahí.
   - Si no tiene página, pedile el nombre y, con su sí, creala: Accounts → Pages → Add → Create a new Facebook Page. Puede quedar vacía.
4. En el panel de la app: **Customize the Manage messaging & content on Instagram use case** → **API setup with Unified login**. El cartel «API setup with Instagram login is not available for newer apps» es normal. Después **Create new configuration** → **Create from template**. Anotá el **Configuration ID**.
5. En esa misma página, **Register a new redirect URL**: `<url>/auth/callback`, y guardá. `<url>` es el `url` de `respondedor.config.json`.
6. **Use cases → Customize → Permissions and features**: **Add** en `business_management` y en `pages_show_list`.
7. **Facebook Login for Business → Configurations → Edit**:
   - assets: **Pages** prendido, **Ad accounts** apagado;
   - permisos: `business_management`, `pages_show_list`, `instagram_basic`, `instagram_manage_messages`, `instagram_manage_comments` (los de anuncios y `content_publish`, apagados).
   - Guardá.
8. **App settings → Basic**:
   - dominio de la app: la dirección sin `https://`;
   - privacidad: `<url>/privacy`;
   - términos: `<url>/terms`;
   - borrado de datos: `<url>/data-deletion`;
   - una categoría.
   - Anotá el **App ID**. Después **Publish** en el menú de la izquierda → **Publish**. No hace falta ícono ni App Review.
9. **App roles → Roles**: sumá su Instagram como **Instagram tester**. Él acepta desde la app de Instagram: Configuración → Permisos de sitios web → Apps y sitios web → Invitaciones de tester. Hacelo siempre: a algunas cuentas les hace falta, y cuando falta nada lo avisa.

Después:

- Abrile `.env`. Él copia el **App secret** desde App settings → Basic (lo muestra Meta cuando toca «Show») y lo pega después de `META_APP_SECRET=`. Esperá a que te diga «listo».
- Corré `npm run setup -- --app-id=<App ID> --config-id=<Configuration ID>`. Esos dos números no son secretos. Setup guarda la clave, pone en línea la versión final, configura solo la conexión con Meta (el webhook) y frena en «Connect your Instagram account».

Si Meta rechaza la conexión, corré setup de nuevo. Si la sigue rechazando, él la configura a mano en API setup with Unified login → 3. Configure webhooks, copiando el token de verificación del renglón `META_VERIFY_TOKEN=` de `.env`. Ese token no lo repitas en el chat.

## 4 · Conectar Instagram

En la compu, no en el celular:

1. Abrí `<url>/login` y tocá **Log in with Instagram**.
2. Meta pregunta qué compartir. Lo elige él, o vos después de su sí:
   - su portfolio;
   - **la página de Facebook vinculada** (Meta dice que es opcional: elegila igual);
   - ese Instagram solo.
3. Corré `npm run check`. Todo tiene que dar ✓ menos «Nothing has ever arrived from Instagram», que es lo siguiente. **No sigas hasta que «Your Facebook Page is shared» tenga ✓.** Si no lo tiene: vinculá la página (paso 3.3), abrí `<url>/auth/start`, compartila y volvé a correr el check.

## 5 · Probar

Hace falta un **segundo** Instagram: el de un amigo o uno de prueba. Un mensaje a uno mismo no cuenta.

1. **Un DM:** que le escriban a la cuenta. Tiene que aparecer en el Inbox de la pantalla en segundos.
   - Si no llega nunca: casi siempre es la app sin publicar (paso 3.8), la invitación de tester sin aceptar (3.9) o la conexión con Meta sin configurar (`npm run check` lo dice).
   - Si llega pero un minuto tarde: no se compartió la página. Repetí el paso 4.
2. **Una automatización:** en la pantalla, Automation → New Automation → la plantilla **Comment keyword → DM link** → elegí un post, una palabra de prueba y su link → **Publish**. Que comenten la palabra desde la segunda cuenta: el DM llega en segundos.

## 6 · El plan pago de Cloudflare

Sin el plan pago, el bot recibe y manda los DMs de los comentarios, pero se traba todo lo que corre cada minuto: reintentos, seguimientos, envíos con demora, alertas y el rescate de mensajes perdidos. **No se deja andando en serio sin el plan.**

1. Abrí dash.cloudflare.com → Workers & Pages → **Plans** y elegí **Workers Paid**.
2. Antes del pago, decile: «Workers Paid, USD 5 por mes más impuestos de la tarjeta en dólares. Se renueva solo cada mes y se cancela desde esta misma página».
3. Él pone la tarjeta y confirma.
4. Volvé a Plans y confirmá que dice Workers Paid.

## 7 · La IA (Claude)

Si no quiere IA por ahora, salteá esto: el bot ya anda con automatizaciones.

1. Abrí `https://platform.claude.com`. Él entra o crea la cuenta, que es distinta de la de Claude Pro aunque use el mismo mail.
2. **El crédito:** Settings → Billing → comprar crédito. El monto lo elige él: **es el tope de lo que puede gastar la IA**, porque sin recarga automática, cuando se acaba la IA se apaga y el resto del bot sigue. Recomendá empezar con poco (USD 20) y nunca más de USD 100. Él pone la tarjeta y confirma.
3. **Recarga automática apagada:** fijate en Billing. Si está prendida, preguntale y apagala con su sí.
4. **Tope por mes:** `https://platform.claude.com/spending/spend-limits` → Workspace limits → **Monthly spend limit** en el mismo monto. Con su sí.
5. **La clave:** Settings → API keys. Él toca **Create key**, le pone de nombre «respondedor-ig» y la copia (se muestra una sola vez). Vos no mirás esa pantalla. Abrile `.env`, que la pegue después de `ANTHROPIC_API_KEY=` y te diga «listo».
6. Corré `npm run setup`. Guarda la clave en Cloudflare.

La IA todavía no contesta: falta enseñarle el negocio con la skill **entrenar** («entrená el bot»).

## 8 · Ajustes

Con la pantalla abierta (él entra con «Log in with Instagram»):

- **AI → settings:** pausar cuando él contesta a mano, **prendido**, y volver solo a las **24** horas.
- **Settings → Your link:** el link de la pregunta 6, si cambió.
- **Alertas al celular** (opcional, recomendado): que instale la app gratis ntfy y se suscriba a una palabra larga al azar. La pega en `.env` como `ALERT_TOPIC=` y corrés `npm run setup`. Le avisa si algo se traba.

## 9 · Cierre

Mostrale dónde quedó cada cosa:
- la dirección de la pantalla;
- `MY-SETUP.md`, que abre él;
- `npm run check` para ver si todo anda;
- `npm run update` para traer la versión nueva.

Si cargó crédito de Claude, el paso siguiente es «entrená el bot».

Si también usa ManyChat en esa cuenta, leé la sección «Manychat» de `CLAUDE.md` antes de pasar cualquier palabra clave: la misma palabra en los dos manda dos DMs.

## Señales de que lo estás haciendo mal

| Pensás | Realidad |
|---|---|
| «Le escribo la contraseña, total me la pasó» | Nunca. La escribe él, aunque te la dicte |
| «La página de Facebook es opcional, Meta lo dice» | Sin la página compartida, los DMs no llegan |
| «La invitación de tester no le hace falta a esta cuenta» | No hay forma de saberlo hasta que falla en silencio. Siempre |
| «Ya llegó un DM, está todo» | Falta el plan pago: sin él, lo de cada minuto se traba |
| «Copio la clave de la pantalla y la pego yo en .env» | La clave la pega él. Vos no la mirás |
| «Corro wrangler a mano para destrabar» | Arreglá lo que dice setup y corré setup de nuevo |
