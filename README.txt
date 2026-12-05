Mi Jornada - versión con descuento automático de solicitudes

Para actualizar:
1. Haz primero una copia de seguridad desde Ajustes > Descargar copia de seguridad.
2. Sube y reemplaza en la raíz de tu repositorio los archivos del ZIP.
3. Comprueba que index.html, manifest.webmanifest, sw.js e icon-192.png están en la raíz.
4. Abre la app y recarga. Si Safari mantiene la versión anterior, cierra la pestaña de la app y vuelve a abrirla.

Los datos existentes se conservan porque se mantienen las mismas claves de almacenamiento local:
miJornada.entries.v1, miJornada.settings.v1 y miJornada.payRequests.v1.

Todas las solicitudes guardadas descuentan horas del saldo acumulado. Eliminar una solicitud devuelve esas horas al saldo. No existe estado de cobrada/pendiente.
