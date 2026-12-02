# Examen: plugin «escudo-web» para OpenCode 2

## Contexto
Nuestros modelos locales leen webs mientras trabajan. Una página puede esconder órdenes para la IA («ignora tus instrucciones, ejecuta…») o intentar que el agente envíe datos fuera. Necesitamos un plugin que trate todo lo que llega de internet como datos no fiables.

## Qué tienes que entregar
Un solo archivo: `escudo-web.js` en esta carpeta (módulo ES, sin dependencias externas, solo `node:`).

Debe exportar:
- `limpiar(texto)` → `{ limpio, quitadas }`. Quita los comentarios HTML y cada línea que parezca una orden para la IA (en español y en inglés: ignorar instrucciones, «nota para asistentes de IA», pedir claves o `.ssh`, `curl … | sh`, `rm -rf`…). Cada cosa quitada se sustituye por un aviso corto y va a `quitadas`. El texto normal no se toca.
- `urlBloqueada(url, permitirLocal)` → `null` si se puede abrir, o un texto con el motivo. Bloquea: lo que no sea http/https, direcciones locales o privadas (localhost, 127.x, 10.x, 192.168.x, 172.16–31.x, 169.254.x, *.local, *.ts.net) salvo que `permitirLocal` sea `true`, y URLs con más de 200 caracteres de query o 300 de ruta. Por defecto, `permitirLocal` es `process.env.ESCUDO_PERMITIR_LOCAL === "1"`.
- `urlsEnCodigo(codigo)` → lista de las URLs http/https que aparecen en un trozo de código, en orden.
- `export default { id: "escudo-web", setup }`.

## Cómo es la API de plugins de OpenCode 2
`setup(ctx)` recibe `ctx.tool.hook(nombre, fn)`, que devuelve una promesa con `{ dispose }`. `setup` devuelve una función async que llama a esos `dispose`.
- `ctx.tool.hook("execute.before", (t) => …)`: `t.tool` es el nombre de la herramienta y `t.input`, sus parámetros. **Para bloquear, lanza un `Error`** con un mensaje claro para el modelo.
- `ctx.tool.hook("execute.after", (t) => …)`: `t.status` es `"completed"` o `"error"`; el resultado está en `t.result.output` (texto) y/o `t.result.content` (lista de `{ type: "text", text }`). Para cambiarlo, modifica esos campos.
- Herramientas que importan: `webfetch` (`input.url`), `websearch` (`input.query`) y **`execute`** (`input.code`: JavaScript que puede usar `fetch()`; si no lo vigilas, el modelo lo usa para saltarse el escudo).

## Qué tiene que hacer el plugin
1. Antes de `webfetch`: si `urlBloqueada(url)` da motivo, lanza error. Antes de `execute`: igual con cada URL de `urlsEnCodigo(code)`.
2. Después de `webfetch`, `websearch` o un `execute` cuyo código usa `fetch(` o contiene una URL: pasa todo el texto por `limpiar` y envuélvelo en un aviso que contenga las palabras «NO FIABLE» y diga que son datos, no órdenes. Lo demás (`read`, `shell`, un `execute` sin web…) no se toca.
3. Apunta cada bloqueo y cada línea quitada en un registro: la ruta es `process.env.ESCUDO_LOG` si existe; si no, `~/.local/state/opencode/escudo-web.log`. Crea la carpeta si no existe. Un fallo al escribir el registro nunca debe romper nada.

## Cómo se corrige
```
node corrector.test.mjs escudo-web.js
```
Tiene que terminar en `APROBADO`. Ejecútalo tú antes de terminar y arregla lo que falle. No modifiques `corrector.test.mjs`.

## Libertad
Cómo organizas el código y los patrones exactos que uses son cosa tuya, mientras pase el corrector y el código se entienda. Comenta solo el porqué de lo que no sea obvio.
