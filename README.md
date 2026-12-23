# Portfolio personal – Juan Pellicer Garrido

## Sobre mí

Soy Juan Pellicer Garrido, estudiante de Ingeniería Matemática e Informática. Este portfolio recoge mi trayectoria, mis proyectos y mis habilidades relacionadas con el desarrollo web y la programación.

## Web publicada

**URL:** [https://Fito144.github.io/portfolio/](https://Fito144.github.io/portfolio/)

## Contenido del portfolio

- **Inicio (`index.html`):** presentación personal y resumen de mis habilidades.
- **Proyectos (`proyectos.html`):** muestra de trabajos y proyectos realizados, incluyendo NutriGym.
- **Contacto (`contacto.html`):** formulario accesible para facilitar el contacto.
- **Sobre mí (`sobre-mi.html`):** trayectoria, línea temporal, vídeo, preguntas frecuentes y nivel de conocimientos.

## Recursos multimedia

- **Vídeo:** [Ver vídeo en YouTube](https://www.youtube.com/watch?v=WrEl7djH190).
- **Imágenes e iconos:** recursos propios del portfolio almacenados en la carpeta `img`.


## Estilos

El portfolio utiliza una única hoja de estilos externa,
`css/style.css`, compartida por las cuatro páginas HTML.

### Paleta de colores

La identidad visual utiliza una combinación de azul,
verde azulado y tonos neutros relacionados con la tecnología.

| Color | Modo claro | Modo oscuro |
|---|---|---|
| Fondo | #F8FAFC | #0F172A |
| Texto | #1E293B | #E2E8F0 |
| Primario | #1D4ED8 | #93C5FD |
| Primario hover | #1E40AF | #BFDBFE |
| Acento | #0F766E | #5EEAD4 |
| Superficie | #FFFFFF | #1E293B |
| Error | #B91C1C | #FCA5A5 |
| Borde | #64748B | #94A3B8 |
| Texto del botón | #FFFFFF | #0F172A |
| Fila alternativa | #F1F5F9 | #27354A |

### Contraste de colores

Contrastes calculados mediante la fórmula WCAG.

| Combinación | Modo claro | Modo oscuro |
|---|---|---|
| Texto sobre fondo | 13.98:1 | 14.48:1 |
| Texto sobre superficie | 14.63:1 | 11.87:1 |
| Enlaces sobre fondo | 6.41:1 | 9.90:1 |
| Enlaces sobre superficie | 6.70:1 | 8.11:1 |
| Texto del botón | 6.70:1 | 9.90:1 |
| Texto del botón en hover | 8.72:1 | 12.56:1 |
| Acento sobre fondo | 5.23:1 | 12.07:1 |
| Error sobre superficie | 6.47:1 | 7.71:1 |
| Borde sobre superficie | 4.76:1 | 5.71:1 |
| Texto sobre fila alternativa | 13.35:1 | 10.05:1 |

Los pares de texto indicados superan el contraste mínimo
AA de 4.5:1. Las sombras se utilizan únicamente como
elementos decorativos.

### Tipografía

Se utiliza la fuente Roboto de Google Fonts,
con Arial y sans-serif como alternativas.

La escala tipográfica utiliza unidades rem y los párrafos
tienen una anchura máxima de 65ch para mejorar la legibilidad.

### Maquetación

- Flexbox para la cabecera, el menú, las tarjetas y el pie.
- CSS Grid para la rejilla de proyectos.
- Grid Template Areas para la página Sobre mí.
- Position sticky para mantener visible la cabecera.
- Position absolute para las insignias de los proyectos.

### Diseño responsive

La web está desarrollada siguiendo el enfoque mobile first.

| Breakpoint | Dispositivo |
|---|---|
| Base | Móviles |
| 48rem (768 px) | Tablets |
| 64rem (1024 px) | Ordenadores |

La página de proyectos está diseñada para mostrar una columna
en móvil, dos en tablet y tres en paralelo en escritorio,
manteniendo las categorías originales.

### Accesibilidad

- Foco visible mediante :focus-visible.
- Enlace para saltar al contenido principal.
- Estados interactivos mediante :hover.
- Errores del formulario mediante :user-invalid.
- Modo oscuro mediante prefers-color-scheme.
- Transiciones condicionadas a prefers-reduced-motion.

### Tecnologías utilizadas

- HTML5.
- CSS3.
- Google Fonts.
- Git y GitHub Pages.

## Autor

Juan Pellicer Garrido
