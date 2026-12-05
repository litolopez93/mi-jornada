# Mi Jornada — versión actualizada

## Novedades
- Conserva las claves originales `miJornada.entries.v1` y `miJornada.settings.v1` y el formato de las jornadas.
- Registro independiente de horas solicitadas para cobrar, con tarifa guardada en cada solicitud y estado pendiente/cobrada.
- Tarifa editable (por defecto 8 €/h). Al cambiarla puedes actualizar todas las solicitudes pendientes o aplicarla solo a las nuevas. Las solicitudes ya cobradas no se modifican.
- Balance mensual por días reales registrados: suma las horas de cada fecha con jornada y resta el objetivo diario. El objetivo diario es horas semanales divididas entre los días laborables de referencia (por defecto 5, configurable).
- Copias JSON que incluyen jornadas, configuración y solicitudes de cobro. También admite copias antiguas que solo contienen `entries` y `settings`.

## Instalación / actualización
Publica el contenido de esta carpeta en el mismo alojamiento HTTPS. La app conserva el almacenamiento local de las jornadas al mantener las claves antiguas. No borres los datos de Safari ni desinstales la PWA antes de descargar una copia de seguridad.

## Importante
La aplicación guarda los datos localmente en el navegador; no hay sincronización en la nube. El importe pendiente es un cálculo personal de las horas que hayas registrado como solicitadas, no una determinación de deuda legal.
