# Misión Efesios

App familiar para memorizar el libro de Efesios en 12 semanas. Responder en español rioplatense.

## Archivo
- `index.html`: toda la app (HTML, CSS y JavaScript, sin dependencias ni compilación). Solo carga tipografías de Google Fonts.

## Qué tiene
- Jugadoras: Numi (10), Vicky (12), Pili (14) y Mamá.
- 12 semanas que cubren los 155 versículos (constante `W`: título, pasajes, premio, preguntas y desafío).
- Juegos: Leer, Tapar, Armar, Iniciales, De memoria y Unir mitades. Repaso diario y estrellas.
- Numi usa su propio texto (documentos `n1`-`n6`); las demás comparten `c1`-`c6`.

## Datos
- Avance: `p0`-`p3` (`nombre`, `ok`, `estrellas`). Notas: `s0`-`s11`.
- Publicada como artifact de Claude usa su base de datos (colección `efesios`). Fuera de Claude `window.claude` no existe y guarda en `localStorage`, por dispositivo.
- El texto bíblico no viene incluido: se pega desde la app. No incorporar traducciones con derechos de autor al código ni publicarlas.

## Estilo pedido
- Colores suaves y estéticos, sin cruces ni aspecto muy religioso (que no incomode a las adolescentes).

## Pendiente
- El botón "Escuchar" no sonó en un iPhone 17 dentro de Claude. Falta probarlo como página independiente.
- Las hijas son menores y no usan Claude: para que entren desde sus celulares, publicar `index.html` en un hosting web.
