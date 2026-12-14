# Ruina o Gloria (PWA)

Archivos: index.html, manifest.webmanifest, sw.js y la carpeta icons.

## Probar en tu computador
python3 -m http.server 8000   (abre http://localhost:8000)

## Pasos hacia Google Play
1. Sube esta carpeta a un hosting con HTTPS (GitHub Pages, Netlify o Cloudflare Pages).
2. Entra a pwabuilder.com, pega la URL y elige "Package for stores" > Android.
3. Descarga el paquete: incluye el archivo .aab y la clave de firma. Guarda la clave en un lugar seguro.
4. En Play Console crea la app, sube el .aab a una prueba cerrada y completa la ficha, la política de privacidad y la clasificación por edad.
