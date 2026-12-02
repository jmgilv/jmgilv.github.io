# Perfil profesional de José Miguel Gil Valencia

Sitio estático bilingüe, con inglés como idioma principal y una versión en español. No necesita instalación ni compilación.

## Revisar en local

1. Abre la carpeta del proyecto y haz doble clic en `index.html` para verlo en tu navegador.
2. Usa **EN / ES** en la parte superior para cambiar de idioma. Después de editar los archivos, recarga la página para ver los cambios.

También puedes iniciar un servidor local desde PowerShell, dentro de esta carpeta:

```powershell
python -m http.server 8000
```

Abre <http://localhost:8000/> en el navegador. Para detener el servidor, pulsa `Ctrl+C` en PowerShell. La tipografía de Google Fonts requiere internet; si no hay conexión, se usan fuentes de respaldo.

## Personalizar

Edita `index.html` para el contenido en inglés y `es.html` para el contenido en español. Cambia los colores y estilos en `styles.css`; mantén las dos versiones actualizadas cuando cambies información profesional.

## Publicar en GitHub Pages

La cuenta indicada en el CV es `josemgv`. Para publicar el sitio de perfil en **https://josemgv.github.io/**, el repositorio de esa cuenta debe llamarse **`josemgv.github.io`**. El nombre de esta carpeta local no determina el dominio.

1. Crea o utiliza el repositorio `josemgv.github.io` en la cuenta `josemgv` y sube `index.html`, `es.html`, `styles.css` y este README a su rama principal.
2. En GitHub, abre **Settings → Pages**. En **Build and deployment**, selecciona **Deploy from a branch**, la rama principal y la carpeta **/ (root)**; guarda los cambios.
3. Espera a que termine el despliegue y abre la URL que aparece en Pages. La versión en español estará en `https://josemgv.github.io/es.html`.

Si se utiliza otra cuenta o un repositorio con otro nombre, GitHub asignará una URL diferente. Este proyecto todavía debe subirse y configurarse en GitHub para que el sitio esté disponible en internet.
