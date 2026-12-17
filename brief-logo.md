# Logo de Paralelepípedo

## Decisión vigente
El logo son **cuatro diagonales de un paralelepípedo que se cruzan en el centro**. Va en un solo color (usa `currentColor`), sin caja y sin letras. Se reconoce a 16 px y a tamaño grande.

## Archivo oficial
- Ruta: `assets/logo/logo.svg`.
- Código exacto, sin modificarlo:

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="-5.2 -2.9 126.4 213.8" fill="none"><path fill-rule="evenodd" fill="currentColor" d="M71.3,67.6L79.8,25.1L68.1,22.8L58.7,69.5L47.9,-0.9L36.0,0.9L48.3,80.4L4.8,20.4L-4.8,27.5L50.8,104.4L-5.2,205.0L5.2,210.9L44.6,140.3L36.1,182.8L47.8,185.1L57.2,138.4L68.0,208.9L79.9,207.0L67.7,127.6L111.1,187.5L120.8,180.4L65.1,103.5L121.2,2.9L110.7,-2.9Z"/></svg>
```

## Uso
- Favicon: `assets/logo/logo.svg`.
- Header, footer y portada: el mismo símbolo en línea, heredando el color del texto o del fondo.
- Uso horizontal: símbolo + «Paralelepípedo» en la grotesca fuerte de titulares.
- Se usa en negro `#0B0B0C` sobre blanco, en blanco sobre negro o en naranjo `#FF4500`. Sobre naranjo, el texto y el logo van en negro.
- Medida mínima: 16 px de alto. Objetivo táctil del enlace del header: al menos 44 px.

## Colores y tipografía
- Paleta: negro `#0B0B0C`, blanco y naranjo fuerte `#FF4500` como único color protagonista.
- Sobre naranjo, el texto va siempre en negro. Nunca texto chico naranjo sobre blanco.
- La alerta roja usa un rojo más oscuro, siempre con ícono y texto.
- Tipografías: grotesca fuerte de licencia abierta en titulares (Archivo sugerida) e Inter en la interfaz. Ya no se exige Bricolage Grotesque.

## Después
- Actualiza el favicon, el header, el footer y la portada en `index.html`.
- El símbolo puede animarse en la portada (por ejemplo, las diagonales se dibujan al cargar). Con `prefers-reduced-motion`, se muestra estático y todo el contenido aparece de inmediato.
- No hay que explorar variantes ni esperar elección: esta es la versión aprobada.
