---
title: "Publicar un sitio Jekyll en GitHub Pages"
author: "Diego Collado"
categories: [despliegue]
tags: [jekyll, github]
header:
  teaser: /assets/images/blog-1a.png
---

Aprendí que un sitio estático solo necesita **dos cosas**: dónde guardar los archivos y algo que los entregue.

![Blog en GitHub Pages]({{ '/assets/images/blog-1a.png' | relative_url }})

### Lo que más me costó

1. El *front matter* mal escrito hace que Jekyll ignore el archivo.
2. El `baseurl` cambia según el destino.
3. Hay que comprobar las rutas de las imágenes.
