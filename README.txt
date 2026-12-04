# Mi Jornada — primera versión PWA

## Qué incluye
- Registro de fecha, entrada, salida y descanso manual en minutos.
- Cálculo de jornada, incluyendo turnos que terminan después de medianoche.
- Balance semanal respecto a 42 horas (configurable).
- Balance mensual: suma las semanas cuyo lunes cae dentro del mes.
- Balance histórico: suma de semanas que tienen al menos un registro.
- Historial, edición y eliminación de jornadas.
- Copia de seguridad y restauración en JSON.
- Diseño adaptable a iPhone y funcionamiento offline tras la primera carga (si se aloja con HTTPS).

## Cómo probarla
No abras `index.html` directamente si quieres probar la instalación PWA. Los service workers requieren un origen seguro (HTTPS o localhost).

1. Publica el contenido de esta carpeta en un alojamiento estático con HTTPS, por ejemplo GitHub Pages, Netlify o Cloudflare Pages.
2. Abre la dirección HTTPS en Safari en el iPhone.
3. Pulsa Compartir → Añadir a pantalla de inicio.
4. Abre Mi Jornada desde el icono.

## Importante
Esta primera versión guarda los datos localmente en el navegador del dispositivo. No hay cuenta ni sincronización en la nube. Descarga periódicamente una copia de seguridad desde Ajustes y consérvala fuera del teléfono.

El balance semanal es provisional durante la semana en curso. El saldo histórico incluye únicamente semanas con al menos un registro; una semana sin ningún registro no se interpreta automáticamente como 0 horas trabajadas. El mes atribuye cada semana al mes en el que cae su lunes.

Esta app es un control personal de horas y no determina por sí misma obligaciones laborales o deudas legales.
