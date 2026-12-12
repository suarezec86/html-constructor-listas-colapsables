# Constructor de listas colapsables

Aplicación web para crear manuales, guías y listas interactivas con secciones desplegables. Permite editar el contenido directamente sobre la vista previa, organizar jerarquías, personalizar su apariencia y exportar el resultado para compartirlo o imprimirlo[cite: 1, 3].

Está diseñada como una solución **100 % autocontenida en un solo archivo (`index.html`)**, compatible con el protocolo `file://` y sin dependencias externas[cite: 1, 3].

## Demo en línea (GitHub Pages)
[https://suarezec86.github.io/html-constructor-listas-colapsables/](https://suarezec86.github.io/html-constructor-listas-colapsables/)[cite: 3]

---

## Funcionalidades

### Edición directa y diseño visual
- **Modo Edición / Modo Lectura:** interruptor en la barra superior para alternar entre la edición activa y una vista limpia de consulta[cite: 1].
- **Tema Claro / Tema Oscuro:** cambio rápido de apariencia de la interfaz desde la barra superior[cite: 1].
- **Edición en vivo (`contenteditable`):** modifica el título, subtítulo, notas/disclaimer y el contenido de cada sección haciendo clic directamente sobre el texto[cite: 1].
- **Borrado rápido:** botón de borrador integrado en campos de texto, títulos y cuerpos de sección para limpiar contenido en un clic[cite: 1].
- **Paletas de color HEX por elemento:** selector de color individual (picker visual + código HEX) para el título, subtítulo, logotipo, recuadro de notas, buscador, cabeceras, cuerpos e íconos de sección[cite: 1].
- **Control tipográfico granular:** configuración de fuente (`Arial`, `Calibri`, `CIBFont Sans`, `Tahoma`, `Century Gothic`, entre otras) y tamaño en píxeles para encabezados y secciones[cite: 1].
- **Logotipo personalizable:** soporte para código SVG embebido o URL de imagen externa, control de ancho en píxeles, color y visibilidad[cite: 1].

### Estructura y secciones colapsables
- **Jerarquía multinivel (indentación):** botones de flecha izquierda/derecha para crear subsecciones anidadas bajo secciones padre[cite: 1].
- **Numeración automática jerárquica:** cálculo automático de niveles (`1`, `1.1`, `1.2`, `2`...) con interruptor para mostrar u ocultar los numerales[cite: 1].
- **Íconos SVG por sección:** soporte para íconos SVG personalizados (como Lucide Icons) o puntos indicadores, con opción global o individual para ocultarlos y cambiar su color[cite: 1].
- **Editor de contenido enriquecido y HTML:** barra de herramientas con **negrita**, *cursiva*, <u>subrayado</u>, listas con viñetas, listas numeradas y vista de edición directa en código HTML (`</> HTML`)[cite: 1].
- **Reordenamiento por bloques:** permite subir o bajar una sección arrastrando automáticamente todas sus subsecciones hijas, además de añadir secciones intermedias o eliminarlas de forma segura[cite: 1].
- **Visibilidad del cuerpo:** opción para ocultar o mostrar el panel desplegable de una sección específica[cite: 1].

### Navegación y copiado rápido
- **Buscador en tiempo real:** filtra secciones por título o contenido, abre automáticamente las coincidencias, resalta las palabras buscadas y permite personalizar el texto guía (*placeholder*)[cite: 1].
- **Control masivo:** botones para expandir o colapsar todas las secciones a la vez[cite: 1, 3].
- **Copiado en un clic:** cada sección incluye accesos directos para copiar su contenido como **texto plano** o como **código HTML** listo para pegar[cite: 1].

### Guardado, plantillas y exportación
- **Persistencia automática:** los cambios se guardan localmente en el navegador (`localStorage`) mientras trabajas[cite: 1].
- **Guardar y Cargar JSON:** exporta toda la configuración del proyecto a un archivo `.json` o carga una plantilla base (como `Plantilla.json`) para generar nuevos manuales rápidamente[cite: 1, 2, 3].
- **Descargar HTML:** genera un archivo independiente (`pagina-procesos.html`) con estilos, colores, buscador, navegación y botones de copiado integrados, sin controles de edición[cite: 1, 3].
- **Descargar PDF:** expande automáticamente todas las secciones y abre el diálogo de impresión optimizado para guardar como PDF[cite: 1, 3].

---

## Requisitos

- Un navegador web moderno (Chrome, Edge, Firefox, Safari).
- No requiere instalación, servidor ni conexión a internet (funciona directo vía `file://`)[cite: 1, 3].

---

## Cómo empezar

1. Descarga o clona este repositorio[cite: 3].
2. Abre `index.html` con doble clic en tu navegador[cite: 3].
3. *(Opcional)* Haz clic en **Cargar JSON** y selecciona `Plantilla.json` (o un proyecto previo) para partir de una estructura limpia[cite: 1, 2].
4. Edita textos, jerarquías, colores, tipografías e íconos directamente en pantalla[cite: 1].
5. Usa **Guardar JSON** para conservar tu archivo editable[cite: 1, 3].
6. Usa **Descargar HTML** o **Descargar PDF** para compartir la versión final con tus usuarios[cite: 1, 3].

---

## Estructura del proyecto

- `index.html`: aplicación completa (interfaz, estilos CSS, lógica de edición y motor de exportación HTML/PDF)[cite: 1, 3].
- `Plantilla.json`: archivo base en formato JSON con la configuración predeterminada de colores, tipografías y estructura de secciones listo para importar o rellenar[cite: 2].
- `README.md`: documentación del proyecto[cite: 3].

---

## Consejos de exportación

- **Archivo de trabajo vs. entrega final:** conserva siempre el archivo `.json` si planeas seguir editando el manual más adelante, y distribuye el archivo `.html` o `.pdf` como versión final de consulta[cite: 1, 3].
- **Colores en PDF:** al usar **Descargar PDF**, activa la casilla **Gráficos de fondo** en las opciones de impresión de tu navegador para conservar los fondos de tarjetas, encabezados y notas[cite: 1, 3].

---

## Arquitectura y tecnologías

- **HTML5:** estructura semántica y edición directa en navegador[cite: 1, 3].
- **CSS3 (embebido):** variables CSS dinámicas (`--color-*`) para personalización en tiempo real, diseño responsivo y reglas `@media print`[cite: 1, 3].
- **JavaScript Vanilla (embebido):** gestión de estado, árbol jerárquico de secciones, resaltado de búsqueda, serialización JSON y generación de documentos HTML autocontenidos sin librerías externas[cite: 1, 3].

---

## Licencia

Este proyecto se distribuye bajo la licencia **MIT** (libre uso, modificación y distribución)[cite: 3].