# Registro de cambios de ATEMPO

## 0.24.0 — 2026-12-14

Las alarmas nuevas se llaman «Alarma», «Alarma 2»… por defecto y el calendario ahora tiene una vista de cumpleaños.

### Novedades
- Calendario → «Cumpleaños»: lista de las personas que cumplen años, ordenada por el próximo cumpleaños («Hoy», «Mañana», «en N días») y con la edad que cumplen cuando se conoce el año de nacimiento.
- Nuevo tipo de evento «Cumpleaños»: escribes el nombre de la persona y su fecha de nacimiento; se repite cada año, avisa el día y se ve en la cuadrícula del calendario.

### Correcciones
- Sin correcciones en esta versión.

### Mejoras
- Una alarma nueva viene con el nombre «Alarma» (o «Alarma 2», «Alarma 3»… si ya existen); si dejas el nombre vacío al guardar, se usa ese nombre.
- Quien nació un 29 de febrero celebra el 28 de febrero en los años no bisiestos.

## 0.23.0 — 2026-12-14

Ahora puedes exportar un respaldo de tus datos y importarlo en otra ATEMPO, por ejemplo al pasar de la versión de GitHub a la de Google Play.

### Novedades
- Configuración → Respaldo → «Exportar respaldo»: guarda alarmas, medicamentos (con sus imágenes), tareas, notas y calendario en un archivo .zip que eliges dónde guardar.
- Configuración → Respaldo → «Importar respaldo»: reemplaza todos los datos de ATEMPO por los del archivo, previa confirmación. La app se reinicia y vuelve a programar todas las alarmas.
- Sirve para pasar tus datos de la ATEMPO de GitHub a la de Google Play: exportas en una e importas en la otra.

### Correcciones
- Sin correcciones en esta versión.

### Mejoras
- El respaldo es un archivo local: ATEMPO no lo sube a ningún sitio. No incluye preferencias, tonos importados de otras apps ni la compra de Pro.
- Un respaldo de una versión más nueva de ATEMPO se rechaza con un aviso; uno de una versión anterior se acepta y se actualiza solo.

## 0.22.0 — 2026-12-11

ATEMPO llega a Google Play con ATEMPO Pro, y en este canal Pro viene incluido y desbloqueado.

### Novedades
- ATEMPO Pro (pago único en Google Play, sin suscripción ni anuncios): temas de alarma, retos avanzados y estadísticas y logros. En esta versión de GitHub ya está activo, sin comprar nada.
- Nueva pantalla «ATEMPO Pro» y su sección en Configuración.
- Medicamentos: la duración del tratamiento ahora puede ser por número de tomas (1 a 999). Solo cuentan las tomas marcadas como «Tomada»; si omites una, no se descuenta y el tratamiento se extiende una toma. La tarjeta y el detalle muestran «Quedan X tomas» y, al llegar al total, el tratamiento se finaliza solo.

### Correcciones
- Medicamentos: la app ya no se cierra al marcar una toma «Sin registro» desde el historial.

### Mejoras
- Alarmas más puntuales, arranque previo: 5 minutos antes de cada alarma, ATEMPO se despierta por separado y espera la hora exacta dentro de la app, así suena a tiempo aunque el teléfono (HiOS en TECNO) retenga el aviso del sistema unos minutos. Durante esos 5 minutos verás una notificación discreta «Alarma a las 5:30». Si la alarma se edita, desactiva u omite mientras tanto, no suena. No aplica a tomas de medicamento ni a alarmas o postergaciones de 5 minutos o menos.
- Alarmas más puntuales, aviso «Ahorro de batería activo»: con el ahorro activado y una alarma en las próximas 24 horas, ATEMPO avisa que podría no sonar, con acceso a los ajustes de batería. En el ahorro extremo ninguna app de terceros puede sonar.
- Alarmas más puntuales, motivo del retraso: si una alarma suena tarde porque ATEMPO estaba cerrado (ahorro extremo o inicio automático apagado), el historial lo explica y el informe de errores lleva ese motivo en vez de «el sistema la entregó tarde».
- Medicamentos: el historial de tomas del detalle ahora muestra las tomas pasadas sin registro (hasta 60 días) con «Marcar tomada» y «Marcar omitida», para que «Quedan X tomas» cuadre con la caja.
- Medicamentos: una toma que marcas como tomada u omitida antes de su hora ya no aparece en «Próximas tomas», quita su aviso anticipado al instante y no suena ni notifica a la hora programada.
- Medicamentos: la última toma de la noche del último día del tratamiento (por ejemplo, las 10:30 p. m.) ahora sí avisa; antes podía no sonar.
- Informes de errores: una toma que no avisó o avisó con más de 60 segundos de retraso se informa como las alarmas (solo el tipo y un número interno, sin nombre ni dosis).
- Medicamentos: en el historial, las tomas «Sin registro» van en su propia tarjeta; las demás filas tienen un menú «⋮» (Marcar omitida / Marcar tomada) y las tomas realizadas llevan un chulito verde.
- Medicamentos: «Próximas tomas» (detalle e Inicio) ya no muestra más tomas de las que quedan cuando la duración es por número de tomas.
- Medicamentos: la dosis en singular cuando es 1 («1 tableta», «1 cápsula», «1 gota»).
- TECNO / HiOS: el aviso de «Inicio automático» ya no reaparece tras cada actualización; solo al instalar la app de cero (las actualizaciones conservan el ajuste).
- El reloj Amazfit sigue solo en esta versión de GitHub y no forma parte de ATEMPO Pro.
- Lo gratuito no cambia: alarmas, tareas, notas, medicamentos, calendario y retos de cálculo.
- Las alarmas que ya tenían un tema o un reto guardado siguen funcionando igual.

## 0.21.0 — 2026-12-04

Los eventos del calendario ahora se pueden repetir cada semana, mes, semestre o año, o cada cierto número de ellos.

### Novedades
- Eventos: nuevo selector «Repetir» con No se repite, Cada semana, Cada 2 semanas, Cada mes, Cada 2 meses, Cada 3 meses, Cada 6 meses (semestral), Cada año y Personalizado (un número y semanas, meses o años).
- El evento aparece en todas sus repeticiones del calendario y la agenda, y el aviso se programa para la próxima vez.

### Correcciones
- Los eventos repetidos cada mes que caen el 29, 30 o 31 se pasan al último día de los meses más cortos (por ejemplo, el 28 de febrero) y vuelven a su día en los demás.

### Mejoras
- El detalle del evento dice cómo se repite («Se repite cada mes», «Se repite cada 6 meses»…) y cuándo es la próxima vez.
- Los eventos que ya se repetían cada año siguen igual.

## 0.20.0 — 2026-12-02

Informes de errores con Firebase y las tomas con alarma suenan como una alarma de verdad.

### Correcciones
- Medicamentos: la notificación de una toma ya no se puede deslizar ni desaparece sola; queda fija hasta que la marques como tomada, la omitas o la pospongas.
- Medicamentos con aviso tipo alarma: antes la alarma sonaba bajita y no ocupaba toda la pantalla. Ahora suena con la alarma de ATEMPO (pantalla completa, volumen y tono por defecto de Configuración) y, al detenerla, queda la notificación fija para marcar la toma.

### Mejoras
- Nuevo: ATEMPO puede enviar informes de errores (con la marca, el modelo y la versión de Android del teléfono) y avisar cuando una alarma no sonó o sonó con retraso, con su causa probable. No incluye nombres ni contenido. Se puede desactivar en Configuración › Informes de errores.
- Medicamentos: la alarma de una toma tiene su propio diseño (fondo verde azulado y la etiqueta «Hora de tu medicamento»), distinto de las alarmas normales.
- Medicamentos: al guardar uno, el mensaje dice cuánto falta para la próxima toma, como al guardar una alarma.
- Al detener o dejar sonar la alarma de una toma, la notificación queda visible en silencio con los botones Tomada, Omitir y Posponer.

## 0.19.1 — 2026-11-30

Menos notificaciones repetidas y botones que solo aparecen cuando sirven.

### Correcciones
- Medicamentos: «Registrar toma ahora» ya no queda habilitado después de registrar la toma. Se deshabilita, muestra desde cuándo vuelve a estar disponible y se habilita una hora antes de la siguiente toma (o si quedó una toma pasada sin registrar).
- Tareas con aviso anticipado: cuando llega la hora de la tarea desaparece la notificación del aviso y queda solo la de la hora, como en los medicamentos.

### Mejoras
- Tareas: ya no hay botón «Sin fecha». Al crear o editar una tarea, tocar de nuevo «Hoy», «Mañana» o la fecha elegida la quita.

## 0.19.0 — 2026-11-30

Las alarmas vuelven a sonar en el reloj, los medicamentos avisan como tú elijas y las alarmas se pueden personalizar con temas.

### Novedades
- Medicamentos: cada uno puede avisar con una notificación normal o con una alarma (suena como alarma hasta que registres o pospongas la toma), y con un aviso anticipado opcional de 5, 10, 15, 30 o 60 minutos («Toma de X en N min»).
- Temas de alarma: en «Más opciones» de una alarma se elige el fondo de su pantalla (Predeterminado, Amanecer, Océano, Bosque, Aurora, Rosa o Carbón) y «Previsualizar» muestra cómo se verá, sin sonido ni vibración.

### Correcciones
- Reloj Amazfit: las alarmas «Una vez» ya no dejan de sonar en el reloj; antes, al sonar primero en el teléfono, el teléfono las desactivaba y el reloj creía que habían sido canceladas.
- Selector de hora: AM y PM ahora se distinguen con claridad (el elegido va resaltado).

### Mejoras
- Selector de hora: al elegir una hora se sugiere AM o PM según el día. Para hoy se elige AM si la hora aún no pasó y PM si ya pasó; para mañana o después, AM. Si tocas AM o PM tú mismo, se respeta.
- Medicamentos: pestañas «En tratamiento» y «Tratamientos anteriores»; un tratamiento con la fecha de fin ya pasada cuenta como anterior.
- Medicamentos: la unidad de la dosis es un solo selector, y el campo ahora dice «Dosis por toma» (la cantidad de cada toma, no del tratamiento completo).

## 0.18.0 — 2026-11-24

Llegan las notas con listas y la conexión con el reloj Amazfit.

### Novedades
- Notas: título, texto y categoría opcionales, y una lista de ítems para marcar. Se abren desde el ícono de notas en Mis tareas y se guardan solas al volver.
- Cada ítem de una lista puede tener su propia alarma; «Alarma para cada ítem» se la pone de una vez a todos los que aún no tienen. Marcar el ítem desactiva su alarma y eliminar la nota borra las alarmas que se crearon para ella.
- Reloj Amazfit: en Configuración › Reloj Amazfit se vincula la nueva app ATEMPO del reloj. El reloj agenda tus alarmas de las próximas 48 horas y suena y vibra por su cuenta; detenerla o posponerla en el reloj no cambia la del teléfono, y cada uno guarda su propio historial.

## 0.17.0 — 2026-11-13

Los eventos ahora se consultan en una pantalla de detalle antes de editarlos.

### Novedades
- Pantalla de detalle del evento: al tocar un evento en el calendario, o su notificación, se abre una vista con el nombre, el tipo, la fecha y el día de la semana, el estado (hoy, en curso, dentro de N días o ya pasó), si se repite cada año, cuándo se enviará el aviso y el detalle, solo con lo que el evento realmente tiene.
- Desde el detalle, «Editar» abre el formulario con los valores actuales y «Eliminar» (en el menú ⋮) pide confirmación.

### Correcciones
- Tocar un evento ya no abre directamente el formulario de edición.
- Si abres la notificación de un evento que ya se eliminó, ATEMPO lo indica y ofrece ir al calendario, en lugar de mostrar una pantalla vacía.

## 0.16.0 — 2026-11-12

Detalle en los eventos y alarmas que empiezan a sonar más pronto.

### Novedades
- Detalle de los eventos: cada evento puede tener un detalle opcional de varias líneas (hasta 500 caracteres) en «Ver más». Si el evento ya tiene detalle, «Ver más» se abre solo. En la agenda del día se muestra recortado y solo si existe.

### Mejoras
- El sonido de la alarma comienza antes: ATEMPO comprueba que la alarma siga vigente, la hace sonar y solo después programa la siguiente y guarda el historial (antes todo eso ocurría antes del sonido).
- ATEMPO mide internamente cuánto tarda cada alarma en sonar respecto de su hora, para poder diagnosticar retrasos. No hay pantalla ni nada que configurar.

## 0.15.0 — 2026-11-09

Estado del sistema más preciso y aviso 5 minutos antes de cada alarma.

### Novedades
- Aviso previo: 5 minutos antes de que suene una alarma aparece la notificación «¡Tu alarma está por sonar!» con su nombre, la hora real y una cuenta regresiva. También funciona con las alarmas pospuestas (se calcula con la nueva hora). Es silenciosa para no despertarte antes de tiempo y se puede desactivar en cada alarma, en «Más opciones» › «Aviso previo».
- Logo de ATEMPO en Inicio, junto al nombre.

### Correcciones
- Alarmas exactas: ATEMPO ya no dice «Habilitado» cuando «Alarmas y recordatorios» está desactivado. En Android 12, si la batería de ATEMPO está «Sin restricciones», Android igual permite alarmas exactas; ahora se indica así, con la recomendación de activar el permiso. Si no hay permiso ni exención, se marca como crítico (Android podía retrasar la alarma hasta una hora).
- Volumen de alarmas: se evalúa en porcentaje del máximo de tu teléfono y advierte si está bajo (menos de 20 %) o en el mínimo, también en teléfonos que no permiten bajarlo a 0. Muestra el porcentaje y abre el control de volumen.
- Batería: un solo indicador con los mismos estados que muestra Android («Sin restricciones», «Optimizado», «Restringido»), sin indicadores que se contradigan.

### Mejoras
- Nuevo indicador informativo «Bloqueo de pantalla» que explica que no es necesario para que las alarmas suenen.
- «Usar los colores de tu fondo de pantalla» explica lo que hace (Material You) y ahora también colorea la tarjeta principal de Inicio. Solo aparece en Android 12 o superior.

## 0.14.0 — 2026-11-08

Ahora puedes cancelar una alarma pospuesta sin desactivarla para los días siguientes.

### Novedades
- Cancelar postergación: mientras una alarma está pospuesta aparece un aviso silencioso «Trabajo · Pospuesta · Volverá a sonar a las 7:10 a. m.» con el botón «Cancelar postergación», que funciona aunque la app esté cerrada.
- La misma opción está en el detalle de la alarma, en la tarjeta de la próxima alarma en Inicio y en el menú de la alarma en la lista de Alarmas (que ahora indica «Pospuesta · volverá a sonar a las…»).
- Solo se cancela esa repetición: la alarma sigue activada y vuelve a sonar normalmente la próxima vez. Una alarma de una sola vez queda terminada, igual que al detenerla.

### Mejoras
- El historial de la alarma indica «Cancelaste la postergación».
- Cancelar la postergación cuenta como alarma atendida en los logros, pero no como detenida «sin posponer».

## 0.13.0 — 2026-11-08

Correcciones importantes en alarmas y avisos para los eventos del calendario.

### Novedades
- Avisos de eventos del calendario: notificación el día del evento a las 6:00 a. m. (hora editable y se puede desactivar). Las fechas especiales se avisan cada año; las vacaciones, el primer día. Al tocar el aviso se abre el evento.
- Selector de tipo de evento en tarjetas con ícono, color y el nombre completo; descripción, repetición anual y aviso pasan a «Ver más».

### Correcciones
- Eliminar una alarma desde su detalle ya no deja la pantalla en negro: vuelve a la pantalla de la que venías y quita también su programación.
- Las alarmas rápidas suenan exactamente a los minutos elegidos: «+5 min» ya no dice ni programa 6 minutos.
- El tiempo restante de la próxima alarma en Inicio se calcula con la hora real (no con un minuto de más).
- Después de abrir un evento desde su notificación, «Inicio» en la barra inferior vuelve a funcionar, y al regresar al Calendario el evento no se vuelve a abrir.
- Una alarma pospuesta y luego detenida ya no cuenta para el logro «Sin posponer».
- Estado del sistema: «Optimización de batería» indica «Desactivada para ATEMPO» en vez de un confuso «Habilitado».
- En el formulario de eventos, con «Ver más» abierto, el contenido se desplaza y la descripción ya no queda fuera de la pantalla.

### Mejoras
- Al crear una alarma, la hora inicial es la siguiente en múltiplos de 5 minutos (3:37 → 3:40).
- Estado del sistema más claro: grupos «Configuración automática» y «Configuración manual», con indicadores de check, alerta o pendiente. Se quitaron el diagnóstico técnico y la guía del fabricante.

## 0.12.0 — 2026-11-08

Logros que se adaptan a ti, un inicio automático que se comprueba solo y un Inicio más limpio.

### Novedades
- Logros dinámicos: hasta 5 objetivos a la vez según lo que haces de verdad (tareas, alarmas atendidas, puntualidad, constancia, tomas, retos y calendario). Al completar uno pasa a «Completados» y aparece el siguiente, con una dificultad que crece poco a poco.
- Pantalla de Logros con progreso animado, nivel y categoría, y el detalle de cada logro: objetivo exacto, qué cuenta y desde cuándo.
- Celebración al desbloquear un logro y notificación opcional. Se activan o desactivan en Configuración; desactivarlos no borra lo conseguido.
- Acceso directo a Logros (trofeo) junto al engranaje en Inicio.
- Diagnóstico interno en Estado del sistema: ATEMPO comprueba en silencio, sin crear alarmas ni hacer ruido, si Android la despierta con la app cerrada y si recupera las alarmas tras reiniciar.

### Correcciones
- La lista de próximas alarmas de Inicio ya no se salta la siguiente ejecución: una alarma diaria muestra mañana antes que pasado mañana, en orden real e incluyendo las postergaciones.

### Mejoras
- Inicio automático con estados claros: Verificado, Pendiente de verificación, Confirmación manual, No configurado o No disponible. Al volver de su ajuste puedes indicar si ya está activado.
- Se retiró «Probar alarma»: ya no hace falta programar una alarma para comprobarlo.
- Actualizaciones muestra siempre la última versión publicada y sus novedades al entrar, también sin conexión (con la fecha de la última consulta). «Verificar nuevamente» queda como acción secundaria y «Actualizar» como la principal.
- Inicio más limpio: sin los contadores de alarmas ni «Ver todas» en tareas.
- Detalle de alarmas recurrentes: las cuatro acciones en una cuadrícula compacta, con una explicación breve y su estado (pausada hasta, fechas excluidas...).

## 0.11.0 — 2026-11-08

Alarmas más fiables y un historial que explica qué pasó con cada una.

### Novedades
- Historial con motivo: «No sonó» indica por qué (teléfono apagado, app detenida, ahorro de energía, permisos...) y si es un hecho comprobado o una causa probable. También registra las omisiones a propósito (pausa, fecha excluida, desactivada) y los cambios al editar, con el valor anterior y el nuevo.
- «Probar alarma» en Estado del sistema: una alarma real en 1–2 minutos para comprobar que suena con la app cerrada.
- Punto rojo en el engranaje y estado «Completo / Incompleto» cuando falta algo que puede impedir que las alarmas suenen; aviso antes de guardar o activar en ese caso.
- Todas las opciones de Estado del sistema se pueden abrir, también las que están en verde, incluido «Inicio automático» con instrucciones según el fabricante.

### Correcciones
- Una alarma que Android entrega tarde (por ejemplo, retenida por el ahorro de energía del fabricante) ahora **suena** hasta una hora después, en lugar de marcarse como «No sonó».
- Desactivar una alarma pospuesta cancela la postergación de inmediato: no vuelve a sonar, ni con la app cerrada ni tras reiniciar.
- Una alarma de una sola vez sigue activa mientras está pospuesta y se desactiva sola al terminar.
- Si el volumen de alarmas del teléfono está en cero, ATEMPO lo sube mientras suena y luego lo restaura.

### Mejoras
- Las alarmas nuevas empiezan en «Una vez»; las exclusiones solo aparecen en alarmas que se repiten.
- Al guardar, los cambios se aplican desde ese momento (ya no se pregunta desde cuándo) y la alarma queda activada.
- Volumen progresivo solo con volumen mayor al 50 %.
- Detalle más compacto: secciones que se abren y cierran, máximo 5 filas con «Ver más», la postergación pendiente aparece en «Próximas ocurrencias» y las acciones de repetición no se muestran en alarmas de una sola vez.

## 0.10.0 — 2026-11-07

Primera versión con actualizaciones integradas: ATEMPO comprueba, descarga y verifica las versiones oficiales sin necesidad de conectar el teléfono al ordenador.

### Novedades
- Nueva sección «Actualizaciones» en Configuración: versión instalada, canal, última comprobación y botón «Verificar actualizaciones».
- Comprobación automática en segundo plano al abrir la app, con aviso opcional cuando hay una versión nueva.
- Descarga con progreso y opción de cancelar; la instalación la confirma siempre Android.
- Verificación de cada actualización antes de instalarla: huella SHA-256 publicada en metadatos firmados y certificado oficial del desarrollador.

### Mejoras
- Indicador en Configuración (y en el engranaje de la barra superior) cuando hay una actualización disponible.
