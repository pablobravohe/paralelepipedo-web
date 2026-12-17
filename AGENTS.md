# Instrucciones para agentes (Freebuff u otro)

Este repositorio es el sitio web de **Paralelepípedo**, una plataforma chilena de clases particulares (PAES, reforzamiento escolar, idiomas, música y otras materias) con profesores verificados y portales conectados para apoderado, estudiante y profesor.

Lee también `brief.md` (reglas de negocio vigentes), `brief-logo.md` y `index.html` antes de cambiar cualquier texto.

## Reglas de negocio vigentes (resumen)

1. **Tarifa**: 10% la familia y 10% el profesor, sobre el precio de la clase. La familia paga su 10% encima del precio (con el portal incluido). El profesor recibe el precio completo y paga su 10% aparte. Ejemplo: clase de $30.000 → la familia paga $33.000, al profesor le quedan $27.000 y Paralelepípedo recibe $6.000.
2. **Precios del profesor**: mínimo $10.000 y solo en escalones de $5.000. Puede poner precios distintos según la duración (30, 60 o 90 min). La duración se muestra siempre junto al precio.
3. **Primera clase de cada estudiante**: Paralelepípedo cubre el 10% de la familia, que paga solo el precio. Desde la segunda se cobra y se avisa al reservar, con la tarifa tachada.
4. **Conversación de diagnóstico**: gratis, de 15 minutos, online en la plataforma, voluntaria para el profesor y sin pago. Es la base. Nunca llamarla «clase gratis».
5. **Grabaciones**: solo la primera clase de cada profesor con un estudiante y las que pida el apoderado. En las clases online el apoderado puede entrar sin avisar, hay botón de alerta y queda registro del chat y de las entradas y salidas.
6. **Logo**: cuatro diagonales de un paralelepípedo que se cruzan en el centro, en un solo color, sin caja ni letras. Archivo oficial: `assets/logo/logo.svg` (código exacto en `brief-logo.md`; no se modifica).
7. **Color**: negro `#0B0B0C`, blanco y naranjo fuerte `#FF4500` como único color protagonista. Sobre naranjo, el texto va siempre en negro. Nunca texto chico naranjo sobre blanco. La alerta roja usa un rojo más oscuro con ícono y texto. Reemplaza la paleta «Tinta y sol».

## Paso 1 — Investigar antes de diseñar (obligatorio)

No escribas código hasta terminar este paso.

1. Abre https://www.webdesignawards.io/top-100-websites-2026 y revisa **cada sitio** de la lista. La página muestra solo una parte; usa el botón «Reveal all» o equivalente para ver el ranking completo.
2. Abre https://www.awwwards.com/ y revisa el **Site of the Day**, los **nominados** y los **Sites of the Day recientes**.
3. Visita cada sitio. Para cada uno anota en `investigacion-referencias.md`:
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
  - Colores: negro `#0B0B0C`, blanco y naranjo fuerte `#FF4500` como único color protagonista. Sobre naranjo, el texto va siempre en negro. Nunca texto chico naranjo sobre blanco. La alerta roja usa un rojo más oscuro con ícono y texto.
  - Logo: cuatro diagonales de un paralelepípedo que se cruzan en el centro, en un solo color, sin caja ni letras. Usa `assets/logo/logo.svg` sin modificar su código; sigue `brief-logo.md`.
  - Tipografías: grotesca fuerte de licencia abierta en titulares (Archivo sugerida) e Inter en la interfaz. Ya no se exige Bricolage Grotesque.
  - Mensaje principal: «Encuentra a quien te ayude a aprender».
- Accesibilidad no negociable: contraste WCAG AA medido (no estimado), foco visible, navegación por teclado, objetivos táctiles de al menos 44 px y `prefers-reduced-motion` respetado. El contenido y los botones aparecen de inmediato: la animación nunca bloquea.
- Los datos de ejemplo llevan la etiqueta «Ejemplo». Lo no confirmado va como `[POR DEFINIR]`. No inventes precios, cifras, reseñas ni testimonios.
- No rompas el recorrido: Inicio → Resultados → Perfil → Reserva → Confirmación, ni los portales (`#portal-apoderado`, `#portal-estudiante`, `#portal-profesor`).
- No agregues servicios externos, anuncios, analítica, rastreo ni dependencias nuevas sin aprobación de Pablo.

## Paso 3 — Verificar

- Prueba en 390 px (celular) y 1366 px (escritorio).
- Recorre: buscar una clase PAES y otra de música, comparar, abrir la verificación de un profesor, llegar al resumen de reserva, y confirmar una solicitud desde el portal del profesor.
- Ningún enlace vacío, ningún desborde horizontal, ningún error en la consola.

## Estructura

- `index.html`: sitio completo (HTML, CSS y JS en un solo archivo, rutas por `#hash`).
- `assets/logo/logo.svg`: logo oficial (cuatro diagonales, un solo color, sin caja ni letras).
- `brief.md`: reglas de negocio vigentes.
- `brief-logo.md`: encargo y código exacto del logo.
- `knowledge.md` y `AGENTS.md`: instrucciones para agentes.
- `investigacion-referencias.md`: lo crea el agente en el Paso 1.
