# BUSINESS CONTROL — Prototipo funcional v2

## Qué incluye
- Dashboard con ingresos, ganancia neta, clientes, inventario y fondo del vehículo.
- Catálogo de productos con costo unitario y stock.
- Registro de ventas con cálculo de costo, gastos, ganancia neta y margen.
- CRM: perfiles de clientes, tipo de comprador, prospectos, zonas, intereses y notas.
- Historial de compras asociado a cada cliente.
- Registro de entregas y generación de instrucciones para compartir.
- Reportes básicos y exportación CSV / respaldo JSON.
- Perfil configurable para distintos sectores y monedas.
- Diseño responsive y estructura PWA.

## Cómo probar
Abre `index.html` en un navegador moderno. Para probar la instalación PWA y el modo offline, publica el contenido en un hosting HTTPS (por ejemplo GitHub Pages).

## Publicar en GitHub Pages desde iPhone
1. Descomprime este ZIP en Archivos.
2. En GitHub crea un repositorio nuevo o utiliza uno separado para esta versión.
3. Sube `index.html`, `manifest.webmanifest` y `sw.js` a la raíz del repositorio.
4. En Settings → Pages, selecciona Deploy from a branch, la rama `main` y la carpeta `/root`.
5. Espera a que GitHub Pages publique la dirección HTTPS.
6. Abre el enlace en Safari → Compartir → Añadir a pantalla de inicio.

## Limitaciones importantes de esta versión
- Los datos se guardan en `localStorage` del navegador/dispositivo. No hay sincronización entre teléfonos, cuentas de empleados ni base de datos en la nube.
- No se ha configurado autenticación multiusuario ni cifrado empresarial. No uses esta versión para almacenar datos sensibles o información regulada.
- La ubicación se organiza a partir de la dirección que introduzcas. Los enlaces abren Google Maps; no se ha integrado una API de rutas ni cálculo automático de ETA.
- Para convertirla en producto comercial multiempresa hacen falta backend, autenticación, permisos por organización, base de datos, políticas de privacidad, pruebas y despliegue seguro.
- El sistema es una base funcional/MVP, no una plataforma SaaS lista para vender a terceros.

## Respaldo
En Informes puedes descargar un respaldo JSON completo. Guárdalo fuera del teléfono periódicamente. Puedes importarlo desde Configuración.


## Página informativa
Incluye una sección «Acerca de la app» accesible desde el menú y un acceso destacado desde el dashboard. Explica el propósito, sectores, módulos, inicio rápido y limitaciones de esta edición.
