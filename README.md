# Web de Black Furia

Web oficial de **Black Furia**, la escudería del IES Las Viñas (Manilva, Málaga) en STEM Racing España.

Es una web estática: HTML, CSS y un poco de JavaScript, sin programas que instalar ni nada que compilar. Se edita con cualquier editor de texto (VS Code, por ejemplo). Está guardada en GitHub y la publica Netlify: cada cambio que se sube a GitHub aparece en la web en uno o dos minutos.

## Qué hay en la carpeta

```
index.html            la página entera (todas las secciones)
404.html              página «Fuera de pista» para direcciones que no existen
assets/css/main.css   colores, letras y diseño
assets/js/main.js     menú del móvil, botones de copiar y formulario
assets/img/           logo, fondos del inicio, portada del dossier e imagen para redes
assets/fonts/         tipografías (Saira y Barlow), ya incluidas
favicon.*, icon-*, apple-touch-icon.png, site.webmanifest   iconos de la pestaña y del móvil
robots.txt            permite que Google indexe la web
netlify.toml          configuración de Netlify (no hay que tocarla)
sitemap.xml           mapa de la web para Google
```

## Verla en tu ordenador

Haz doble clic en `index.html`. Para verla igual que en internet, abre una terminal en esta carpeta y escribe:

```
python3 -m http.server 8000
```

y entra en http://localhost:8000

## Cambios habituales

Cada sección de `index.html` empieza con un comentario grande, por ejemplo `<!-- ============ EQUIPO ============ -->`. Busca ese comentario para ir directo.

**Puesto de cada integrante.** Está debajo del nombre, en la sección `EQUIPO`:

```html
<div class="driver__body"><h3 class="driver__name">Pablo</h3><p class="driver__role">Ingeniero de diseño</p></div>
```

**Fotos del equipo.** Están en `assets/img/equipo/`, dos tamaños por persona (`juan-480.webp` y `juan-800.webp`). Son PNG/WebP con el fondo quitado (transparente), vertical 4:5 de 800 × 1000 px, con los ojos a la misma altura en todas y la parte de abajo fundida a transparente. Así se ven sobre el fondo oscuro de la tarjeta, con el zarpazo detrás. Para cambiar una, sustituye los dos archivos con el mismo nombre y el mismo encuadre.

```html
<div class="driver__photo" aria-hidden="true"><img src="assets/img/equipo/antonio-480.webp" srcset="assets/img/equipo/antonio-480.webp 480w, assets/img/equipo/antonio-800.webp 800w" sizes="(max-width:760px) 50vw, (max-width:1180px) 33vw, 20vw" width="800" height="1000" alt="" loading="lazy" decoding="async"></div>
```

La foto sale en blanco y negro para que todas queden iguales y se pone en color al pasar el ratón. Sois menores: subid fotos solo con permiso de vuestras familias, y solo con el nombre de pila.

**Parrilla de patrocinadores.** Cada casilla es un tipo de patrocinador (P1 Principal, P2 Platino, P3 Oro, P4 Plata, P5 Colaborador y P6 En especie). Cuando un nivel se llene, añade `slot--full` a su casilla y cambia las plazas por «Completo»:

```html
<li class="slot slot--full"><span class="slot__pos">P2</span><span class="slot__places">Completo</span><span class="slot__tier">Platino</span>…</li>
```

**Niveles y precios.** Aparecen en cuatro sitios: las tarjetas de la sección `PATROCINIO`, la «Parrilla de patrocinadores», el desplegable «Me interesa» del formulario de contacto y el propio dossier. Si cambias un precio o un número de plazas, cámbialo en todos.

**Dossier de patrocinio.** La portada que se puede pinchar y el botón «Abrir el dossier» llevan al PDF de Google Drive. Si subís un dossier nuevo con otro enlace, cambia el enlace en los dos sitios (busca `drive.google.com` en `index.html`). Si cambia la portada, sustituye `assets/img/dossier-portada.webp` por una imagen de la primera página del mismo tamaño (720 × 1019 px).

**Correo e Instagram.** Aparecen en el menú, en la sección de contacto, en el pie y en `assets/js/main.js` (primera línea, `TEAM_MAIL`).

## Publicación: GitHub + Netlify

La web está en **https://blackfuria.netlify.app/**. El código vive en el repositorio `black-furia` de GitHub y Netlify está conectado a él: cada vez que se sube un cambio a la rama `main`, vuelve a publicar la web sola en uno o dos minutos.

**Si algún día hay que volver a conectar Netlify:**

1. Entra en https://app.netlify.com con tu cuenta de GitHub.
2. *Add new project → Import an existing project → GitHub* y elige el repositorio `black-furia`.
3. Deja *Build command* vacío y *Publish directory* en `.` (el archivo `netlify.toml` ya lo indica).
4. Pulsa *Deploy*. El nombre de la dirección se cambia en *Project configuration → Change project name*.

**Dominio propio** (por ejemplo `blackfuria.es`): cuesta unos 10 € al año y lo tiene que comprar un adulto. Después se conecta en Netlify, en *Domain management → Add a domain*.

## Si cambia la dirección de la web

La dirección `https://blackfuria.netlify.app/` aparece en varios sitios. Si pasáis a un dominio propio, cámbiala en todos ellos:

1. `index.html`, dentro de `<head>`: `og:url`, `og:image` y `canonical` (así sale bien la imagen al compartir el enlace en WhatsApp, Instagram o LinkedIn).
2. `index.html`, en el bloque `application/ld+json`: `url` y `logo`.
3. `robots.txt` y `sitemap.xml`.

## Normas del equipo para la web

- No publicar nunca la cifra total que necesitamos. Se enseña solo el reparto en porcentajes.
- Sin patrocinadores de alcohol, apuestas ni casinos: somos menores.
- Nada de «SIM RACING TEAM» en el logo ni en los textos.
- Colores: negro principal, rojo secundario y blanco solo para detalles.

## Créditos

- Tipografías: Saira (Copyright 2020 The Saira Project Authors) y Barlow (Copyright 2017 The Barlow Project Authors), con licencia SIL Open Font License 1.1 (https://openfontlicense.org). Se pueden usar gratis en webs.
- Fotos de Manilva y del puerto de la Duquesa: las del banner de Instagram del equipo. Si alguna no es vuestra, cambiadla o poned el nombre del autor en el pie de foto.
- Datos técnicos del monoplaza: reglamento técnico de la final mundial de STEM Racing 2026.
- STEM Racing y F1 in Schools son marcas de sus titulares. Black Furia es un equipo escolar participante.
