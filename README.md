# Flashcards · Arte Bizantino e Islámico

Proyecto web estático preparado para GitHub Pages. Incluye las fichas extraídas del PDF aportado, imágenes incorporadas cuando se han podido asociar a las páginas de cada ficha, filtro por bloque, barajar, tarjetas giratorias, estados individuales de repaso y navegación por teclado.

## Publicar en GitHub Pages
1. Crea un repositorio público en GitHub.
2. Sube el contenido de esta carpeta: `index.html`, `style.css`, `app.js`, `cards.js` y `images/`.
3. En **Settings → Pages**, elige **Deploy from a branch**, `main` y `/ (root)`.
4. Guarda y espera a que GitHub publique la dirección.

## Editar tarjetas
Los datos están en `cards.js`. Las imágenes se encuentran en `images/`. Cada tarjeta contiene `title`, `section`, `images` e `info`. Los campos no detectados se marcan con X. Revisa las fichas antes de compartir: el PDF tiene maquetación compleja y algunos textos o imágenes pueden requerir ajuste manual.

## Progreso
Los estados «Me la sé» y «Repasar» se guardan en el almacenamiento local de cada navegador. No se comparten entre compañeros.

## Nota de extracción
Se ha conservado el contenido textual del documento en la medida en que la extracción de PDF lo permite. Las tarjetas introductorias de arte islámico se muestran como listas de contenido, no como fichas de obra. Las imágenes se han asociado según su orden de lectura en el PDF; conviene revisar especialmente las páginas donde dos fichas comparten página.
