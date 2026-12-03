# BMI ASSISTANT — prototipo

Asistente virtual de BMI (prototipo demo). Sitio estático: HTML, CSS y JavaScript, sin servidor ni dependencias.

## Estructura

| Archivo | Qué es |
|---|---|
| `index.html` | BMI ASSISTANT: menú principal (Reclamos, Autorizaciones médicas, Pagos y cobros, Otros) |
| `preautorizar.html` | Preaprobación en línea (artefacto original, sin cambios). Se abre desde Autorizaciones → Preautorizar consulta |
| `logo-blanco.png` | Logo de BMI en blanco (esquina derecha del encabezado) |
| `logo.png` | Logo de BMI en azul (original) |
| `docs/` | Formularios y guías oficiales en PDF |
| `.nojekyll` | Indica a GitHub Pages que publique los archivos tal cual |
| `robots.txt` | Pide a los buscadores no indexar el sitio |

## Publicar en GitHub Pages

1. Crea un repositorio nuevo, por ejemplo `bmi-assist`.
2. **Add file → Upload files** y arrastra el contenido de esta carpeta (no la carpeta contenedora).
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`, **Save**.
4. En 1–2 minutos el sitio queda en `https://<usuario-u-organizacion>.github.io/bmi-assist/`.

## Probar en local

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Notas

- Prototipo con datos de ejemplo en la preautorización; no se envían correos reales.
- En un repositorio público, el código y los PDFs quedan visibles para cualquiera.
