# Adam Keyes | Portfolio

He maquetado el portfolio de Adam Keyes con HTML y Sass a partir del diseño del cuarto ejercicio de CSS. En una sola página se pueden consultar sus habilidades, explorar seis proyectos y acceder al formulario de contacto.

![Portada de escritorio con la presentación de Adam Keyes a la izquierda, su retrato a la derecha y los iconos de redes sociales en la parte superior](docs/portada.png)

## Cómo ver el proyecto

1. Descarga o clona el repositorio y abre la carpeta en Visual Studio Code.
2. Con la extensión **Live Server** instalada, haz clic derecho en [index.html](index.html) y selecciona **Open with Live Server**.

El repositorio incluye el [CSS compilado](css/style.css). Puedes ver la web sin instalar Sass. Recomiendo usar un servidor local porque, al abrir el HTML con doble clic, algunos navegadores bloquean los SVG que uso como máscaras para colorear los iconos.

## Cómo resolví el diseño

### Del móvil al escritorio

Partí de la vista móvil de Figma. En pantallas pequeñas coloqué el retrato encima de la presentación. Al llegar a tablet, moví la foto al lateral derecho para que el texto y la imagen compartieran la misma fila.

| Móvil · 375 px | Tablet · 768 px |
|:---:|:---:|
| <img src="docs/portada-movil.png" width="225" alt="Retrato centrado bajo las redes sociales, seguido del saludo y el enlace de contacto"> | <img src="docs/portada-tablet.png" width="420" alt="Presentación junto al retrato y lista de habilidades en dos columnas"> |

Usé **Flexbox** para alinear los iconos de las redes sociales en una fila y **CSS Grid** para distribuir las habilidades y los proyectos. Desde **768 px**, ambas secciones pasan de una a dos columnas. Desde **1200 px**, las habilidades ocupan tres columnas y los proyectos conservan dos para que las imágenes sigan teniendo espacio.

### Decoraciones e iconos SVG

Coloqué los anillos como fondo de la presentación y de la sección de contacto. Para poder mover el círculo de la portada independientemente de los anillos, lo añadí al pseudoelemento `::after`.

En los [iconos de las redes sociales](sass/components/_icons.scss) usé `mask-image` para recortar el fondo con la silueta de cada SVG. Con `currentColor`, el fondo toma el color del enlace. Así, cuando pasas el ratón por encima o llegas al enlace con **Tab**, el icono cambia de blanco a verde sin tener que guardar dos versiones del dibujo.

### Tarjetas de proyectos

En escritorio con ratón, coloqué la imagen y los enlaces en la misma celda de Grid. Así, la capa oscura de las acciones cubre solo la foto y deja visible el título. En [los estilos de las tarjetas](sass/components/_cards.scss) cambié la opacidad de esa capa de `0` a `1` en dos casos.

- Con `:hover`, cuando el puntero está sobre la tarjeta.
- Con `:focus-within`, cuando uno de sus enlaces recibe el foco. Puedes probarlo recorriendo la página con **Tab**.

En pantallas táctiles dejé los enlaces visibles debajo de la imagen para que se puedan pulsar directamente.

### Validación del formulario

Usé los atributos `required` y `type="email"` para que el navegador compruebe los datos. En [los estilos del formulario](sass/layout/_forms.scss) usé `:focus` para resaltar en verde el campo activo y `:user-invalid` para mostrar el borde rojo, el icono y el mensaje de error. Así evité que todos los campos obligatorios aparecieran en rojo al abrir la página.

Para probarlo, pulsa **Contact me**, escribe un correo incompleto e intenta enviar el mensaje. El aviso desaparece al corregir la dirección. La validación funciona sin JavaScript y el formulario de este ejercicio no envía datos.

Los proyectos son ejemplos del ejercicio. **View project** abre la imagen de cada proyecto y **View code** apunta al repositorio de este portfolio. Los iconos sociales llevan a las páginas de inicio de cada red.

## Cómo organicé Sass

El punto de entrada es [sass/style.scss](sass/style.scss). Dividí los estilos en cuatro carpetas para poder modificar cada parte por separado.

| Carpeta | Contenido |
|---|---|
| [abstracts](sass/abstracts) | Variables de color, tipografía y anchos de pantalla, junto con los mixins para tablet y escritorio. |
| [base](sass/base) | Reset, estilos generales y tipografía. |
| [components](sass/components) | Tarjetas, iconos, enlaces y barra social compartida entre la cabecera y el pie. |
| [layout](sass/layout) | Distribución de la cabecera, presentación, habilidades, proyectos, formulario y pie de página. |

Centralicé los anchos de tablet y escritorio en [variables](sass/abstracts/_variables.scss) y creé [mixins](sass/abstracts/_mixins.scss) para reutilizar las consultas de medios. Por ejemplo, así ajusté la separación entre los iconos de las redes sociales.

```scss
.redes {
    display: flex;
    gap: 2px;

    @include a.tablet() {
        gap: 12px;
    }
}
```

Al compilar, Sass coloca el bloque de `@include a.tablet()` dentro de una consulta de medios que se aplica desde 768 px. En escritorio se mantienen los 12 px de separación, así que aquí no necesité añadir `@include a.desktop()`.

También reutilicé `@include a.button()` en los enlaces subrayados y en el botón de envío para que compartieran la tipografía, el subrayado y los cambios de color.

## Cómo modificar los estilos

Edita los archivos `.scss` y activa **Watch Sass** en la extensión **Live Sass Compiler**. Configura la salida en `css/style.css`, que es el archivo que carga el HTML.

La fuente **Space Grotesk** se carga localmente en formato WOFF2. Su [licencia](assets/fonts/LICENSE) se incluye junto al archivo de la fuente.
