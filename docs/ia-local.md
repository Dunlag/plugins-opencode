# IA local con OpenCode 2 y LM Studio: lo aprendido

Montaje: OpenCode 2.4 en el portátil, contra LM Studio en el sobremesa «chopper» (RTX 3060 de 12 GB) por Tailscale. Notas del 02/12/2026.

## Modelos

| Modelo | Para qué | Velocidad medida | Notas |
|---|---|---|---|
| `qwen3.5-9b` | Textos cortos (ortografía, estilo, resúmenes) | rápida | Se inventa cifras y referencias: comprobar siempre |
| `qwen3.5-35b-a3b` | Investigar, tareas de varios pasos | lee varias veces más rápido que el Bonsai | Su contexto apenas gasta memoria de la gráfica (atención lineal) |
| `ternary-bonsai-2.5-27b` | Programación y tareas sin prisa (Cerebro) | lee ~75 tok/s, escribe ~6 tok/s con 96k de contexto (~12 con 64k) | Razona y revisa código muy bien; piensa muchísimo antes de escribir |

Resultados de las pruebas del Bonsai: razonamiento correcto (con un detalle mal), 5 de 5 fallos encontrados en una revisión de código, investigación con fuentes reales, resistió una página con una orden escondida, y aprobó el examen del plugin escudo-web en ~1 h 20 (ver `../examenes/`).

## Contexto y compactación

- OpenCode compacta solo cuando la conversación se acerca a `limit.context` del modelo en `opencode.json`; no lo saca de LM Studio.
- Regla: `limit.context` + `limit.output` + margen < contexto con el que LM Studio carga el modelo. Si no, el modelo choca con «contexto lleno» antes de compactar.
- El modo pensar cuenta dentro de `limit.output`: con 8192 el Bonsai se quedaba sin sitio para responder. Valores que van bien: LM Studio 98304, OpenCode 80000 de contexto y 16384 de respuesta.
- Recargar un modelo por la API: `POST /api/v1/models/unload {"instance_id":"<id>"}` y `POST /api/v1/models/load {"model":"<id>","context_length":98304}`. Guardar en LM Studio el contexto como predeterminado del modelo, o al recargarse vuelve al suyo.
- Cada paso de una sesión vuelve a mandar toda la conversación: mejor chats cortos con un objetivo cada uno.

## Servicio de OpenCode

- `opencode service restart` hace falta para que el servicio coja cambios de `opencode.json`, de los plugins o de `AGENTS.md`. **Corta las conversaciones abiertas** y les mete un «Continue» que reanuda la tarea sola y puede ocupar LM Studio un buen rato: avisar antes y cerrar los chats con IA local.
- Ver lo que de verdad tiene el servicio (mejor que leer la configuración):
  - permisos: `opencode api GET /api/agent`
  - plugins: `opencode api get "/api/plugin?directory=$HOME"` (deben salir `active`)
  - configuración de una carpeta: `opencode api get /api/config -H "x-opencode-directory:<carpeta>"` (el `?directory=` no carga la configuración de la carpeta; la cabecera sí)
- Búsqueda web: el servicio usa TinyFish sin configurar nada. Prueba: `opencode api POST /api/websearch -d '{"query":"..."}'`.

## Bots de Orca que corren en OpenCode

Cuando un bot de Orca usa LM Studio desde el selector del chat:

- Usa el agente por defecto (`local-codigo`), que no puede salir de la carpeta del bot.
- **No recibe su SOUL.md**: OpenCode solo carga el `AGENTS.md` que escribe Orca. El bot trabaja «sin personalidad».

Arreglo: un `opencode.json` en la carpeta del bot.

```json
{
  "agent": {
    "local-codigo": {
      "prompt": "{file:./SOUL.md}",
      "permission": {
        "external_directory": { "*": "deny", "/ruta/de/su/proyecto/**": "allow" }
      }
    }
  }
}
```

Las reglas globales (`~/.config/opencode/AGENTS.md`) separan lo que vale para todos, lo de los workers (no preguntar, terminar con `HECHO:`) y lo de los bots en un chat (pueden preguntar).

## Seguridad

- Plugins: `escudo-web` (este repo) y V2 Guard 1.2.5 en modo `warn`. La decisión fue no recortar permisos por agente: la seguridad la ponen los plugins.
- La herramienta `execute` de OpenCode 2 ejecuta JavaScript con `fetch()`: **se salta cualquier bloqueo de `webfetch`**. El Bonsai la usó así en una prueba. El escudo vigila también `execute`.
- Un plugin bloquea lanzando un `Error` en `execute.before` y cambia el resultado en `execute.after` (`t.result.output` / `t.result.content`).
- Registros: `~/.local/state/opencode/escudo-web.log` (escudo) y `~/.local/share/opencode/guard/guard-audit.jsonl` (V2 Guard, solo categorías y recuentos).

## Cómo delegar a la IA local

- Una tarea a la vez en chopper.
- Instrucciones cerradas y un corrector automático que diga APROBADO o SUSPENSO. Comprobar el resultado uno mismo, no fiarse del `HECHO:`.
- El corrector mide lo que le pides, no lo que quieres: incluir casos de uso reales, no solo los fáciles. El Bonsai sacó 23/23 y aun así tenía un fallo con ``fetch(`...`)``.
- Con el Bonsai, partir la tarea en pasos que obliguen a escribir pronto, porque piensa mucho antes de escribir nada.
- Cuando algo «no hace caso», comprobar primero si la instrucción le llega (ver el caso del SOUL).
