# GitHub FreeShop

Explora GitHub como si fuera una tienda de apps: descubre y busca entre **más de 1,74 millones** de proyectos open source reales.

Visitar ahora: **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md)

---

## Capturas de pantalla

### Inicio · Modo claro (Material You)
![GitHub FreeShop Inicio Español Modo Claro](images/es/home-light.png)

### Inicio · Modo oscuro (Material You)
![GitHub FreeShop Inicio Español Modo Oscuro](images/es/home-dark.png)

### Detalle del proyecto y vista previa inteligente (`mrdoob/three.js`)
![GitHub FreeShop Detalle de Proyecto en Español](images/es/detail.png)

---

## Por qué existe GitHub FreeShop

GitHub está lleno de joyas open source, pero explorar sin un objetivo fijo sigue siendo pesado: la búsqueda te obliga a adivinar palabras clave, leer descripciones largas en inglés cansa y abrir una lista Awesome te deja frente a un muro interminable de enlaces.

**GitHub FreeShop** indexa de forma continua repositorios reales de GitHub, los clasifica por temas, extrae vistas previas visuales y los presenta como una tienda rápida y clara — pensada tanto para personas como para asistentes de IA.

---

## Características principales

### 1. Catálogo en vivo y 20 categorías seleccionadas
- **Más de 1.747.000** repositorios reales de GitHub indexados (**168,7M+ Stars**, **26,8M+ Forks**), actualizados continuamente mediante sincronización incremental multifuente.
- **20 categorías**: IA y LLMs (128k+), Herramientas Dev (128k+), Datos y Automatización (79k+), Productividad y Escritorio (57k+), Web y Frontend (48k+), Backend e Infra (37k+), Seguridad y Redes (22k+), Finanzas (16k+), Listas Awesome (13,9k+), Juegos, Multimedia y diseño, Negocios y gestión, Aprendizaje y tutoriales, IoT y hardware, Trading, Social y comunicación, UI y Componentes, SO y sistema, Ciencia e investigación y Otros Open Source.
- Ordena por **Tendencias**, **Más estrellas**, **Antigüedad** o **Actualizado recientemente**.

### 2. Búsqueda inteligente con IA en streaming
- Busca en lenguaje natural y observa en tiempo real el proceso de razonamiento de la IA: análisis de intención, términos clave, expansión de palabras clave y clasificación por relevancia.
- Las coincidencias exactas de nombre de repositorio y `owner/repo` suben automáticamente al primer puesto.

### 3. Extracción inteligente de demos y vistas previas
- **Más de 53.700** proyectos cuentan con imágenes de vista previa, vídeos de demostración o enlaces a demos en vivo en caché.
- Extrae capturas tanto del README como de la web oficial del proyecto: detecta `og:image` / `twitter:image` y variantes `srcset` de alta resolución, agrupa por patrón de ruta para omitir miniaturas diminutas y verifica dimensiones con cabeceras HTTP `Range`.

### 4. Interfaz Material 3 / Material You y microinteracciones
- **5 paletas dinámicas + cambio claro/oscuro con onda radial**: temas Violet, Ocean Blue, Emerald, Rose y Monochrome con transición radial a pantalla completa desde el botón.
- **Pestañas magnéticas de ordenación**: píldora con física de resorte y soporte de navegación con teclado.
- **Indicador dinámico tipo isla para búsqueda IA**: cápsula flotante que muestra las etapas de búsqueda en streaming y se pliega automáticamente al terminar.
- **Visor Lightbox con zoom**: al pasar el cursor sobre cualquier vista previa aparece una barra flotante; haz clic para abrir el visor a pantalla completa con zoom 100%–400%, arrastre, navegación entre imágenes y copia rápida del enlace.
- **Pie de página ASCII interactivo**: banner `GITHUB FREESHOP` a ancho completo que ondula y se decodifica al pasar el ratón con el color del tema activo.

### 5. Listas Awesome desplegadas, deduplicación y actualización silenciosa
- **Listas Awesome en tarjetas**: **más de 13.900** repositorios Awesome desglosados en tarjetas navegables respetando el orden original del README.
- **Deduplicación de repositorios renombrados o migrados**: mapeo automático de alias que fusiona duplicados históricos (por ejemplo, `zeit/next.js` → `vercel/next.js`, `shadcn/ui` → `shadcn-ui/ui`, `comfyanonymous/ComfyUI` → `Comfy-Org/ComfyUI`).
- **6 idiomas + traducción bajo demanda**: interfaz completa en chino, inglés, japonés, coreano, español y francés, con traducción automática de descripciones y botón para ver el texto original al instante.
- **Actualización silenciosa cada 30 segundos**: refresco en segundo plano sin reordenar tarjetas ni interrumpir tu lectura.

---

## API pública gratuita, AI Skill y MCP (sin registro ni API Key)

Listo para scripts, flujos de automatización y agentes de IA:

### API HTTP pública (con CORS)
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
Consulta todos los endpoints (búsqueda, detalle, categorías y estadísticas) en la **[documentación de la API](https://github.aiserng.com/api.html)**.

### AI Agent Skill
Indica a cualquier asistente compatible con Skills la siguiente URL (`github-freeshop-search`):
```text
https://github.aiserng.com/skill.md
```

### MCP (Streamable HTTP, sin clave)
```text
https://github.aiserng.com/mcp
```
Incluye 3 herramientas:
- `search_projects` — buscar proyectos por consulta, categoría y orden
- `get_project` — obtener detalles, métricas y vistas previas de un proyecto
- `list_categories` — listar todas las categorías y su número de proyectos

> Nota: la API consulta el índice propio de GitHub FreeShop y no reenvía peticiones a la API de GitHub. Uso diario totalmente gratuito; evita saturarla con herramientas de pruebas de carga.

---

## Enlaces

- **Sitio web**: [https://github.aiserng.com](https://github.aiserng.com)
- **Estadísticas en vivo**: [https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **Documentación API**: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **Endpoint MCP**: `https://github.aiserng.com/mcp`
