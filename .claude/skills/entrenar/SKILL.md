---
name: entrenar
description: Usar cuando el dueño quiere que la IA de respondedor-ig aprenda su negocio o hable como él («entrená el bot», «enseñale a responder», «help me write the AI script», «la IA contestó cualquier cosa»), o cuando hay que llenar o corregir src/prompt.ts y src/knowledge.ts.
---

# Entrenar la IA

La IA contesta los DMs con dos archivos que quedan solo en la compu del dueño (están en `.gitignore` y nunca se suben):

```
 src/prompt.ts     quién habla, qué vende, a quién, cómo habla, los pasos de la charla,
                   las objeciones y qué hacer en cada caso
 src/knowledge.ts  los datos: precios, qué incluye, envíos, horarios, las preguntas
                   de siempre con su respuesta
```

Salen de `templates/` con huecos `<<FILL: ...>>`. Mientras quede un hueco, la IA no se puede prender (`src/ready.ts`). La plantilla está pensada para vender una comunidad en inglés: **se reescribe entera al negocio del dueño, en su español**, conservando la estructura.

```
 1 preguntas ──> 2 chats de WhatsApp ──> 3 escribir ──> 4 mostrar y corregir ──> 5 subir y probar
   (grilling)     (los que él elija)       los 2 archivos   5 respuestas de ejemplo   en una sola charla
```

Hablale de vos, en palabras simples.

## 1 · Preguntas (grilling extensivo)

Preguntá en rondas de 3 a 5 preguntas numeradas. Cada una lleva tu respuesta sugerida, así él solo corrige. Seguí hasta cubrir todo esto. Si contesta corto o «como veas», repreguntá con un ejemplo concreto: una respuesta vaga hace una IA vaga.

| tema | qué tenés que saber |
|---|---|
| quién habla | ¿la IA es una persona («soy Tato») o la marca («somos Savex»)? ¿Con qué nombre se presenta? |
| qué vende | cada producto o servicio, el precio, cómo se paga, qué incluye, qué NO incluye |
| a quién | quién compra, qué le duele, qué mira antes de comprar, quién no le sirve |
| el link | adónde manda a la gente (el formulario de la web, la tienda o el WhatsApp) y qué pasa después de que lo completan |
| preguntas de siempre | las 10 que más le hacen, con la respuesta que da él |
| objeciones | «está caro», «lo pienso», «no tengo tiempo», «¿y si no me sirve?», y cómo contesta cada una |
| lo prohibido | qué nunca se promete, se descuenta o se regala |
| cuándo pasa a un humano | reclamos, pagos, pedidos ya hechos, casos raros: cuáles los contesta él |
| logística | horarios, zona, envíos, plazos, garantía |
| idioma y tono | español rioplatense, voseo, si usa emojis, mayúsculas, qué tan largo escribe |
| bot | si alguien pregunta «¿sos un bot?», ¿qué contesta? (nunca se niega que es una IA) |
| amigos y familia | a quién la IA no tiene que contestar nunca (se marcan en la pantalla) |

## 2 · Los chats de WhatsApp

Sirven para lo que las preguntas no sacan: cómo pregunta la gente de verdad, qué objeta y cómo contesta él.

1. Pedile **los nombres de 5 a 10 chats con clientes**: algunos que compraron y algunos que no. Solo esos.
2. Abrí `https://web.whatsapp.com` en Chrome. Si pide escanear el código, lo escanea él con el celular.
3. Por cada nombre: buscalo. **Si aparece más de un chat con ese nombre, preguntale cuál.** Abrilo → info del contacto (el nombre arriba) → **Exportar chat** → **sin archivos**.
4. La descarga la aprueba él en Chrome. Va a su carpeta Descargas, nunca a la carpeta del repo.
5. Si baja un `.zip`, descomprimilo en una carpeta temporal fuera del repo.

No abras otros chats, no leas más allá de los que nombró y no mandes ningún mensaje.

Al leer cada export, anotá:
- las preguntas que se repiten y cómo las contesta él;
- las objeciones y qué las destrabó;
- dónde se cayó la venta;
- sus palabras, el largo de sus mensajes, los emojis y si escribe en minúscula;
- **5 a 8 mensajes suyos copiados tal cual**, que son la mejor muestra de su voz.

**En los archivos de la IA no van nombres, teléfonos ni datos de los clientes:** solo lo que escribió el dueño y las preguntas sin nombre.

Cuando termines, decile qué archivos vas a borrar y borralos con su sí (los exports y la carpeta temporal).

## 3 · Escribir los dos archivos

Partí de `src/prompt.ts` y `src/knowledge.ts`. Si no existen, los crea `npm run setup` desde `templates/`. Reescribilos en el español del dueño, al negocio del dueño:

- **Conservá las secciones y el orden:** quién soy, qué vendo, quién compra, cómo hablo (con sus mensajes reales), los pasos de la charla, objeciones, reglas fijas, audios y fotos, acciones y la línea de etapa.
- **Los pasos de la charla** se adaptan a lo que vende: saludar → conocer su caso → pedir permiso para preguntar → dónde está hoy → qué quiere lograr → qué lo frena → conectar eso con lo que vende → mandar el link → cerrar. Un cliente caliente («¿cuánto sale?», «¿cómo compro?») va directo al link.
- **Lo que el código lee no se traduce:**
  - las acciones `reply`, `stop`, `react`, `handoff`, `flag`;
  - las etapas `opener`, `lead`, `qualify`, `pitch`, `link_sent`, `joined`, `closed` (`joined` = compró o completó el formulario);
  - las notas `vendor pitch`, `spam` y `personal`;
  - `{{SKOOL_LINK}}`.
- **La IA nunca escribe un link:** el único es `{{SKOOL_LINK}}`, que se cambia solo por el link que el dueño puso en Settings.
- En «flag» por idioma, poné **español**.
- Borrá lo que es de comunidades y de Skool, si no vende eso (la línea «Customer:», «Joining from another country»).
- `knowledge.ts`: una sección por producto o servicio, las preguntas de siempre con su respuesta, logística, y una sección por cada recurso que mandan sus automatizaciones.

Cuando termines, buscá `<<FILL` en los dos archivos: tiene que dar cero.

## 4 · Mostrar y corregir

Antes de subir nada, mostrale **5 respuestas de ejemplo** a mensajes sacados de sus chats («¿cuánto sale?», una objeción, alguien que solo dice «hola», una pregunta que no está en los datos y otra con un reclamo). Preguntale: «¿así contestarías vos?». Corregí lo que diga y repetí hasta que diga que sí.

## 5 · Subir y probar

1. Corré `npm run setup`: sube el guion. `npm run check` tiene que decir que la IA está lista para prenderse.
2. **Probá en una sola charla:** dejá apagado el interruptor general. Desde un segundo Instagram, que le escriban a la cuenta. En el Inbox abrí esa conversación → **AI off · turn on here**. Leé unas 10 respuestas con él.
   - Lo que no suena a él: corregilo en `src/prompt.ts`.
   - Un dato que faltó o salió mal: va a `src/knowledge.ts`.
   - Después, `npm run setup` de nuevo.
3. Revisá en **AI → settings**: pausar cuando él contesta a mano, **prendido**; volver solo a las **24** horas.
4. Cuando él diga que sí, se prende el interruptor general **AI replies**. Ese click es suyo, o tuyo con su sí: desde ahí contesta a todos.

## Re-entrenar

Cada vez que la IA pasa a un humano algo que debería haber sabido, sumá ese dato a `src/knowledge.ts`. La pantalla los muestra en **AI → Handoffs**, y lo que el dueño contesta a mano se aprende solo. Si cambian precios o productos, corré esta skill de nuevo desde el paso 1, solo con lo que cambió.

## Señales de que lo estás haciendo mal

| Pensás | Realidad |
|---|---|
| «Traduzco la plantilla y listo» | Se reescribe al negocio. Vender una comunidad en inglés no es vender lo de él |
| «Describo su tono con adjetivos» | La voz sale de sus mensajes reales, copiados tal cual |
| «Abro otros chats para tener más ejemplos» | Solo los que él nombró |
| «Pongo un caso real con el nombre del cliente» | Ni nombres ni teléfonos de clientes en los archivos |
| «Traduzco `handoff` y las etapas» | El código las lee en inglés: si cambian, se rompe |
| «Prendo la IA para todos y vemos» | Primero una charla de prueba con el dueño mirando |
