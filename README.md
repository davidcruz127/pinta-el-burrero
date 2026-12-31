# Pinta El Burrero

Aplicación web de coloreado. El catálogo publicado está en [`catalog.json`](./catalog.json); si no se puede cargar, se usa el catálogo validado de `localStorage` y, finalmente, el catálogo embebido en `index.html`.

## Probar en local

No abras `index.html` directamente: `file://` no permite `fetch` de `catalog.json`. Desde la carpeta del proyecto inicia un servidor estático:

```powershell
py -m http.server 8000
# O, si el comando py no está disponible:
python -m http.server 8000
```

Si no tienes Python, sirve la carpeta con la extensión Live Server de VS Code. Abre <http://localhost:8000> cuando uses el servidor de Python. En el Panel de Propietario → Ajustes y Copia, el indicador debe mostrar `catalog.json externo`. Pulsa **Recargar catalog.json** para volver a descargarlo. Para comprobar el fallback, renombra temporalmente `catalog.json` y recarga: se usará `localStorage` o el catálogo embebido. Los dibujos se guardan por ID de modelo y no se borran al recargar el catálogo.

## Publicar en GitHub Pages

Publica `index.html`, `catalog.json` y la carpeta `assets/` en la raíz de Pages. La solicitud a `./catalog.json` funciona bajo la ruta del proyecto, por ejemplo `https://usuario.github.io/repositorio/`. En el panel de red del navegador confirma una respuesta `200` para `catalog.json`; en el Panel de Propietario debe aparecer el origen externo.

## Formato del catálogo

El archivo incluido sirve como catálogo inicial. Un catálogo reducido válido tiene esta forma:

```json
{
  "packs": [{ "id": "el_burrero", "name": "El Burrero", "location": "Ingenio, Gran Canaria" }],
  "settings": {
    "melody": "brisa",
    "volume": 0.34,
    "musicEnabledDefault": true,
    "sfxEnabled": true
  },
  "models": [{
    "id": "mi-paisaje",
    "packId": "el_burrero",
    "title": "Mi paisaje",
    "mode": "png_flood",
    "width": 1000,
    "height": 700,
    "palette": ["#38BDF8", "#FACC15"],
    "visible": true,
    "assetData": "./assets/mi-paisaje.png"
  }]
}
```

`mode` admite `png_flood` o `svg_zones`. Las imágenes rasterizadas deben estar en el mismo origen; el contenido SVG se filtra antes de insertarse.

Para un modelo SVG, conserva los mismos campos y usa, por ejemplo:

```json
{
  "id": "zona-svg",
  "packId": "el_burrero",
  "title": "Círculo y rectángulo",
  "mode": "svg_zones",
  "width": 1000,
  "height": 720,
  "palette": ["#38BDF8", "#FACC15"],
  "visible": true,
  "assetData": "<svg viewBox=\"0 0 1000 720\"><rect width=\"1000\" height=\"720\" fill=\"#E0F2FE\"/><circle cx=\"500\" cy=\"360\" r=\"180\" fill=\"#FACC15\"/></svg>"
}
```
