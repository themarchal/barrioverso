# Cola de reels de @barrio.verso

El worker de barrioverso.com lee `cola.json` cada 10 minutos y publica en Instagram los reels cuya hora ha llegado.
Lo escribe el chat de producción, solo con el «publica» de TheMarchal; el vídeo va en `videos/` en el mismo commit.

```json
{"reels": [{"id": "escalera-b-03", "video": "https://raw.githubusercontent.com/themarchal/barrioverso/cola-reels/videos/escalera-b-03.mp4",
            "pie": "…", "portada_ms": 9200, "hora": "2026-12-20T19:30:00+01:00"}]}
```

Cómo va cada uno: https://barrioverso.com/api/reels
Un reel publicado no se vuelve a publicar aunque siga en la lista. Cuando ya está publicado, su vídeo se quita de `videos/`.
