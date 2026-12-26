# Autoplaza: puesta en marcha en tu propio host

Web estática (HTML y JavaScript, sin compilar) con base de datos en Supabase.
Hoy está en GitHub Pages: https://roberttopala25-spec.github.io/autoplaza/

## Qué subir a un host o servidor

Basta con copiar estos archivos a la carpeta pública del servidor (la que sirve la web):

| Archivo | Para qué |
|---|---|
| `index.html` | Toda la web |
| `supabase.min.js` | Conexión con la base de datos (copia local de la librería) |
| `og.png` | Imagen que sale al compartir el enlace por WhatsApp |
| `.nojekyll` | Solo lo usa GitHub Pages |

No hace falta Node, PHP ni base de datos propia. Cualquier hosting que sirva archivos vale (Apache, Nginx, Netlify, Cloudflare Pages, Vercel).

## Al cambiar de dirección (dominio nuevo)

Cambia estas 4 cosas y no más:

1. En `index.html`, busca `roberttopala25-spec.github.io/autoplaza` (aparece 2 veces, en `og:image` y `og:url`) y pon tu dominio. WhatsApp necesita la dirección completa y con `https://`.
2. En Supabase, Authentication, URL Configuration: pon tu dominio en *Site URL* y añádelo a *Redirect URLs*. Así los correos de confirmación del panel llevan a tu web.
3. En tu proveedor de dominio, apunta el DNS al host (te lo indica el propio host).
4. Activa HTTPS en el host. Sin HTTPS, los navegadores bloquean parte de la web.

Si usas GitHub Pages con dominio propio: Settings, Pages, Custom domain, y los registros DNS que indique la documentación de GitHub.

## Cabeceras de seguridad (opcional)

`_headers.ejemplo` es una política de seguridad para Netlify y Cloudflare Pages. No está probada en un navegador: renómbrala a `_headers` en un despliegue de prueba, abre la web, el panel y una ficha, y comprueba que no falla nada antes de dejarla.

## Primer uso del panel (una sola vez)

1. Abre `tu-dominio/#admin`, escribe tu correo y una contraseña y pulsa "Crear cuenta".
2. Confirma el correo que te llega y vuelve a `#admin` a entrar.
3. La pantalla muestra una línea SQL con tu identificador. Pégala en Supabase, SQL Editor, y ejecútala.
4. Pulsa "Ya lo he hecho". Ya eres administrador.
5. En "Negocio" escribe el nombre y tu WhatsApp con prefijo (34600111222). En "Coches", añade los tuyos con fotos.

## Seguridad y datos

- La clave que lleva `index.html` es la pública de Supabase. Está pensada para ir en la web. La protección está en las reglas de la base de datos: el público solo lee coches y envía consultas, y solo un administrador escribe coches, fotos y lee consultas.
- Las consultas de clientes (nombre, teléfono, correo) son datos personales. Antes de vender de verdad hacen falta aviso legal, política de privacidad y de cookies.
- El proyecto de Supabase está en la UE (Irlanda, `eu-west-1`).
