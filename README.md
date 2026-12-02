# Medianoche 2049 · Noticias en vivo

Boletín de noticias reales que usa el juego [Medianoche 2049](https://github.com/mdragonx/midnight-2049).
Las apps instaladas (Android, iOS, escritorio, web) leen este repositorio al abrirse, así que
las noticias nuevas llegan sin publicar una versión nueva del juego.

- `news.json`: el boletín (`v`, `iso`, `date`, `items`). Cada noticia trae su texto en español
  y su traducción en `en` y `zh`, los países afectados (`hit`) y sus efectos en el juego (`eff`).
- `voz/`: la voz del reportero para cada noticia, en paquetes MP3 por idioma, con `index.json`.

Efectos (`eff`), lista de operaciones:

| Operación | Significado |
|---|---|
| `["t", v]` | Tensión mundial ±v |
| `["m"\|"e"\|"s"\|"h", país, v]` | Capital militar/económico/social/humano ±v. País: código, `IMP`, `EXP`, `ALL` o `ME` |
| `["base", país, k, v]` | Sube la base de un capital de un país rival |
| `["fav", empresa, v, país?]` | Favor de una empresa (solo si juegas con ese país) |
| `["drop", empresa, país]` | La empresa deja de trabajar con ese país |
| `["home", empresa, país]` | La empresa se muda a ese país |

Se actualiza automáticamente dos veces por semana desde el repositorio del juego
(`tools/news/aplicar.js` valida el boletín y `tools/news/publicar.py` lo copia aquí).
Todo el contenido son interpretaciones de juego de noticias públicas; los personajes y empresas del juego son ficticios.
