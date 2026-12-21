# Bingo musical

Juego web para adivinar canciones escuchando un trocito. Mitad en español y mitad en inglés.

- **Modo fácil (bingo):** 10 canciones en orden, 10 segundos cada una. Apuntas tu respuesta y al final pulsas **RESUELVE** para ver todas.
- **Modo difícil:** empiezas con 0,1 s y puedes pedir más (0,3 · 0,5 · 1 · 5 · 10 s). Cuanto antes aciertes, más puntos. Con el interruptor **Inicio / Momento** eliges si suena desde el principio del fragmento o desde la parte más intensa.

## Cómo se usa

Abre `index.html` en Safari, Chrome o Firefox. No necesita servidor ni instalar nada.

Los fragmentos de 30 s y las portadas vienen de la API de búsqueda de iTunes (gratis y sin clave).

## Añadir canciones

Cada categoría es un archivo en `canciones/`. Cada canción es una línea:

```js
["Título", "Artista", "es", {film: "Película|Otro nombre", alt: ["otra respuesta válida"], coll: "texto del álbum"}],
```

- El idioma es `"es"` o `"en"`. Cada partida coge 5 de cada.
- `film`, `alt` y `coll` son opcionales. `coll` sirve para forzar una versión concreta (por ejemplo `"castellano"` para los doblajes de España).
- Para crear una categoría nueva, copia uno de los archivos, cambia el nombre y añade su `<script src="canciones/...">` en `index.html`.
