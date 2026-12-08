# Misión Efesios

App familiar para memorizar el libro de Efesios en 12 semanas. Responder en español rioplatense.

## Archivo
- `index.html`: toda la app (HTML, CSS y JavaScript, sin dependencias ni compilación). Solo carga tipografías de Google Fonts.

## Qué tiene
- Jugadoras: Numi (10), Vicky (12), Pili (14) y Mamá.
- 12 semanas que cubren los 155 versículos (constante `W`: título, pasajes, premio, preguntas y desafío).
- Mapa del libro: Efesios en dos mitades (cap. 1–3 "Quiénes somos", cap. 4–6 "Cómo vivimos", bisagra en 4:1), camino dibujado con las 12 semanas (`trail`) y palabra clave + idea central por semana (`IDEA`, `HALF`). Textos propios, sin copiar videos ni marcas.
- Juegos: Leer, Tapar, Armar, Iniciales (primera letra + rayitas según el largo, se toca para espiar; da 1 estrella y pasa a De memoria), De memoria y Unir mitades. Repaso diario y estrellas.
- Numi usa su propio texto (documentos `n1`-`n6`); las demás comparten `c1`-`c6`.

## Publicación
- Está en Vercel, conectado a este repo: cada push a `main` dispara un deploy automático. Las hijas entran desde sus celulares por esa URL.
- Los cambios en otras ramas no se publican hasta que llegan a `main`.

## Datos
- Avance: `p0`-`p3` (`nombre`, `ok`, `estrellas`). Notas: `s0`-`s11`.
- Publicada como artifact de Claude usa su base de datos (colección `efesios`). Fuera de Claude `window.claude` no existe y guarda en `localStorage`, por dispositivo.
- El texto bíblico no viene incluido: se pega desde la app. No incorporar traducciones con derechos de autor al código ni publicarlas.

## Estilo pedido
- Colores suaves y estéticos, sin cruces ni aspecto muy religioso (que no incomode a las adolescentes).

## Pendiente
- Botón "Escuchar": se adaptó para iPhone (limpia la cola de voz, voz en español elegida a mano, lectura por frases, tocar de nuevo frena) y muestra un diagnóstico "v2" si no arranca. En el iPhone 17 seguía sin sonar ("no respondió"): falta el texto completo del diagnóstico.
