# Instrucciones para agentes (Freebuff u otro)

Este repositorio es el sitio web de **Paralelepípedo**, una plataforma chilena de clases particulares (PAES, reforzamiento escolar, idiomas, música y otras materias) con profesores verificados y portales conectados para apoderado, estudiante y profesor.

Lee también `docs/brief.md` (reglas de negocio vigentes) antes de cambiar cualquier texto.

## Paso 1 — Investigar antes de diseñar (obligatorio)

No escribas código hasta terminar este paso.

1. Abre https://www.webdesignawards.io/top-100-websites-2026 y revisa **cada sitio** de la lista. La página muestra solo una parte; usa el botón «Reveal all» o equivalente para ver el ranking completo.
2. Abre https://www.awwwards.com/ y revisa el **Site of the Day**, los **nominados** y los **Sites of the Day recientes**.
3. Visita cada sitio. Para cada uno anota en `docs/investigacion-referencias.md`:
   - URL y nombre
   - Qué hace bien: tipografía, color, layout, ilustración, animación, microinteracciones, navegación móvil
   - Qué idea concreta sirve para Paralelepípedo, y en qué pantalla
   - Qué NO copiar (por accesibilidad, rendimiento o porque no calza con una marca para jóvenes y familias)
4. Si un sitio no carga o bloquea al agente, anótalo como «no revisado» y sigue. No inventes lo que no viste.
5. Cierra el documento con un resumen de 10 patrones a aplicar, ordenados por impacto.

## Paso 2 — Aplicar al sitio

- **Adaptar, no copiar.** Nada de logos, ilustraciones, textos ni código de otros sitios.
- Objetivo: que un joven de 13 a 18 años *quiera* usar el sitio, y que el apoderado confíe al pagar. Nada que parezca sitio escolar o institucional.
- Mantén las decisiones de marca:
  - Colores «Tinta y sol»: fondo `#FFF9EF`, texto `#1B1F3B`, botón `#3A36D6`; acentos ámbar `#F5B83D`, coral `#F2674A`, menta `#7FE0CF`, lila `#B9B5FF`; verificado `#0B6B43` sobre `#E1F5EA`, siempre con ✓ y texto.
  - Logo: se está rediseñando como un paralelepípedo o cubo en alambre, con aristas ocultas punteadas, un vértice y una arista resaltados. Sigue `docs/brief-logo.md`. Hasta que se elija el nuevo, se usa el actual de `assets/logo/`.
  - Tipografías: Bricolage Grotesque (titulares) e Inter (interfaz).
  - Mensaje principal: «Encuentra a quien te ayude a aprender».
- Accesibilidad no negociable: contraste WCAG AA medido (no estimado), foco visible, navegación por teclado, objetivos táctiles de al menos 44 px y `prefers-reduced-motion` respetado. El contenido y los botones aparecen de inmediato: la animación nunca bloquea.
- Los datos de ejemplo llevan la etiqueta «Ejemplo». Lo no confirmado va como `[POR DEFINIR]`. No inventes precios, cifras, reseñas ni testimonios.
- No rompas el recorrido: Inicio → Resultados → Perfil → Reserva → Confirmación, ni los portales (`#portal-apoderado`, `#portal-estudiante`, `#portal-profesor`).

## Paso 3 — Verificar

- Prueba en 390 px (celular) y 1366 px (escritorio).
- Recorre: buscar una clase PAES y otra de música, comparar, abrir la verificación de un profesor, llegar al resumen de reserva, y confirmar una solicitud desde el portal del profesor.
- Ningún enlace vacío, ningún desborde horizontal, ningún error en la consola.

## Estructura

- `index.html`: sitio completo (HTML, CSS y JS en un solo archivo, rutas por `#hash`).
- `assets/logo/`: logo horizontal, monocromático y favicon en SVG.
- `docs/brief.md`: reglas de negocio vigentes.
- `docs/brief-logo.md`: encargo del logo nuevo.
- `docs/investigacion-referencias.md`: lo crea el agente en el Paso 1.
