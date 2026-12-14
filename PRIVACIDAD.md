# ATEMPO — Política de privacidad

**Vigente desde: 2026-12-04**

ATEMPO es una aplicación de alarmas, tareas, notas, medicamentos y calendario para Android. Esta política explica qué datos maneja, dónde se guardan y qué sale del teléfono. La versión corta es: **tus datos se quedan en tu teléfono.** ATEMPO no tiene cuentas, no tiene servidores propios, no muestra anuncios y no vende ni comparte datos personales.

Contacto del responsable: andresmesino1111@gmail.com

## 1. Qué datos guarda ATEMPO y dónde

Todo lo que creas o registras en ATEMPO se guarda **únicamente en la memoria del teléfono** (base de datos local y preferencias de la app):

- Alarmas, tareas, notas y listas, eventos del calendario y sus recordatorios.
- Medicamentos, dosis, horarios y el registro de tomas. Son **datos de salud**: nunca salen del teléfono, no se envían a ningún servidor y no se usan para publicidad ni análisis.
- Historial de alarmas, estadísticas y logros (se calculan en el teléfono).
- Preferencias (tema, tonos, formato de hora, etc.).
- Para los retos de alarma con código QR o con foto de un objeto, ATEMPO guarda en la alarma el texto del código o una firma numérica reducida de la imagen. **No guarda fotografías ni las envía a ningún sitio.**

No hay cuenta ni inicio de sesión, y ATEMPO no tiene acceso a tu contenido desde fuera del teléfono. Si desinstalas la app, esos datos se eliminan con ella. Android puede incluirlos en sus copias de seguridad según la configuración de tu dispositivo.

## 2. Qué sale del teléfono

### 2.1 Informes de errores (Firebase Crashlytics)

Para poder corregir fallos y alarmas que no suenan a tiempo, ATEMPO envía informes técnicos a **Firebase Crashlytics** (servicio de Google). Un informe puede contener:

- Datos del dispositivo: fabricante, modelo, versión de Android, memoria, versión de ATEMPO e identificador de instalación de Crashlytics.
- Errores de la app: descripción del fallo y su traza técnica.
- Alarmas que no sonaron, sonaron con más de 60 segundos de retraso o no pudieron sonar: tipo de elemento (alarma, medicamento, tarea) e identificador interno numérico, hora programada, retraso, causa probable y estado de los permisos (alarmas exactas, batería, inicio automático).

**No se envían** nombres ni contenido de alarmas, tareas, notas, eventos ni medicamentos, ni ningún dato de salud.

Puedes **desactivarlo en cualquier momento** en Configuración › Informes de errores. Google trata estos datos según su política de privacidad: <https://firebase.google.com/support/privacy>.

### 2.2 Compra de ATEMPO Pro (Google Play)

En la versión de Google Play, ATEMPO Pro es un pago único que **procesa Google Play**. ATEMPO nunca ve ni guarda tus datos de pago; solo recibe de Google Play la confirmación de si la compra existe, y guarda ese estado en el teléfono para que Pro funcione sin conexión.

### 2.3 Comparación opcional de festivos

En Calendario › Festivos puedes pulsar «Comparar con fuente en línea». Solo entonces ATEMPO consulta el servicio público Nager.Date con el código de país y el año (sin ningún dato personal). Los festivos se calculan por defecto en el teléfono y ninguna alarma depende de esta consulta.

### 2.4 Actualizaciones (solo versión de GitHub)

La versión que se distribuye fuera de Google Play comprueba si hay una versión nueva consultando el repositorio público de lanzamientos en GitHub. No envía datos personales. La versión de Google Play no incluye esta función: Google Play actualiza la app.

## 3. Reloj Amazfit (solo versión fuera de Google Play)

El reloj Amazfit existe únicamente en la versión de ATEMPO que se distribuye fuera de Google Play y no forma parte de ATEMPO Pro. La versión de Google Play no incluye esta función. Si en la otra versión vinculas un reloj Amazfit, el intercambio se hace mediante un servidor **local del propio teléfono (127.0.0.1)**, al que solo puede acceder la app Zepp instalada en el mismo teléfono con un código de vinculación temporal. El reloj solo lee las próximas alarmas (hora y nombre). ATEMPO no envía esos datos a Internet; el trayecto entre la app Zepp y el reloj lo gestiona la propia app Zepp, sujeta a su política de privacidad.

## 4. Permisos

ATEMPO pide permisos solo para su función: notificaciones, alarmas exactas, pantalla completa sobre el bloqueo (la pantalla de alarma), servicio en primer plano mientras suena una alarma, reinicio del teléfono (reprogramar alarmas), vibración, cámara (solo para los retos de QR y foto, y solo cuando los usas) y reconocimiento de actividad (solo para el reto de pasos). Internet se usa únicamente para lo descrito en la sección 2. ATEMPO no accede a tus contactos, ubicación, micrófono, mensajes ni archivos personales.

## 5. Menores

ATEMPO no está dirigida a menores de 13 años y no recopila datos personales de nadie.

## 6. Tus derechos y control

Como los datos están en tu teléfono, tú los controlas: puedes editarlos o borrarlos desde la app, borrar los datos de la app en los ajustes de Android o desinstalarla. Puedes desactivar el envío de informes de errores. Para preguntas, o para pedir la eliminación de informes de errores asociados a tu instalación, escribe a andresmesino1111@gmail.com.

## 7. Cambios

Si esta política cambia, se actualizará este documento y su fecha de vigencia.

---

## Summary in English

**Effective 2026-12-04.** ATEMPO (alarms, tasks, notes, medications, calendar) keeps all your data **on your phone only**. There are no accounts, no ads and no ATEMPO servers; we do not sell or share personal data. Medication data is health data and never leaves the device. QR/photo alarm challenges store only a code text or a small numeric signature, never photos.

What leaves the device: (1) **Firebase Crashlytics** error reports (device model, Android version, app version, crashes, and late/missed alarm diagnostics with internal numeric IDs; never names or content), which you can turn off in Settings › Error reports; (2) the one-time **ATEMPO Pro** purchase, handled entirely by **Google Play** (ATEMPO never sees payment data); (3) an optional, user-triggered holiday check against the public Nager.Date service (country code and year only). The optional Amazfit watch bridge exists only in the version distributed outside Google Play (not part of ATEMPO Pro) and is local to the phone (127.0.0.1). Contact: andresmesino1111@gmail.com.

## Anexo: respaldo exportado (0.23.0)

«Exportar respaldo» crea un archivo local con tus datos (incluidos los de medicamentos) y lo guarda donde tú elijas con el selector de archivos de Android. ATEMPO **no sube ni envía ese archivo a ningún sitio**; qué haces con él (guardarlo en el teléfono, en tu nube o pasarlo a otro dispositivo) depende solo de ti. Quien tenga el archivo puede leer su contenido, así que guárdalo con el mismo cuidado que tus datos. «Importar respaldo» solo lee el archivo que tú eliges.
