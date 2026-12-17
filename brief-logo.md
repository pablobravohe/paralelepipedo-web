# Encargo: nuevo logo de Paralelepípedo

## Idea
El logo **es un paralelepípedo** dibujado como figura geométrica de cuaderno: un volumen en perspectiva, con las aristas visibles en línea sólida y las ocultas en línea punteada. Puede ser un **cubo** en vez de un rectángulo, visto desde el mismo ángulo y perspectiva que la referencia.

Referencia: `docs/referencias/paralelepipedo-referencia.webp`.

## Qué tomar de la referencia
- **Solo la estructura y los resaltados**, no los colores, letras ni estilo de ilustración:
  - Volumen en alambre (wireframe) visto desde arriba y en diagonal.
  - Aristas ocultas en línea punteada: es lo que lo hace leer como «geometría».
  - **Un vértice resaltado** con un punto de color.
  - **Una arista resaltada** con un trazo de color.
- No copies la ilustración ni el diseño de esa imagen: es solo una referencia del concepto.

## Qué tiene que lograr
- **Ultra identificable**: se reconoce a 16 px (favicon) y a 1.000 px.
- **Moderno**, no escolar: trazos limpios, proporciones cuidadas y esquinas y terminaciones pensadas. Que se sienta marca de tecnología para jóvenes, no lámina de geometría.
- Funciona en una tinta (monocromático), en positivo y en negativo.
- El vértice y la arista resaltados pueden ser el sello de la marca: por ejemplo, el punto puede funcionar solo como isotipo mínimo o animarse en la web.

## Exploración pedida
1. Haz **al menos 6 variantes** en SVG, en `assets/logo/exploracion/`. Varía:
   - Cubo frente a paralelepípedo alargado.
   - Grosor del trazo, de fino a grueso.
   - Punteado clásico frente a punteado más gráfico (puntos redondos o trazos cortos).
   - Qué vértice y qué arista se resaltan, y cómo (punto relleno, anillo, trazo grueso, color).
   - Versión con caras rellenas en tonos frente a solo alambre.
2. Para cada variante, prueba cómo se ve a **16, 32, 64 y 256 px**, y descarta las que se empastan a 16 px.
3. Elige **una** y entrégala en archivos separados, editables y con trazos convertidos a contornos:
   - `assets/logo/nuevo/isotipo.svg` (solo el símbolo)
   - `assets/logo/nuevo/logo-horizontal.svg` (símbolo + «Paralelepípedo»)
   - `assets/logo/nuevo/logo-monocromatico.svg`
   - `assets/logo/nuevo/favicon.svg` (simplificado para 16 px)
4. Escribe en `docs/logo-decision.md` por qué elegiste esa variante y qué descartaste.

## Colores y tipografía
- Usa la paleta de la marca: tinta `#1B1F3B` para el trazo, índigo `#3A36D6`, ámbar `#F5B83D` o coral `#F2674A` para el vértice y la arista resaltados, y fondo crema `#FFF9EF`.
- El logotipo va en Bricolage Grotesque.
- Mide el contraste del resaltado contra el fondo: mínimo 3:1.

## Después
Muéstrame las 6 variantes y espera mi elección antes de reemplazar el logo en `index.html`. Luego actualiza el favicon, el header, el footer y la animación de la portada para que usen el logo nuevo (por ejemplo: las aristas se dibujan solas al cargar y el vértice aparece al final; con prefers-reduced-motion, se muestra estático).
