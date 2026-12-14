# Contrato API — catálogo de muestras

Base path sugerido: `/api/muestras`  
Content-Type: `application/json; charset=utf-8`  
CORS: permitir origen `https://serviciosvoid.com` (y `www` si aplica).

## Listado

`GET /api/muestras?page=1&limit=8&tag=motion&featured=true`

### 200

Ver ejemplo en [`ejemplos/listado.json`](./ejemplos/listado.json).

### Errores

| Código | Cuándo |
|--------|--------|
| 400 | `limit` > 24 o `page` < 1 |
| 500 | fallo DynamoDB / misconfig |

## Detalle

`GET /api/muestras/{slug}`

### 200

Ver [`ejemplos/detalle.json`](./ejemplos/detalle.json).

### 404

```json
{ "error": "not_found", "slug": "desconocida" }
```

## Campos del ítem

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `slug` | string | ID estable, coincide con carpeta S3 |
| `title` | string | Título en el carrusel |
| `summary` | string | Una frase |
| `tags` | string[] | Filtros |
| `thumbUrl` | string URL | Preview imagen (CDN) |
| `previewVideoUrl` | string URL \| null | Preview motion corto |
| `demoUrl` | string URL | Origen del iframe |
| `hasData` | boolean | Si la demo incluye `data.json` |
| `publishedAt` | string ISO-8601 | Orden / info |

La API **no** devuelve el HTML ni listas de assets internos de la demo.
