---
title: "Alojar un sitio web estático en Amazon S3"
author: "Diego Collado"
categories: [nube]
tags: [aws, s3]
header:
  teaser: /assets/images/s3-bucket.png
---

Un bucket de S3 puede servir un sitio web sin servidor propio.

![Bucket S3]({{ '/assets/images/s3-bucket.png' | relative_url }})

### Pasos

1. Crear el bucket y desactivar el bloqueo de acceso público.
2. Activar el alojamiento de sitios web estáticos.
3. Añadir una política de lectura pública.
4. Subir el contenido de `_site`.

> Con S3 no hay HTTPS por defecto: para eso hace falta CloudFront.
