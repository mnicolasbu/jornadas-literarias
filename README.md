# Versos y Dragones: Jornadas literarias

PEC 2 de Herramientas HTML y CSS II (M4.258, UOC). Sitio de cuatro páginas para unas jornadas y un concurso literario de fantasía y poesía, ambientado en Murcia.

- **Web:** https://versos-y-dragones.netlify.app
- **Repositorio:** https://github.com/mnicolasbu/jornadas-literarias

## Autor

- **Nombre:** Manuel Nicolás Budesca
- **GitHub:** [mnicolasbu](https://github.com/mnicolasbu)
- **Asignatura:** Herramientas HTML y CSS II (M4.258), UOC
- **Entrega:** PEC 1¡2

## Páginas

| Página | Fichero | Técnica principal |
|---|---|---|
| Portada | `index.html` | CSS Grid con fallback `@supports` |
| Ponentes | `ponentes.html` | Flexbox |
| Artículo | `articulo.html` | `:has()`, `:is()` y `:where()` |
| Concurso | `concurso.html` | `svh`, `cqi`, `oklch()` y `display-p3` |

`@container` se usa en las cuatro páginas y `@layer` en dos.

## Stack

- UOC Boilerplate v3.14.0 (Parcel v2)
- Sass con `@use`, BEM y Stylelint
- Bootstrap 5 y Font Awesome, instalados con npm

## Uso

Requiere Node.js 22 o superior.

```bash
npm install
npm run dev      # servidor de desarrollo
npm run lint     # Stylelint
npm run build    # compila en dist/
```

## Imágenes

Todas proceden de Unsplash. Autores y enlaces en [ATRIBUCIONES.md](ATRIBUCIONES.md).

Los textos, nombres de ponentes, premios y fechas son ficticios.
