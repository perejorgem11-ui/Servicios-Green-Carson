# Acceso a la app con el logo de Green Carson (GitHub Pages)

Apps Script no deja ponerle un logo propio a la app cuando se agrega a la pantalla del celular. Esta carpeta es una página pequeña que tiene el logo, se instala como app en Android o iPhone y, al abrirla, manda directo a Servicios Green Carson.

## Archivos (súbelos todos, tal cual)
| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página: muestra el logo y abre la app. Ahí está la liga de Apps Script (`var APP = ...`). |
| `manifest.webmanifest` | Nombre "Green Carson" e iconos para instalarla como app. |
| `icon-192.png`, `icon-512.png` | Icono normal. |
| `icon-maskable-192.png`, `icon-maskable-512.png` | Icono para Android cuando lo recorta en círculo o en gota. El logo va un poco más chico para que no se corte. |
| `apple-touch-icon.png` | Icono para iPhone. |
| `favicon-32.png` | Icono de la pestaña del navegador. |

## Pasos en github.com (sin instalar nada)
1. Entra a github.com con tu cuenta, toca **+** (arriba a la derecha) y luego **New repository**.
   - Nombre: por ejemplo `app` o `servicios`.
   - **Public**. GitHub Pages es gratis solo en repositorios públicos.
   - Toca **Create repository**.
2. En el repositorio nuevo toca **uploading an existing file**. Arrastra **todos** los archivos de esta carpeta y toca **Commit changes**.
3. Ve a **Settings → Pages**.
   - En "Build and deployment" elige **Source: Deploy from a branch**.
   - Elige **Branch: main** y la carpeta **/ (root)**. Toca **Save**.
4. Espera 1 o 2 minutos y recarga la página. Arriba sale la liga, algo como `https://TU-USUARIO.github.io/app/`.

## En el celular de cada chofer
- **Android (Chrome):** abre la liga de GitHub, toca **⋮** y luego **Agregar a pantalla principal** o **Instalar app**, y después **Instalar**. Sale el icono azul "Green Carson".
- **iPhone (Safari):** abre la liga, toca **Compartir** y luego **Agregar a pantalla de inicio**.
- Si ya tenían el acceso directo anterior, que lo borren para no tener dos.

## Notas
- **Si cambias la liga de Apps Script** (por ejemplo, con una implementación nueva en lugar de "Nueva versión"), edita `index.html` en GitHub (✏️). Cambia la línea `var APP = '...'` y guarda. Los celulares no tienen que volver a instalar nada.
- **Al implementar con "Nueva versión"** la liga no cambia, así que no hay que tocar nada aquí.
- **El repositorio es público:** cualquiera puede ver la liga de la app, pero sin el PIN no puede registrar nada. Lo mismo pasa hoy con la liga que ya tienen los choferes.
- **Si en algún celular se abre una página de Google** en lugar de la app, casi siempre es porque hay varias cuentas de Google en Chrome. Abrir la app una vez con la cuenta correcta lo arregla.
