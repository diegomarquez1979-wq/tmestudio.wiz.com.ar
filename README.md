# Sitio web – Tablado Marquez Estudio Contable

Sitio estático (HTML + CSS, sin compilación) con:

- `/` – Home del estudio con sus servicios
- `/servicios/<area>/` – Detalle de Contabilidad, Impuestos, Sueldos, TM Dashboard y Asesoramiento
- `/societa/` – redirige a https://societa.tmestudio.com.ar (sitio propio)
- `/acceso/` – redirige al portal de clientes (https://clientes.tmestudio.com.ar)
- `404.html` – Página de error

Publicado en **https://tmestudio.com.ar** (dominio principal de la cuenta). Antes estaba en prueba en hq.tmestudio.wiz.com.ar.

## Publicar en cPanel (con Git)

El repo se clona en una carpeta privada y `.cpanel.yml` copia el sitio a la raíz de `public_html` (dominio principal tmestudio.com.ar).
Dentro de `public_html` también están las carpetas de los subdominios `clientes.tmestudio.com.ar` (dashboard) y `societa.tmestudio.com.ar`: el deploy sólo copia los archivos de este sitio y no las toca.

**Primera vez**
1. cPanel → **Git Version Control** → **Crear** → activar *Clonar un repositorio*.
2. URL: `https://github.com/diegomarquez1979-wq/tmestudio.wiz.com.ar.git`
3. Ruta del repositorio: `repositories/tm-estudio-web` (fuera de `public_html`).
4. Crear. Después: **Administrar** → **Extraer o implementar** → **Implementar confirmación HEAD**.

**Cada actualización**
Administrar → Extraer o implementar → **Actualizar desde remoto** y luego **Implementar confirmación HEAD**.

## Redirecciones (en `.htaccess`)

- `tmestudio.wiz.com.ar/…` (donde estaba el dashboard) → `https://clientes.tmestudio.com.ar/…`, misma ruta.
- Archivos `.php` en `tmestudio.com.ar` (restos del dashboard) → portal de clientes.
- `www` y `http` → `https://tmestudio.com.ar`.
- `/societa/` → `https://societa.tmestudio.com.ar/`; `/acceso/` → portal de clientes.

## Datos de contacto

WhatsApp principal (botones y formulario): 5491173577436. Segundo WhatsApp: 5491126691884.
Dirección, mail y horario están en el pie de `index.html` y en `404.html`. Pendiente: `[AÑOS]` en `societa/index.html` (ya no se publica: Societa tiene su propio sitio).

## Tasas oficiales (Societa)

Los valores de la tabla de `/societa/` son de referencia a diciembre de 2026 (módulo IGJ $1.500, Ley Impositiva PBA 2026). Revisarlos cuando cambie el módulo IGJ, la Unidad Tributaria o el salario mínimo.
