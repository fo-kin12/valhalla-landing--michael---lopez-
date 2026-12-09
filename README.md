# Valhalla · Landing page

Landing page de **Valhalla**, startup de Medellín que audita la calidad y la seguridad del software de pymes latinoamericanas. Sitio de una sola página construido con **HTML5 semántico y CSS vanilla**, mobile-first, **sin JavaScript** y publicado en GitHub Pages.

| | |
|---|---|
| **Nombre completo** | _Michael Andres  lopez_ |
| **Clan** | Ritchie |
| **Cohorte** | _   Cohorte 8_ |
| **Repositorio** | https://github.com/USUARIO/valhalla-landing-michael-lopez |
| **Sitio publicado** | https://USUARIO.github.io/valhalla-landing-nombre-apellido/ |

---

## Capturas

| Móvil (375 px) | Escritorio (1440 px) |
|---|---|
| ![Vista móvil a 375 px](assets/img/screenshots/mobile-375.png) | ![Vista de escritorio a 1440 px](assets/img/screenshots/desktop-1440.png) |

**Validador W3C:** _agregar aquí la captura de https://validator.w3.org con la URL publicada_ → `assets/img/screenshots/w3c-validator.png`

---

## Estructura

```
valhalla-landing-nombre-apellido/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/          # ilustración, avatares y capturas
│   └── icons/        # favicon
├── README.md

```

## Cómo verlo en local

No requiere instalación ni npm: abre `index.html` en el navegador (o usa la extensión *Live Server* de VS Code).

---

## Tecnologías

- HTML5 semántico (`header`, `nav`, `main`, `section`, `aside`, `figure`, `blockquote`, `details`, `footer`).
- CSS vanilla con variables (tokens del sistema de diseño), Flexbox, Grid, `clamp()`, `scroll-snap`, `:target` y `:has()`.
- Tipografía Inter desde Google Fonts (400, 500, 600 y 700).
- Plus A: hoja de estilos de Bootstrap 5.3.3 por CDN, usada solo en la sección `#pricing`.

---

## Decisiones técnicas

### 1. Etiquetas semánticas en lugar de `<div>`
Cada bloque usa la etiqueta que describe su significado: `<header>` y `<nav>` para la navegación, `<main>` con una `<section>` por bloque (cada una enlazada a su título con `aria-labelledby`), `<aside>` para el boletín porque es contenido complementario a las preguntas, y `<ul>` para los servicios y testimonios porque son listas. Cada testimonio es un `<figure>` con `<blockquote>` (la cita) y `<figcaption>` + `<cite>` (quién lo dice). Hay un solo `<h1>` y la jerarquía baja a `<h2>` por sección y `<h3>` por servicio o plan; la sección de preguntas tiene un `<h2>` oculto visualmente para no romper esa jerarquía. También agregué un enlace "Saltar al contenido principal", etiquetas `<label>` (ocultas visualmente) en los campos de correo y estados `:focus-visible` en todo lo interactivo, para que la página se pueda usar solo con teclado.

### 2. Menú, preguntas y carrusel sin JavaScript
- **Menú móvil:** patrón *checkbox + label*. El `<input type="checkbox">` guarda el estado abierto/cerrado; el `<label>` funciona como botón y, con `.menu-toggle:checked ~ .main-nav`, se muestra la lista. El checkbox no usa `display: none` sino que se oculta visualmente, así sigue siendo enfocable con Tab y se activa con la barra espaciadora. Desde 56em el checkbox y el botón desaparecen y la navegación se ve en línea.
- **Preguntas frecuentes:** `<details>` y `<summary>`, el acordeón nativo de HTML: es accesible con teclado y lector de pantalla sin escribir lógica.
- **Testimonios:** la pista es un Grid con `grid-auto-flow: column`, `overflow-x: auto` y `scroll-snap-type`, así que se desliza con el dedo, el trackpad o la rueda. Los 3 indicadores son enlaces a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`: al hacer clic, el navegador desplaza la pista hasta esa tarjeta. Con `:target` la tarjeta elegida se pinta en color acento y con `:has()` se marca el indicador activo. `scroll-margin-top` evita que el título quede oculto tras el encabezado fijo.

### 3. Grid para el layout de las secciones, Flexbox para los componentes
Uso **Grid** cuando hay dos dimensiones o columnas que deben alinearse: las secciones Nosotros, Cómo funciona y Preguntas pasan de 1 a 2 columnas con `grid-template-columns: repeat(2, minmax(0, 1fr))` en escritorio, y el carrusel se arma con columnas implícitas. Uso **Flexbox** para alinear elementos en una sola línea: la barra de navegación, cada servicio (ícono + texto), el encabezado de testimonios (título + indicadores, con `flex-wrap`) y el pie de página. El diseño es **mobile-first**: los estilos base son para 320 px y dos `min-width` (40em y 56em) agregan los cambios de tablet y escritorio. Los tamaños de texto usan `clamp()` para crecer de forma fluida sin más breakpoints.

### Otras decisiones
- **Tokens:** todos los colores, radios y la fuente viven en variables de `:root` con los nombres del sistema de diseño (`--color-accent`, `--radius-pill`, etc.).
- **Nombres de clases** en inglés con BEM (`subscribe-form__input`, `testimonial-card__quote`), que además evita choques con las clases de Bootstrap (`.btn`, `.card`, `.container`, `.badge`).
- **Formularios:** `type="email"` + `required` para la validación nativa. Si el correo escrito no es válido, el borde cambia a `--color-error` y aparece un mensaje de texto (no se depende solo del color).
- **Imágenes:** ilustraciones SVG propias (ligeras, nítidas en cualquier pantalla) con `width`, `height` y `loading="lazy"`; los avatares son decorativos (`alt=""`) porque el nombre ya está en el texto.
- **Accesibilidad de movimiento:** `prefers-reduced-motion` desactiva transiciones y el desplazamiento suave.

---

## Plus realizados

### Plus A · Bootstrap 5.3 (solo CSS) — sección "Precios"
**¿Por qué Bootstrap y no Tailwind?** Porque la opción de Bootstrap se carga con una sola etiqueta `<link>` y no necesita ningún `<script>`, así que la página sigue cumpliendo "cero JavaScript" al 100 %. Además permite practicar cómo adaptar un framework sin editar su archivo.

- Hoja cargada desde `https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css`, **antes** de `css/styles.css`.
- Grid de Bootstrap: `row row-cols-1 row-cols-lg-3 g-4` (1 columna en móvil, 3 en escritorio).
- Cada plan es un `card`, los beneficios un `list-group list-group-flush` y el plan Pro lleva un `badge` "Más popular".
- `data-bs-theme="dark"` en la sección y sobrescritura de variables **solo dentro de `#pricing`** (`--bs-body-bg`, `--bs-body-color`, `--bs-body-font-family`, `--bs-primary-rgb`, `--bs-card-bg`, `--bs-btn-bg`…).
- Utilidades para espaciado, alineación y texto (`py-5`, `mb-4`, `d-flex`, `text-center`, `fw-bold`, `mt-auto`…).
- Para que el *reboot* de Bootstrap no cambie el resto de la página, `styles.css` (que carga después) redefine los estilos base de cada elemento: márgenes de títulos y párrafos, listas, enlaces, botones, fuente y altura de línea.


---

## Retos y soluciones

1. **Cerrar el menú móvil sin JavaScript.** Con el patrón checkbox, el menú no se cierra solo al tocar un enlace. Lo dejé así porque es una limitación aceptada del patrón: el botón (que se convierte en una X) siempre está visible para cerrarlo, y en escritorio el problema no existe.
2. **Bootstrap afectaba toda la página.** Al cargar Bootstrap cambiaron los márgenes de títulos, el subrayado de enlaces y la sangría de las listas. Lo resolví redefiniendo esos estilos base en `styles.css` y nombrando mis clases con BEM para no chocar con las de Bootstrap.
3. **El salto a `#testimonial-n` dejaba el título oculto.** Al usar enlaces de ancla, el navegador alineaba la tarjeta con el borde superior, debajo del encabezado fijo. Lo resolví con `scroll-padding-top` en `html` y `scroll-margin-top` en las tarjetas.
4. **Feedback de error accesible.** Pintar el borde de rojo no basta para personas que no distinguen colores; agregué un mensaje de texto que aparece con el selector `:invalid ~ .subscribe-form__error`.
