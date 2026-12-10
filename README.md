# Constructor de listas colapsables

Aplicación web para crear manuales, guías y listas interactivas con secciones desplegables. Permite editar el contenido, personalizar su apariencia y exportar el resultado para compartirlo o imprimirlo.

Está diseñada como una solución **100 % autocontenida en un solo archivo (`index.html`)**, compatible con el protocolo `file://` y sin dependencias externas.

# GitHub Pages
[https://suarezec86.github.io/html-constructor-listas-colapsables/](https://suarezec86.github.io/html-constructor-listas-colapsables/)

## Funcionalidades

### Edición y diseño
- Editor visual con vista previa de los cambios.
- Título y subtítulo personalizables.
- Creación y edición de secciones colapsables.
- Contenido con formato de texto, como negritas, cursivas, subrayado y listas.
- Personalización de colores mediante códigos HEX.
- Configuración de tipografías y tamaños de texto.
- Incorporación de logotipo y aviso legal.

### Navegación del manual
- Búsqueda de palabras dentro del contenido.
- Apertura y cierre individual de las secciones.
- Opciones para expandir o contraer todas las secciones.

### Guardado y exportación
- Guardar el proyecto en un archivo JSON para continuar editándolo después.
- Cargar un proyecto guardado en formato JSON.
- Exportar el manual como un archivo HTML independiente.
- Exportar o imprimir el manual en PDF desde el navegador.

## Requisitos

- Un navegador web moderno.
- No requiere instalación, servidor ni conexión a internet (funciona directo vía `file://`).

## Cómo empezar

1. Descarga o clona este repositorio.
2. Abre `index.html` en tu navegador (puedes abrirlo con doble clic directo desde tu equipo).
3. Edita el título, subtítulo y contenido de las secciones.
4. Ajusta los colores, las tipografías, el logotipo y el aviso legal.
5. Guarda el proyecto en JSON para conservar una versión editable.
6. Exporta el manual a HTML o PDF cuando esté listo.

## Guardar y continuar un proyecto

El archivo JSON conserva la información del proyecto para que puedas volver a cargarla y seguir trabajando desde el editor.

**Recomendación:** conserva el JSON como archivo de trabajo y utiliza el HTML o el PDF para compartir la versión final del manual.

## Exportación

### HTML
Genera una versión independiente y autocontenida del manual que puedes abrir en un navegador y compartir como archivo.

La versión exportada incluye la navegación por secciones y la búsqueda del contenido.

### PDF
La opción de exportación a PDF abre el diálogo de impresión del navegador. Allí puedes seleccionar **Guardar como PDF**.

Para conservar los colores y fondos, activa **Gráficos de fondo** en las opciones de impresión, si tu navegador muestra esa configuración.

## Arquitectura y tecnologías

- **HTML5:** estructura principal del editor y de los manuales generados.
- **CSS3 (embebido):** estilos integrados dentro de `index.html` para evitar rutas externas rotas al abrir en local.
- **JavaScript Vanilla (embebido):** lógica completa de edición, búsqueda, exportación e importación JSON sin librerías ni frameworks externos.
- **Ejecución directa en el navegador:** arquitectura de archivo único compatible con `file://`.

## Licencia

Este proyecto se distribuye bajo la licencia **MIT** (libre uso, modificación y distribución).