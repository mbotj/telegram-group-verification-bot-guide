# Telegram Bot de verificación de grupos · Guía de uso

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · **Español** · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Gestiona permisos de grupo, palabras clave, saludos, presets compartidos y apertura y cierre de sesiones en Telegram y la web. El acceso depende de los permisos del propietario y del administrador.

[Página del producto](https://krgbot.com/intl/es/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_es) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Todos los bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/es.md)

## Funciones

- Establezca coincidencia de palabras clave exacta o parcial, múltiples respuestas, roles elegibles y estado de activación.
- Configure hasta cinco mensajes de bienvenida con contenido, medios, botones y retrasos de eliminación separados.
- Guarde palabras clave y preselecciones de bienvenida y grupos de enlaces para actualizaciones en vivo.
- Configure el texto y las imágenes para abrir y cerrar sesiones por separado. Guarde, obtenga una vista previa y ejecute acciones de grupo manualmente.
- Compruebe los detalles del grupo y los permisos del bot, anexe mensajes, cree o renueve enlaces de invitación y vuelva a cargar información.
- El propietario administra los ID de administrador y el mensaje de inicio global. Los administradores solo administran los grupos que se les han asignado.

## Guía de uso

### 1. Operaciones diarias

Accede al bot principal desde la creación de grupos, clona según instrucciones y entra con la clave de gestión correspondiente. Añade tu bot al grupo con los permisos necesarios. La propiedad se verifica con el propietario real de Telegram. El propietario concede o revoca administradores por Telegram UID y vincula cuentas web con UID reales. Los administradores gestionan solo grupos autorizados, sin añadir administradores ni cambiar el inicio global. Comprobar un grupo solo actualiza la verificación; retirarlo desvincula su configuración de esta instancia.

### 2. Mensajes y ajustes

La coincidencia exacta compara todo el mensaje; la difusa busca texto contenido. Selecciona identidad de activación para respuestas a administradores. Prueba un grupo antes de guardar un preajuste multigrupo. Cada palabra permite respuestas independientes: exacta/difusa, todos/admin, activación, texto, botones y medios. Hasta cinco bienvenidas con segundos de limpieza propios; 0 conserva. Los preajustes vinculados en vivo aplican cambios a todos sus grupos. Eliminarlos conserva el nombre del vínculo pero desactiva palabras y bienvenida; recrear el mismo nombre las reactiva. Revisa ámbito y confirma vaciado y acciones exactas masivas. Configura texto, imágenes y botones de inicio/fin de clase por separado. Guarda, previsualiza y confirma antes de ejecutar; conserva silencios independientes existentes. Imágenes: 10 MiB; animación, vídeo, documentos, audio o voz: 50 MiB; total por instancia: 100 MiB. Previsualiza tras subir; ID del bot se vincula automáticamente. Puedes reutilizar medios de esta instancia. Botones http, https, tg o callback original por filas; edición avanzada conserva JSON bidimensional. Según reglas originales, inicio y clases conservan configuración sin mostrar botones JSON. Emoji normales admitidos, Emoji personalizados premium no.

### 3. Revisión y permisos

Comprueba instancia, grupo y permisos. Fijar, invitar y cambiar derechos requieren permisos Telegram propios; guardar o vincular no prueba derechos actuales. Grupo ausente: comprueba presencia del bot y propietario real, luego verifica otra vez. Fijar requiere ID real del mensaje del grupo. Puedes crear invitaciones temporales, actualizar enlaces o reload. En cola aún exige resultado de entrega Telegram. Restablecer con el texto indicado solo borra ajustes de grupos de esta instancia, sin afectar otras ni cuentas de plataforma. Errores conservan borradores; ante conflictos recarga y revisa antes de guardar.

## Preguntas frecuentes

### ¿Quién puede administrar grupos?

El propietario administra el mensaje de inicio global, el acceso de administrador y los enlaces entre las cuentas web y los ID de usuario reales de Telegram. Los administradores solo administran los grupos que se les han asignado.

### ¿Pueden las palabras clave y los saludos incluir medios?

Cargar o reutilizar medios de esta instancia. Guardarlo y previsualizarlo. La compatibilidad con botones varía. Los mensajes de inicio y los mensajes de apertura y cierre de sesión no muestran los botones JSON.

### ¿Qué grupos se ven afectados por los cambios en un preset?

Compruebe todos los grupos vinculados antes de editarlos, ya que los cambios se aplicarán inmediatamente. Al eliminar un ajuste preestablecido, su nombre permanece vinculado. Al volver a crearla con el mismo nombre, se vuelve a activar.

### ¿Por qué no se pudo fijar o crear un enlace de invitación?

Comprueba que el bot todavía está en el grupo y tiene los permisos de administrador necesarios. El mensaje ID debe pertenecer al grupo objetivo. Guardar la configuración no puede otorgar permisos a Telegram.
