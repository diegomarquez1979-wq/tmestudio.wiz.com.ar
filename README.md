# Sitio web – Tablado Marquez Estudio Contable

Sitio estático (HTML + CSS, sin compilación) con:

- `/` – Home del estudio con sus servicios
- `/servicios/<area>/` – Detalle de Contabilidad, Impuestos, Sueldos, TM Dashboard y Asesoramiento
- `/societa/` – Societa, el servicio de constitución de sociedades
- `/acceso/` – Acceso clientes a TM Dashboard (por ahora "Próximamente")
- `404.html` – Página de error

Entorno de prueba: **hq.tmestudio.wiz.com.ar**

## Publicar en cPanel (con Git)

El repo se clona en una carpeta privada y `.cpanel.yml` copia el sitio a la carpeta del subdominio.

**Primera vez**
1. cPanel → **Git Version Control** → **Crear** → activar *Clonar un repositorio*.
2. URL: `https://github.com/diegomarquez1979-wq/tmestudio.wiz.com.ar.git`
3. Ruta del repositorio: `repositories/tm-estudio-web` (fuera de `public_html`).
4. Crear. Después: **Administrar** → **Extraer o implementar** → **Implementar confirmación HEAD**.

**Cada actualización**
Administrar → Extraer o implementar → **Actualizar desde remoto** y luego **Implementar confirmación HEAD**.

La carpeta de destino está definida en `.cpanel.yml`. Al pasar al dominio definitivo, cambiar ahí `DEPLOYPATH`.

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
