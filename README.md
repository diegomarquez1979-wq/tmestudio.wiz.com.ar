# Sitio web – Tablado Marquez Estudio Contable

Sitio estático (HTML + CSS, sin compilación) con:

- `/` – Home del estudio con sus servicios
- `/servicios/<area>/` – Detalle de Contabilidad, Impuestos, Sueldos, TM Dashboard y Asesoramiento
- `/societa/` – Societa, el servicio de constitución de sociedades
- `/acceso/` – Acceso clientes a TM Dashboard (por ahora "Próximamente")
- `404.html` – Página de error

Entorno de prueba: **hq.tmestudio.wiz.com.ar**

## Publicar en cPanel

1. En cPanel, entrá a **Dominios** (o **Subdominios**) y creá `hq.tmestudio.wiz.com.ar`. Anotá la carpeta raíz que te asigna (por ejemplo `public_html/hq`).
2. Si el DNS de `wiz.com.ar` no lo maneja ese mismo hosting, creá en el proveedor de DNS un registro **A** `hq.tmestudio` apuntando a la IP del servidor de cPanel.
3. Subí **todo el contenido** de este repositorio (incluido `.htaccess`) a esa carpeta raíz, con el Administrador de archivos o por FTP. `index.html` tiene que quedar directo en la raíz.
4. En cPanel, activá el certificado SSL para el subdominio (**SSL/TLS Status** → *Run AutoSSL*).

Opcional: con **Git Version Control** de cPanel podés clonar este repo y actualizar el sitio con un "pull" en cada cambio.

## Datos pendientes de completar

Buscá estos textos en los archivos y reemplazalos:

- `549XXXXXXXXXX` → número de WhatsApp del estudio (formato internacional, sin + ni espacios)
- `[DIRECCIÓN]`, `[TELÉFONO]`, `[MAIL]`
- `[AÑOS]` → años de trayectoria del estudio

## Al pasar al dominio definitivo

El sitio está marcado para que Google **no** lo indexe mientras está en prueba. Al mudarlo:

1. En `robots.txt`, reemplazá `Disallow: /` por `Allow: /`.
2. En `.htaccess`, borrá el bloque `<IfModule mod_headers.c>` con `X-Robots-Tag`.
3. En todos los `.html`, borrá la línea `<meta name="robots" content="noindex, nofollow">`.

## Tasas oficiales (Societa)

Los valores de la tabla de `/societa/` son de referencia a diciembre de 2026 (módulo IGJ $1.500, Ley Impositiva PBA 2026). Revisarlos cuando cambie el módulo IGJ, la Unidad Tributaria o el salario mínimo.
