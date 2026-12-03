# Infinity Park Hotel

Sitio estático de Hotel Infinity (Plaza Italia, Santiago). La raíz contiene una maqueta inicial con contenido de ejemplo y `propuesta-2/` contiene la propuesta de rediseño con fotos del hotel, habitaciones, Coffee & Cowork y formulario de reserva.

## Tecnología

- HTML, CSS y JavaScript sin librerías ni paso de compilación.
- Raíz: estilos en `assets/css/styles.css` y script en `assets/js/main.js` (menú móvil, año del pie y reserva simulada). Fuentes Playfair Display e Inter desde Google Fonts.
- `propuesta-2/`: un solo `index.html` con el CSS y el JavaScript embebidos. Fuentes Cormorant Garamond y Jost desde Google Fonts.

## Archivos principales

| Archivo | Qué contiene |
|---|---|
| `index.html` | Maqueta inicial (hero, habitaciones, experiencias, galería, testimonios, contacto) |
| `assets/` | CSS y JavaScript de la maqueta inicial |
| `propuesta-2/index.html` | Propuesta 2 completa |
| `propuesta-2/assets/` | Fotos, logos en SVG y PNG, favicons e íconos |
| `propuesta-2/logos/` | Índice de variantes de logo y una copia de la propuesta por variante (`actual`, `cinta`, `monograma-in`, `puntos`), con `noindex` |

## Ver en local

En la raíz del repositorio:

```bash
python3 -m http.server 8000
```

- Maqueta inicial: http://localhost:8000/
- Propuesta 2: http://localhost:8000/propuesta-2/
- Variantes de logo: http://localhost:8000/propuesta-2/logos/

## Publicación

- GitHub Pages publica la raíz del repositorio.
- `propuesta-2/` se publica en Vercel, en un proyecto conectado al repositorio: cada cambio en la rama principal se publica solo. La URL canónica declarada en la página es https://hotel-infinity-propuesta-2.vercel.app/.
