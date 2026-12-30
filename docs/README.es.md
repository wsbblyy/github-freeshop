# GitHub FreeShop

Explora GitHub como si fuera una tienda de apps: ves la vista previa del proyecto al abrir el sitio y, si hay instalador, puedes descargarlo directamente desde la tarjeta.

Visitar ahora: **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md)

---

## Lo que puedes hacer aquí

### Las tarjetas muestran la vista previa y el botón «Descargar»
![Las tarjetas muestran la vista previa y el botón «Descargar»](images/es/browse-preview-download.png)

En la página de inicio, las tarjetas muestran capturas reales y vistas previas de demostración. No hace falta entrar en cada repositorio para buscar en el README. Si el proyecto tiene instaladores de Release, la tarjeta incluye el botón **Descargar**.

### Descarga directa del instalador por plataforma con un clic
![Descarga directa del instalador por plataforma con un clic](images/es/quick-download.png)

Al pulsar **Descargar** en una tarjeta se abre al momento una ventana de descarga rápida. Los instaladores se agrupan por Windows / macOS / Linux, con arquitectura y tamaño, y cada uno es un enlace directo.

### Página de detalle con vista previa visual e información reunida
![Página de detalle con vista previa visual e información reunida](images/es/detail-preview.png)

La página de detalle reúne la imagen de vista previa, Stars / Forks, las demos en línea y los enlaces al repositorio de GitHub y al sitio oficial. Así puedes ver cómo es el proyecto antes de seguir o descargarlo.

---

## Por qué existe GitHub FreeShop

GitHub está lleno de buenos proyectos open source, pero explorarlos sigue siendo incómodo: la búsqueda obliga a adivinar palabras clave, para ver cómo es un proyecto hay que abrir su README, y para instalarlo hay que buscar entre los Releases.

**GitHub FreeShop** indexa proyectos open source reales, los clasifica y les añade vistas previas. Si un proyecto se puede descargar, la propia tarjeta ofrece la descarga.

---

## Características principales

### 1. Vistas previas desde el primer vistazo
- Las tarjetas y las páginas de detalle muestran capturas reales, vídeos de demostración y enlaces a demos en línea.
- **Más de 53.900** proyectos ya tienen vistas previas, vídeos o enlaces de demo en caché.
- Las vistas previas salen del README y del sitio oficial. Se prefieren imágenes claras y capturas, y se descartan iconos pequeños y miniaturas inútiles.

### 2. Descarga el instalador desde la tarjeta
- Si un proyecto tiene un Release utilizable, su tarjeta muestra el botón **Descargar**. No hace falta entrar primero en el detalle.
- La ventana de descarga rápida agrupa los archivos por **Windows / macOS / Linux** y muestra enlaces directos con arquitectura y tamaño.
- Los proyectos sin instalador no muestran este botón.

### 3. Búsqueda semántica con IA
- Describe lo que buscas con lenguaje natural. La búsqueda muestra en directo cómo interpreta la petición, extrae palabras clave, amplía términos relacionados y ordena los resultados.
- Los nombres exactos de repositorio y las coincidencias `owner/repo` aparecen primero.
- Los repositorios duplicados por cambio de nombre o traslado se fusionan solos, por ejemplo `zeit/next.js` → `vercel/next.js` y `shadcn/ui` → `shadcn-ui/ui`. En los resultados solo queda el repositorio actual.

### 4. Listas Awesome, seis idiomas y API gratuita
- **Más de 13.900** listas Awesome se convierten en tarjetas, en el mismo orden del README original.
- La interfaz está disponible en chino, inglés, japonés, coreano, español y francés. Las descripciones se traducen cuando hace falta y puedes volver al texto original.
- Hay **más de 1,74 millones** de repositorios reales indexados (**más de 169,2 millones de Stars**, **más de 26,9 millones de Forks**) en 20 categorías, ordenables por tendencia, estrellas, antigüedad y actualización reciente.
- Una API gratuita, un Agent Skill y un endpoint MCP permiten que scripts y asistentes de IA busquen en el mismo catálogo.

---

## API pública gratuita, AI Skill y MCP (sin registro, sin clave API)

Lista para scripts, automatizaciones y agentes de IA:

### API HTTP pública (CORS activado)
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
Todos los endpoints (búsqueda, detalle, categorías y estadísticas) están en la **[documentación de la API](https://github.aiserng.com/api.html)**.

### AI Agent Skill
Indica a cualquier asistente compatible con Skill esta dirección (`github-freeshop-search`):
```text
https://github.aiserng.com/skill.md
```

### MCP (Streamable HTTP, sin clave)
```text
https://github.aiserng.com/mcp
```
Incluye 3 herramientas:
- `search_projects` — buscar proyectos open source por palabra clave, categoría y orden
- `get_project` — obtener el detalle, las métricas y las vistas previas de un proyecto
- `list_categories` — listar todas las categorías y su número de proyectos

> Nota: la API consulta el índice propio de GitHub FreeShop y no reenvía la API de GitHub. El uso diario es gratuito; evita las pruebas de carga de alta frecuencia.

---

## Enlaces

- **Sitio**: [https://github.aiserng.com](https://github.aiserng.com)
- **Estadísticas en directo**: [https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **Documentación API**: [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill**: [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **Endpoint MCP**: `https://github.aiserng.com/mcp`
