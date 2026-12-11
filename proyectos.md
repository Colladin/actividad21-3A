---
title: "Proyectos"
permalink: /proyectos/
---

## Blog de senderismo con Jekyll

Blog con el tema Minima publicado en **GitHub Pages** mediante GitHub Actions, y en un bucket de **Amazon S3**.

![Blog de senderismo]({{ '/assets/images/blog-1a.png' | relative_url }})

- Tecnologías: Jekyll, Markdown, GitHub Actions
- Destinos: GitHub Pages, S3, Nginx

## Sitio con el tema Lagrange

Importación de un tema externo, adaptación de sus plantillas y publicación desde la carpeta `docs/`.

![Sitio con Lagrange]({{ '/assets/images/lagrange-2a.png' | relative_url }})

## Alojamiento en Amazon S3

Alojamiento web estático con política de bucket pública y sincronización desde la línea de comandos.

![Bucket S3]({{ '/assets/images/s3-bucket.png' | relative_url }})

```bash
aws s3 sync _site/ s3://NOMBRE-BUCKET --delete
```
