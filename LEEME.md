# Cola de reels de @barrio.verso

El worker de barrioverso.com lee `cola.json` cada 10 minutos y publica en Instagram los reels cuya hora ha llegado.
Lo escribe el chat de producción, solo con el «publica» de TheMarchal; el vídeo va en `videos/` en el mismo commit.

```json
{"reels": [{"id": "escalera-b-03", "video": "https://raw.githubusercontent.com/themarchal/barrioverso/cola-reels/videos/escalera-b-03.mp4",
            "pie": "…", "portada_ms": 9200, "hora": "2026-12-20T19:30:00+01:00"}]}
```

Cómo va cada uno: https://barrioverso.com/api/reels
Un reel publicado no se vuelve a publicar aunque siga en la lista. Cuando ya está publicado, su vídeo se quita de `videos/`.

## Campos opcionales (22 de diciembre de 2026)

**`colaboradores`**: lista de 1 a 3 usuarios de Instagram **sin @** (letras, números, punto y guion bajo; hasta 30 caracteres; sin repetidos).
Ejemplo: `"colaboradores": ["amiga.uno", "Amigo_2"]`. Una lista no válida deja la entrada fuera de la cola (el motivo sale en `errores` de
https://barrioverso.com/api/reels); `[]` o `null` es como no ponerlo. El worker la manda a Meta como `collaborators` al crear el reel.
- Si Meta rechaza la invitación, **el reel se publica igualmente sin colaboradores** y el estado guarda `colaboradores: {pedidos, resultado: "rechazados", motivo}`.
  Un fallo de red o de Meta (5xx) no cuenta como rechazo: el reel queda en `error`, sin repetirse.
- La documentación de Meta no confirma que `collaborators` valga con el inicio de sesión de Instagram (solo lo da para Facebook Login), así que puede que
  se rechace siempre: se verá en `/api/reels`. La invitación queda pendiente hasta que el invitado la acepta; conviene avisarle por otro lado.

**Etiqueta de contenido IA**: todos los reels salen con `is_ai_generated: true` («AI info»). No hay que poner nada en la entrada.
