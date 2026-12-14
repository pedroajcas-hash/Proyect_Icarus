# Arquitectura: carrusel de muestras web (modo C)

Plan para mostrar ~10 landing pages (escala a 20–70) en un carrusel con **preview ligero + demo viva al clic**, sin cargar en la web principal todo el HTML/CSS/JS/vídeo/imágenes de cada muestra.

## Principio clave

| Qué | Dónde | Por qué |
|-----|--------|---------|
| Metadatos del catálogo (título, thumb, tags, URL demo) | **API Gateway → Lambda → DynamoDB** | Paginación, filtros, no embutir 70 fichas en el HTML |
| Previews (webp / mp4 corto) | **S3 + CloudFront** | Cache CDN, barato, lazy-load |
| Demos completas (HTML/CSS/JS/img/vídeo/`data.json`) | **S3 + CloudFront** (origen aparte) | Estáticos; no pasar por API |
| “Bases de datos” de 10–20 filas en demos | **`data.json` estático** por muestra | Suficiente para showcase; cero cold start |

**No** usar API Gateway para servir HTML, CSS, JS, vídeos ni imágenes de las demos. Eso encarece, añade latencia y complica caché. La API solo entrega el **índice** (catálogo).

## Flujo UX (opción C)

```
Visitante abre la página
  → JS pide GET /api/muestras?page=1&limit=8
  → Carrusel pinta slides con thumb (lazy) o vídeo preview corto
  → Al hacer clic: modal / pantalla completa con <iframe src="{demoUrl}">
  → Solo entonces CloudFront sirve esa landing (HTML + assets)
```

La web principal **nunca** descarga las 10–70 demos enteras.

## Diagrama de componentes

```
┌─────────────────────┐     GET /api/muestras      ┌──────────────┐
│  serviciosvoid.com  │ ─────────────────────────► │ API Gateway  │
│  (sitio + carrusel) │                            └──────┬───────┘
└──────────┬──────────┘                                   │
           │                                              ▼
           │ thumb / preview                      ┌──────────────┐
           │                                      │   Lambda     │
           │                                      │  list/get    │
           │                                      └──────┬───────┘
           │                                             │
           │                                             ▼
           │                                      ┌──────────────┐
           │                                      │  DynamoDB    │
           │                                      │  muestras    │
           │                                      └──────────────┘
           │
           │ iframe (solo al clic)
           ▼
┌──────────────────────────────┐
│ muestras.serviciosvoid.com   │
│ CloudFront → S3 demos        │
│ /{slug}/index.html + assets  │
└──────────────────────────────┘
```

Subdominio aparte (`muestras.…`) aísla cookies/localStorage de la web principal y simplifica CSP/`sandbox` del iframe.

## Almacenamiento S3

Bucket (ejemplo): `void-muestras-prod`

```
previews/
  {slug}/
    thumb.webp          # 640–960px, <80KB
    preview.mp4         # opcional, 3–6s, silencioso, <1.5MB
demos/
  {slug}/
    index.html
    css/
    js/
    img/
    video/
    data.json           # “BD” demo: 10–20 registros
catalog/                # opcional backup / seed
  seed.json
```

CloudFront:

- Origen `muestras.serviciosvoid.com` → prefijo `demos/`
- Comportamiento cache agresivo para `/previews/*` y assets con hash o `Cache-Control` largo
- HTML de demos: `Cache-Control: max-age=300` (o invalidación al publicar)

ACM: certificado con SAN `muestras.serviciosvoid.com` (o wildcard).

## API de catálogo

Base: `https://serviciosvoid.com/api/muestras` (CloudFront behavior → API Gateway)  
o URL directa de API Gateway mientras se cablea CF.

### `GET /muestras`

Query:

| Param | Default | Notas |
|-------|---------|--------|
| `page` | 1 | 1-based |
| `limit` | 8 | máx. 24 |
| `tag` | — | filtro opcional |
| `featured` | — | `true` / omitir |

Respuesta:

```json
{
  "page": 1,
  "limit": 8,
  "total": 12,
  "items": [
    {
      "slug": "rosamari",
      "title": "Rosa María · Psicología",
      "summary": "Landing con motion y ficha de servicios.",
      "tags": ["salud", "motion"],
      "thumbUrl": "https://muestras.serviciosvoid.com/previews/rosamari/thumb.webp",
      "previewVideoUrl": "https://muestras.serviciosvoid.com/previews/rosamari/preview.mp4",
      "demoUrl": "https://muestras.serviciosvoid.com/rosamari/",
      "hasData": true,
      "publishedAt": "2026-03-01T00:00:00Z"
    }
  ]
}
```

### `GET /muestras/{slug}`

Un ítem completo (para deep-link / SEO interno). `404` si no existe o no está publicado.

### Ítem DynamoDB

Tabla: `void_muestras`  
PK: `slug` (string)

Atributos mínimos: `title`, `summary`, `tags` (lista), `thumbKey`, `previewVideoKey` (opcional), `demoPath`, `hasData`, `featured`, `published`, `publishedAt`, `sortOrder`.

Lambda construye URLs absolutas con `CDN_BASE` (env).

## Carrusel en el cliente

1. Fetch página 1 al montar; “cargar más” o infinite scroll → `page++`.
2. Thumbs con `loading="lazy"` + `IntersectionObserver`.
3. Vídeo preview solo en slide activo / hover (un solo `<video>` reutilizado).
4. Al clic: abrir modal; **entonces** asignar `iframe.src = demoUrl`.
5. Al cerrar modal: `iframe.src = "about:blank"` para liberar memoria/CPU (animaciones, vídeos).

Iframe recomendado:

```html
<iframe
  title="Demo Rosa María"
  src=""
  loading="lazy"
  referrerpolicy="no-referrer"
  sandbox="allow-scripts allow-same-origin allow-forms"
></iframe>
```

Ajustar `sandbox` si alguna demo necesita popups o APIs concretas. Preferir demos sin cookies de terceros.

## Datos dentro de cada demo (“BD” de 10–20 filas)

Para showcases:

```js
// demos/{slug}/js/app.js
const res = await fetch("./data.json");
const items = await res.json();
```

Ventajas: misma publicación S3, sin Lambda por demo, funciona offline en local.

Si más adelante una demo necesita **escritura** o datos compartidos reales:

- Endpoint aparte `GET/POST /api/demos/{slug}/records` + DynamoDB `void_demo_data` (PK `slug`, SK `id`).
- No mezclar ese tráfico con el catálogo del carrusel.

Con 10–20 filas estáticas, **no** hace falta esa API en la primera versión.

## Publicación de una muestra nueva

1. Subir carpeta `demos/{slug}/` y `previews/{slug}/` a S3.
2. Insertar/actualizar ítem en DynamoDB (`published: true`).
3. Invalidar CloudFront solo de ese path si el HTML cambió.
4. El carrusel la ve en el siguiente `GET /muestras` (sin redeploy del sitio).

Checklist de peso (orientativo):

- `thumb.webp` < 80 KB
- `preview.mp4` < 1.5 MB
- Vídeos de la demo: comprimidos; no autoplay de todos a la vez (la demo controla su propio lazy)

## Por qué no “API que carga todos los archivos”

- API Gateway + Lambda tiene límites de payload y coste por request.
- HTML + CSS + JS + vídeo de 70 landings no caben en un diseño de “cargar vía API”.
- CloudFront ya es la API de archivos estáticos (HTTP GET + caché global).
- El cuello de botella de rendimiento se resuelve con **catálogo paginado + assets bajo demanda**, no con proxy de ficheros.

## Faseado sugerido

### Fase 1 — Base (10 muestras)

- Bucket S3 + CloudFront `muestras.` + ACM
- 1–2 demos de prueba + previews
- DynamoDB + Lambda list/get + API Gateway
- Carrusel en sitio (preview + modal iframe)
- Manifest seed opcional para rellenar la tabla

### Fase 2 — Operación (hasta ~70)

- Script/CLI `publish-muestra` (sync S3 + upsert DynamoDB + invalidación)
- Tags / featured en API
- Monitorización: 4xx del CDN, latencia Lambda, peso medio de previews

### Fase 3 — Solo si hace falta

- API de datos mutables por demo
- Búsqueda full-text
- Analytics de “qué demo se abrió”

## Coste (orden de magnitud, low traffic)

- S3 + CloudFront previews/demos: dominante si hay vídeo; sigue siendo lo correcto.
- API Gateway + Lambda + DynamoDB para catálogo: céntimos con paginación (requests pequeños).
- Evitar Lambda@Edge salvo necesidad real de rewrite.

## Relación con este repositorio

`Proyect_Icarus` **no** es el código de serviciosvoid.com. Este documento es el plan de arquitectura reutilizable; la implementación del carrusel irá en el repo/fuente del sitio público y la infra AWS del dominio.
