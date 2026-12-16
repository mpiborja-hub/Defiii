# Urban22 · Web de prueba

Web de la tienda Urban22 (patinetes eléctricos e iPhones). Es una web estática:
no necesita servidor ni base de datos, solo estos archivos.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La web entera (inicio, catálogo, fichas, compra, contacto, legal). Los datos de la tienda están en `CONFIG` y los productos en `PRODUCTOS`, al principio del script. |
| `siguiente.html` | Página a la que lleva el botón «Comprar y pagar». Se personaliza en su bloque `PERSONALIZA`. |
| `logo.jpg` | Logo de la tienda. |
| `fotos/` | Fotos de los productos (ya llevan la marca de agua). |
| `.nojekyll` | Le dice a GitHub Pages que sirva los archivos tal cual. |

## Verla en el móvil con GitHub Pages

1. Sube el contenido de esta carpeta a un repositorio de GitHub (los archivos tienen que quedar en la raíz del repositorio, no dentro de otra carpeta).
2. En el repositorio: **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Pulsa **Save**.
4. Espera uno o dos minutos y recarga esa página: aparecerá la dirección, del tipo `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
5. Abre esa dirección en el móvil.

## Importante

- **Es una versión de prueba.** `index.html` lleva `<meta name="robots" content="noindex, nofollow">` para que Google no la muestre. Bórrala cuando la web sea la definitiva.
- **Los campos de tarjeta no cobran nada.** Solo comprueban el formato. No se guarda ni se envía ningún dato de tarjeta. Prueba con `4242 4242 4242 4242`, una fecha futura y cualquier CVC. No escribas nunca una tarjeta real.
- Si el repositorio es **público**, cualquiera con el enlace puede ver la web y su código.
- Las mayúsculas cuentan: en GitHub, `Logo.jpg` y `logo.jpg` son archivos distintos.
