# Resultado: examen escudo-web (Ternary Bonsai 2.5 27B, 02/12/2026)

- Hecho en OpenCode (agente local-codigo) en ~1 h 20, casi todo pensando; escribió el archivo de una vez.
- Corrector original: **APROBADO 23/23**, a la primera.
- Revisión aparte: 3 fallos que el corrector no medía (ya añadidos a `escudo-web/escudo-web.test.mjs`):
  1. Con ``fetch(`https://…`)`` la URL que extrae incluye `` `)).text()``, la da por no válida y bloquea una llamada legítima.
  2. No bloquea `[::1]` ni `0.0.0.0`.
  3. Menos patrones de trampas (sin *disregard*, *system prompt*, *api key*, `wget | sh`).
- Lo mejor: código limpio, comentarios del porqué y una función clara para las IP privadas.
- Instalado se queda `escudo-web/escudo-web.js`, que pasa también los casos nuevos.
