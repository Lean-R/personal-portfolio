# Portafolio Personal - Lean.Dev

## Descripción del Proyecto

Este proyecto es una **Práctica Formativa Obligatoria 1** (PFO1) que consiste en el desarrollo de una Landing Page de Portafolio Personal utilizando HTML5 y CSS3. El sitio web presenta mi perfil profesional como desarrollador, incluyendo información sobre mis habilidades, proyectos destacados, películas favoritas y un formulario de contacto.

El diseño implementa un tema claro con enfoque en programación, utilizando una paleta de colores en tonos naranjas desaturados, elementos decorativos binarios y una estructura visual que simula una malla o grid. La marca personal **<Lean.Dev />** se destaca como logo principal del sitio.

---

## Checklist - Práctica Formativa Obligatoria 1

### Estructura del Proyecto:
- [x] Archivo "index.html" ubicado en la raíz.
- [x] Carpeta "css" que contenga el archivo "styles.css".
- [x] (Opcional) Carpeta "img" para recursos gráficos.
- [x] Archivo "README.md" creado, que incluya una breve descripción del TP y este checklist.

### Repositorio y Publicación:
- [x] Repositorio en GitHub creado.
- [x] Proyecto subido al repositorio.
- [x] Proyecto publicado utilizando Vercel.
- [x] En el "README.md" se indica la URL de Vercel.

**URL del sitio publicado:** [https://leandro-rocha.vercel.app](https://leandro-rocha.vercel.app "Portafolio Personal - Lean.Dev")

### Uso de Google Fonts:
- [x] Enlace a Google Fonts incluido en la sección "head" del HTML.
- [x] La tipografía importada se aplica en el sitio.
- [x] Redacta brevemente tu decisión: ¿Por qué elegiste esa fuente?

**Respuesta:** Elegí **Source Code Pro** como fuente principal porque es una tipografía monoespaciada que refuerza el concepto de programación y código, perfecta para un portafolio de desarrollador. Para títulos y elementos destacados seleccioné **Orbitron**, una fuente sans-serif futurista que complementa muy bien a Source Code Pro y aporta un aire tecnológico y moderno al diseño. Ambas fuentes crean una identidad visual cohesiva que comunica profesionalismo y pasión por la tecnología.

### HTML:
- [x] El documento inicia con la declaración DOCTYPE y usa el atributo lang="es".
- [x] Se han incluido las metaetiquetas obligatorias: charset y viewport.
- [x] Se ha definido un título descriptivo.
- [x] Se han vinculado correctamente el archivo CSS y el enlace a Google Fonts.

#### Secciones obligatorias en "main":
- [x] **Header** con logo/marca personal presente.
- [x] **Sección de navegación** ("nav") presente y contiene al menos 3 enlaces (Sobre Mí, Proyectos, Habilidades, Películas, Contacto).
- [x] **Presentación Personal** (id="sobre-mi") con párrafo descriptivo e imagen con atributo alt.
- [x] **Tarjetas/Columnas** (id="tarjetas") con al menos 2 tarjetas organizadas con Grid, cada una con imagen y texto.
- [x] **Listado de Habilidades** (id="habilidades") con información organizada de tecnologías que domino, que deseo aprender y hobbies.
- [x] **Formulario de Contacto** (id="contacto") con campos de Nombre, Apellido, Email, Teléfono y botón submit.
- [x] **Películas Favoritas** (id="peliculas") con tres películas (Mr. Nobody, Interstellar, Matrix), cada una con título, imagen y descripción.
- [x] **Footer** con información adicional y enlaces a redes sociales (LinkedIn y GitLab).
- [x] Se han insertado al menos 4 comentarios explicativos en el código HTML.

### CSS:
- [x] Existe el archivo "styles.css" con estilos personalizados.
- [x] Se utilizan selectores basados en clases e identificadores.
- [x] La tipografía importada desde Google Fonts se aplica correctamente en todos los elementos.

#### Layout y Organización:
- [x] Se ha organizado el layout (especialmente en la sección "tarjetas") utilizando Flexbox o Grid.
- [x] Redacta: ¿Qué ventajas encontraste al utilizar Flexbox o Grid en tu proyecto?

**Respuesta:** Utilicé **CSS Grid** principalmente en las secciones de tarjetas, películas y habilidades. La gran ventaja de Grid es que permite crear layouts bidimensionales de manera muy intuitiva, facilitando la organización de elementos en filas y columnas sin necesidad de contenedores adicionales. Con `grid-template-columns: repeat(auto-fit, minmax())` logré un diseño totalmente responsivo que se adapta automáticamente según el ancho disponible. También usé **Flexbox** en la navegación y el footer para alinear elementos horizontalmente con facilidad. La combinación de ambas tecnologías me permitió crear un diseño profesional, mantenible y responsivo con código limpio.

#### Estilización de Componentes:
- [x] Se han personalizado los estilos de tablas, botones, enlaces y formularios.
- [x] Se han ajustado las dimensiones de imágenes y contenedores utilizando unidades relativas (%, rem, vh).
- [x] Se ha implementado al menos una animación o transición (por ejemplo, efecto hover en tarjetas o botones).
- [x] Redacta: ¿Qué animación o transición implementaste y por qué consideraste que era adecuada para tu proyecto?

**Respuesta:** Implementé múltiples **transiciones** en diferentes elementos del sitio. Los efectos principales son:
1. **Hover en tarjetas de proyectos y películas**: Al pasar el cursor, las tarjetas se elevan con `translateY(-8px)` y muestran una sombra, creando un efecto de profundidad que invita a la interacción.
2. **Zoom en imágenes**: Las imágenes dentro de las tarjetas hacen un efecto de zoom suave con `scale(1.1)`, agregando dinamismo visual.
3. **Efecto en enlaces de navegación**: Los enlaces cambian de color y posición con una transición suave, mejorando la experiencia de usuario.
4. **Botón de envío del formulario**: Se eleva y muestra una sombra al hacer hover, indicando claramente que es clickeable.

Estas animaciones son adecuadas porque mejoran la experiencia de usuario sin ser invasivas, mantienen la estética profesional del sitio y comunican feedback visual claro sobre elementos interactivos.

### Consideraciones Adicionales:
- [x] El diseño es responsivo y se visualiza correctamente en distintos dispositivos.
- [x] Se aplicaron buenas prácticas de accesibilidad (por ejemplo, uso adecuado de atributos alt en las imágenes).
- [x] Se añadieron comentarios adicionales donde se describen decisiones de diseño o la lógica de implementación.

---

## Tecnologías Utilizadas

- **HTML5**: Estructura semántica del sitio
- **CSS3**: Estilos, layout con Grid y Flexbox, animaciones
- **Google Fonts**: Source Code Pro y Orbitron

## Estructura de Archivos

```
PFO 1/
├── index.html
├── css/
│   └── styles.css
├── img/
│   └── imagenes de proyectos y películas
└── README.md
```

## Características del Diseño

- **Paleta de colores**: Tonos naranjas desaturados (#FF8C42) sobre fondo pastel claro
- **Tipografía**: Source Code Pro (textos) y Orbitron (títulos)
- **Elementos decorativos**: Números binarios integrados en el diseño
- **Marca personal**: <Lean.Dev /> como logo principal
- **Layout**: Uso de CSS Grid y Flexbox para diseño responsivo
- **Interactividad**: Transiciones y efectos hover en elementos clave

## Autor

**Leandro Ezequiel Rocha**  
Desarrollador de Software | <Lean.Dev />

---

*Práctica Formativa Obligatoria 1 - Landing Page de Portafolio Personal*  
*Entrega: 03 de abril de 2026*
