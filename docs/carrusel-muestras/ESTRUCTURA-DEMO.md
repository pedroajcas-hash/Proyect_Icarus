# Estructura de una muestra

Cada landing es un sitio estático autocontenido bajo `demos/{slug}/`.

```
demos/rosamari/
  index.html
  css/
    main.css
  js/
    app.js
  img/
    hero.webp
  video/
    loop-producto.mp4
  data.json
previews/rosamari/
  thumb.webp
  preview.mp4          # opcional
```

## `data.json` (demo con “BD” pequeña)

```json
{
  "services": [
    { "id": "1", "name": "Consulta individual", "price": 60 },
    { "id": "2", "name": "Sesión online", "price": 50 }
  ]
}
```

La demo hace `fetch("./data.json")`. No uses rutas absolutas al API del sitio principal salvo que la demo necesite datos vivos (Fase 3).

## Reglas de empaquetado

1. Paths relativos entre HTML/CSS/JS/assets.
2. Sin build obligatorio (HTML plano o build ya exportado a estáticos).
3. No hardcodear `serviciosvoid.com` dentro de la demo para assets propios.
4. Vídeos: preferir un loop corto; lazy en la propia demo.
5. Probar en local con un servidor estático (`npx serve demos/rosamari`) antes de subir a S3.
