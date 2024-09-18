### Requisitos Funcionales
### Autenticación y Registro de Usuarios

| **Requisito** | **Descripción** |
|---------------|-----------------|
| RF1.1 | Permitir registro con correo electrónico y contraseña, validando formato y seguridad. |
| RF1.2 | Permitir registro con redes sociales y sincronizar datos automáticamente. |
| RF2.1 | Enviar y requerir verificación de correo electrónico para activar la cuenta. |
| RF2.2 | Proveer opción para recuperar y restablecer contraseñas olvidadas mediante un enlace. |
| RF3.1 | Permitir inicio de sesión con correo electrónico y contraseña, y aplicar medidas estándar de autenticación. |
| RF3.2 | Habilitar autenticación de dos factores para añadir seguridad. |
| RF3.3 | Bloquear cuentas tras intentos fallidos y desbloquear automáticamente después de un período específico. |

### Gestión de Actividades y Notificaciones

| **Requisito** | **Descripción** |
|---------------|-----------------|
| RF4.1 | Registrar y proporcionar acceso a los registros de actividades de inicio de sesión. |
| RF4.2 | Enviar notificaciones a los usuarios sobre intentos de acceso no autorizados. |

### Gestión de Perfil de Usuario

| **Requisito** | **Descripción** |
|---------------|-----------------|
| RF5.1 | Permitir la creación, edición y actualización del perfil profesional, incluyendo información personal, experiencia, educación, habilidades y certificaciones. |
| RF5.2 | Permitir la carga de foto de perfil y banner personalizado, y reflejar estos cambios en el perfil. |
| RF6.1 | Permitir la actualización de información personal, experiencia laboral, educación y habilidades de forma inmediata. |
| RF6.2 | Proporcionar vista previa de los cambios en el perfil antes de guardar. |

### Conexiones y Red de Contactos

| **Requisito** | **Descripción** |
|---------------|-----------------|
| RF7.1 | Permitir enviar, recibir y revisar solicitudes de conexión, con notificaciones y sección para solicitudes pendientes. |
| RF8.1 | Permitir aceptar, rechazar y eliminar conexiones, con actualización automática de la lista de contactos. |
| RF9.1 | Proveer interfaz de mensajería para enviar mensajes directos y permitir solicitudes de recomendaciones. |
| RF9.2 | Mostrar recomendaciones recibidas en una sección específica del perfil. |
| RF10.1 | Permitir búsqueda de usuarios por nombre, ubicación, industria, etc., con resultados que permitan enviar solicitudes de conexión. |

### Gestión de Perfil y Publicaciones

| **Requisito** | **Descripción** |
|---------------|-----------------|
| RF11.1 | Permitir a los usuarios crear y publicar actualizaciones de estado desde una sección dedicada en su perfil. |
| RF11.2 | Mostrar actualizaciones de estado en el perfil del usuario y en el feed de sus contactos. |
| RF12.1 | Permitir a los usuarios crear y publicar artículos largos desde una sección específica en su perfil. |
| RF12.2 | Mostrar artículos largos en el perfil del usuario y en el feed de sus contactos. |
| RF13.1 | Permitir a los usuarios adjuntar y compartir fotos en sus publicaciones mediante una opción de carga. |
| RF13.2 | Mostrar fotos adjuntas en las publicaciones en el perfil del usuario y en el feed de sus contactos. |
| RF14.1 | Permitir a los usuarios adjuntar y compartir videos en sus publicaciones mediante una opción de carga. |
| RF14.2 | Mostrar videos adjuntos en las publicaciones en el perfil del usuario y en el feed de sus contactos. |
| RF15.1 | Permitir a los usuarios adjuntar y compartir documentos (PDF, presentaciones, etc.) en sus publicaciones mediante una opción de carga. |
| RF15.2 | Mostrar documentos adjuntos en las publicaciones en el perfil del usuario y en el feed de sus contactos. |
| RF16.1 | Permitir a los usuarios darle "me gusta" a las publicaciones mediante un botón interactivo. |
| RF16.2 | Registrar y mostrar la cantidad de "me gusta" en cada publicación. |
| RF17.1 | Permitir a los usuarios comentar en las publicaciones mediante un campo de comentarios. |
| RF17.2 | Mostrar los comentarios en las publicaciones en el perfil del usuario y en el feed de sus contactos. |
| RF18.1 | Permitir a los usuarios editar sus publicaciones después de haberlas compartido mediante una opción de edición. |
| RF18.2 | Reflejar los cambios en las publicaciones después de la edición. |
| RF19.1 | Permitir a los usuarios eliminar sus publicaciones en cualquier momento mediante una opción de eliminación. |
| RF19.2 | Retirar el contenido no deseado de la vista en el perfil del usuario y en el feed de sus contactos. |

### Búsqueda y Exploración de Perfiles

| **Requisito** | **Descripción** |
|---------------|-----------------|
| RF20.1 | Permitir a los usuarios buscar perfiles de otros profesionales a través de un motor de búsqueda integrado. |
| RF20.2 | Mostrar resultados de búsqueda con información relevante como nombre y cargo. |
| RF21.1 | Permitir a los usuarios buscar empresas por nombre o sector utilizando un motor de búsqueda. |
| RF21.2 | Mostrar resultados de búsqueda con información relevante como nombre de la empresa y ubicación. |
| RF22.1 | Permitir a los usuarios buscar ofertas de empleo utilizando palabras clave o filtros de búsqueda.

### Historias de usuarios
### Autenticación y Registro de Usuarios

| **ID** | **Historia de Usuario** | **Descripción** |
|-------|-------------------------|-----------------|
| 1 | Registro con Correo Electrónico | Como usuario nuevo, quiero registrarme utilizando mi dirección de correo electrónico y una contraseña para que el sistema cree mi cuenta en la plataforma de forma rápida y sencilla. |
| 2 | Registro con Redes Sociales | Como usuario nuevo, quiero poder registrarme utilizando mis cuentas de redes sociales (Google, Facebook, etc.) para que el sistema simplifique el proceso de registro al sincronizar mis datos automáticamente. |
| 3 | Verificación de Correo Electrónico Durante el Registro | Como usuario nuevo, quiero que el sistema verifique mi dirección de correo electrónico durante el proceso de registro para que se asegure de que mi cuenta esté asociada a un correo válido. |
| 4 | Inicio de Sesión Seguro | Como usuario registrado, quiero iniciar sesión de manera segura con mi correo electrónico y contraseña para que el sistema proteja mi cuenta con medidas de autenticación estándar. |
| 5 | Autenticación de Dos Factores | Como usuario registrado, quiero poder habilitar la autenticación de dos factores en mi cuenta para que el sistema añada una capa adicional de seguridad en el inicio de sesión. |
| 6 | Recuperación de Contraseña | Como usuario que ha olvidado mi contraseña, quiero tener la opción de recuperarla a través de un enlace enviado a mi correo electrónico para que el sistema me permita acceder nuevamente a mi cuenta sin dificultades. |
| 7 | Confirmación de Correo Electrónico | Como usuario que se acaba de registrar, quiero recibir un correo de confirmación con un enlace para verificar mi cuenta para que el sistema valide mi correo y active mi cuenta en la plataforma. |
| 8 | Reenviar Enlace de Confirmación de Correo Electrónico | Como usuario que no ha recibido el correo de confirmación, quiero poder solicitar el reenvío del enlace de verificación para que el sistema me permita completar la activación de mi cuenta sin problemas. |
| 9 | Bloqueo Temporal de Cuenta | Como administrador de la plataforma, quiero que las cuentas se bloqueen temporalmente después de varios intentos fallidos de inicio de sesión para que el sistema impida accesos no autorizados y evite ataques de fuerza bruta. |
| 10 | Desbloqueo Automático de Cuenta | Como administrador de la plataforma, quiero que las cuentas bloqueadas temporalmente se desbloqueen automáticamente después de un tiempo específico para que el sistema permita que los usuarios legítimos intenten iniciar sesión nuevamente. |
| 11 | Registro de Actividades de Inicio de Sesión | Como administrador de la plataforma, quiero tener acceso a un registro de las actividades de inicio de sesión para que el sistema me proporcione detalles de accesos y posibles intentos no autorizados. |
| 12 | Notificaciones de Acceso No Autorizado | Como usuario registrado, quiero recibir notificaciones si se detectan intentos de acceso no autorizados en mi cuenta para que el sistema me alerte de posibles amenazas de seguridad. |

### Gestionar Perfil de Usuario

| **ID** | **Historia de Usuario** | **Descripción** |
|-------|-------------------------|-----------------|
| 1 | Creación de Perfil Profesional | Como usuario, quiero crear mi perfil profesional desde cero ingresando información personal como nombre, correo electrónico, experiencia laboral, educación, habilidades y certificaciones, para que el sistema registre esta información y genere un perfil completo que represente mis credenciales y experiencia en la plataforma. |
| 2 | Edición de Perfil Profesional | Como usuario, quiero editar mi perfil profesional ya creado, modificando información como experiencia laboral, educación, habilidades y certificaciones, para que el sistema actualice mi perfil en tiempo real con los cambios que realice, reflejando mi carrera y habilidades actuales. |
| 3 | Carga de Foto de Perfil | Como usuario, quiero cargar una foto de perfil desde mi dispositivo para que el sistema actualice mi perfil con la imagen seleccionada, haciendo que mi perfil sea más visual y represente mi identidad profesional. |
| 4 | Carga de Banner Personalizado | Como usuario, quiero cargar un banner personalizado para mi perfil desde mi dispositivo para que el sistema actualice mi perfil con el banner seleccionado, haciendo que mi perfil sea más atractivo y único. |
| 5 | Actualización de Información Personal | Como usuario, quiero actualizar mi información personal como nombre, dirección o correo electrónico desde una sección de configuración de perfil para que el sistema refleje estos cambios en mi perfil de manera inmediata y precisa. |
| 6 | Actualización de Experiencia Laboral | Como usuario, quiero actualizar la sección de experiencia laboral desde una sección específica de mi perfil para que el sistema registre mis nuevos roles y responsabilidades y actualice mi historial laboral en mi perfil. |
| 7 | Actualización de Educación | Como usuario, quiero actualizar la sección de educación desde una sección específica de mi perfil, añadiendo o modificando mis títulos y estudios, para que el sistema refleje mi nivel educativo y cualquier nueva certificación en mi perfil. |
| 8 | Actualización de Habilidades y Certificaciones | Como usuario, quiero actualizar mis habilidades y certificaciones desde una sección específica de mi perfil para que el sistema registre las nuevas habilidades o logros y elimine las habilidades o certificaciones obsoletas de mi perfil. |
| 9 | Vista Previa de Cambios en el Perfil | Como usuario, quiero ver una vista previa de mi perfil con los cambios realizados antes de guardarlos, para que el sistema me permita revisar la información y el diseño para asegurarme de que todo esté correcto antes de publicarlo en la plataforma. |

### Conexiones y Red de Contactos

| **ID** | **Historia de Usuario** | **Descripción** |
|-------|-------------------------|-----------------|
| 1 | Enviar Solicitudes de Conexión | Como usuario, quiero enviar solicitudes de conexión a otros usuarios seleccionados, incluyendo un mensaje opcional si lo deseo, para que el sistema registre mi solicitud y notifique al destinatario para que pueda ampliar mi red profesional. |
| 2 | Recibir Notificaciones de Solicitud de Conexión | Como usuario, quiero recibir notificaciones en la plataforma y por correo electrónico cuando alguien me envíe una solicitud de conexión para que el sistema me informe de manera oportuna y pueda gestionar la solicitud adecuadamente. |
| 3 | Revisar Solicitudes de Conexión Pendientes | Como usuario, quiero revisar todas las solicitudes de conexión pendientes en una sección dedicada que muestre el nombre, foto de perfil y resumen del perfil del solicitante, para que el sistema me permita aceptar o rechazar la conexión desde esa misma sección. |
| 4 | Aceptar o Rechazar Solicitudes de Conexión | Como usuario, quiero tener la opción de aceptar o rechazar solicitudes de conexión con un solo clic desde la sección de solicitudes pendientes, para que el sistema actualice automáticamente mi red profesional y notifique al solicitante sobre mi decisión. |
| 5 | Eliminar Conexiones | Como usuario, quiero poder eliminar conexiones existentes desde una sección de gestión de contactos, para que el sistema elimine la conexión de mi red y actualice mi lista de contactos en tiempo real. |
| 6 | Ver Actualizaciones de Contactos | Como usuario, quiero ver un feed de noticias con las actualizaciones recientes de mis contactos, incluyendo publicaciones y cambios de perfil, para que el sistema muestre estas actualizaciones ordenadas cronológicamente en mi feed. |
| 7 | Enviar Mensajes a Conexiones | Como usuario, quiero enviar mensajes directos a mis conexiones utilizando una interfaz de mensajería en la plataforma, para que el sistema permita una comunicación rápida y directa con mis contactos profesionales. |
| 8 | Solicitar Recomendaciones | Como usuario, quiero solicitar recomendaciones a mis conexiones proporcionando detalles específicos sobre lo que me gustaría que incluyeran, para que el sistema envíe una solicitud de recomendación al contacto seleccionado. |
| 9 | Ver Recomendaciones Recibidas | Como usuario, quiero ver todas las recomendaciones que he recibido en una sección de mi perfil, para que el sistema muestre el texto de la recomendación, el nombre del contacto que la escribió y la fecha en que se recibió. |
| 10 | Buscar Conexiones en la Red | Como usuario, quiero utilizar una función de búsqueda para encontrar usuarios específicos en la plataforma por nombre, ubicación, industria y otras métricas relevantes, para que el sistema me muestre los resultados de búsqueda y me permita enviar solicitudes de conexión desde la lista de resultados. |

### Gestión de Perfil y Publicaciones

| **ID** | **Historia de Usuario** | **Descripción** |
|-------|-------------------------|-----------------|
| 1 | Crear Actualización de Estado | Como usuario, quiero poder crear y publicar actualizaciones de estado desde una sección dedicada en mi perfil, para que el sistema registre y muestre estas actualizaciones a mi red de contactos. |
| 2 | Publicar Artículos Largos | Como usuario, quiero poder crear y publicar artículos más largos desde una sección específica en mi perfil, para que el sistema permita compartir contenido extenso con mi red de contactos. |
| 3 | Compartir Fotos en Publicaciones | Como usuario, quiero poder adjuntar y compartir fotos en mis publicaciones desde una opción de carga en la interfaz de publicaciones, para que el sistema actualice mis publicaciones con contenido visual. |
| 4 | Compartir Videos en Publicaciones | Como usuario, quiero poder adjuntar y compartir videos en mis publicaciones desde una opción de carga en la interfaz de publicaciones, para que el sistema permita transmitir información de manera dinámica. |
| 5 | Compartir Documentos en Publicaciones | Como usuario, quiero poder adjuntar y compartir documentos en mis publicaciones desde una opción de carga en la interfaz de publicaciones, para que el sistema facilite la distribución de archivos relevantes con mi red de contactos. |
| 6 | Programar Publicaciones | Como usuario, quiero poder programar la publicación de actualizaciones, artículos, fotos, videos y documentos para que el sistema publique automáticamente el contenido en la fecha y hora que elija. |
| 7 | Gestionar Comentarios en Publicaciones | Como usuario, quiero poder gestionar los comentarios en mis publicaciones, incluyendo la opción de responder, eliminar o marcar como inapropiados para que el sistema me permita mantener un control sobre la interacción en mi contenido. |
| 8 | Ver Estadísticas de Publicaciones | Como usuario, quiero poder ver estadísticas relacionadas con mis publicaciones, como el número de vistas, likes, comentarios y compartidos, para que el sistema me proporcione información sobre el impacto de mi contenido. |
| 9 | Promocionar Publicaciones | Como usuario, quiero tener la opción de promocionar ciertas publicaciones para que el sistema aumente su visibilidad dentro de la plataforma y llegue a una audiencia más amplia. |

### Búsqueda y Exploración de Perfiles

| ID | Historia de Usuario | Descripción |
|----|---------------------|-------------|
| 1 | Búsqueda de Perfiles | Como usuario, quiero poder buscar perfiles de otros profesionales a través de un motor de búsqueda integrado en la plataforma, para que el sistema me permita encontrar personas relevantes para mi red de contactos o colaboraciones. |
| 2 | Búsqueda de Empresas | Como usuario, quiero poder buscar empresas por nombre o sector utilizando un motor de búsqueda, para que el sistema facilite la identificación de organizaciones de interés o con las que desee establecer contacto. |
| 3 | Búsqueda de Ofertas de Empleo | Como usuario, quiero buscar ofertas de empleo utilizando palabras clave o filtros de búsqueda, para que el sistema muestre oportunidades laborales que se alineen con mis habilidades y experiencia. |
| 4 | Filtrar Búsqueda por Ubicación | Como usuario, quiero poder filtrar los resultados de búsqueda por ubicación geográfica, para que el sistema me permita encontrar perfiles o ofertas de empleo en una región específica o cercana a mi ubicación actual. |
| 5 | Filtrar Búsqueda por Industria | Como usuario, quiero filtrar los resultados de búsqueda por industria o sector, para que el sistema me permita descubrir oportunidades o profesionales en el campo en el que estoy interesado. |
| 6 | Filtrar Búsqueda por Nivel de Experiencia | Como usuario, quiero poder filtrar los resultados de búsqueda por nivel de experiencia (principiante, intermedio, avanzado), para que el sistema me ayude a enfocarme en perfiles o empleos que correspondan a mi nivel actual de experiencia. |
| 7 | Ver Nombre y Cargo en Resultados de Búsqueda | Como usuario, quiero ver el nombre y el cargo actual de una persona en los resultados de búsqueda, para que el sistema me permita evaluar rápidamente si el perfil es relevante antes de profundizar en la información. |
| 8 | Ver Nombre de Empresa y Ubicación en Resultados | Como usuario, quiero ver el nombre de la empresa y su ubicación en los resultados de búsqueda, para que el sistema facilite la identificación de organizaciones de interés o cercanas. |
| 9 | Ver Título y Resumen de Ofertas de Empleo | Como usuario, quiero ver el título del puesto y un breve resumen de las responsabilidades en los resultados de búsqueda de ofertas de empleo, para que el sistema me ayude a determinar si vale la pena revisar la oferta en más detalle. |
| 10 | Guardar Búsquedas Realizadas | Como usuario, quiero poder guardar las búsquedas que realizo frecuentemente, para que el sistema me permita acceder a ellas rápidamente sin tener que volver a ingresar los filtros o palabras clave. |
| 11 | Guardar Perfiles Favoritos | Como usuario, quiero poder guardar perfiles de personas que me interesen, para que el sistema me permita volver a revisarlos más tarde o mantener un registro de posibles colaboradores o contactos. |
| 12 | Guardar Ofertas de Empleo Favoritas | Como usuario, quiero poder guardar ofertas de empleo que me interesen, para que el sistema me permita volver a aplicar o revisarlas cuando sea más conveniente. |

### Ofertas de Empleo

| ID | Historia de Usuario | Descripción |
|----|---------------------|-------------|
| 1 | Publicar Ofertas de Empleo | Como empresa, quiero poder crear y publicar nuevas ofertas de empleo directamente desde la plataforma, para que el sistema las registre y muestre estas ofertas a todos los usuarios interesados en buscar oportunidades laborales. |
| 2 | Establecer Requisitos de la Oferta de Empleo | Como empresa, quiero poder definir requisitos específicos (habilidades, experiencia, ubicación) en las ofertas de empleo, para que el sistema permita a los postulantes aplicar solo si cumplen con los criterios establecidos. |
| 3 | Definir Fecha de Cierre para la Oferta de Empleo | Como empresa, quiero poder establecer una fecha límite para la recepción de postulaciones en cada oferta de empleo, para que el sistema retire automáticamente la oferta cuando se alcance el plazo definido. |
| 4 | Postularse a Ofertas de Empleo | Como usuario, quiero poder postularme a las ofertas de empleo directamente desde la plataforma, para que el sistema registre mi postulación y la envíe automáticamente a la empresa correspondiente. |
| 5 | Adjuntar Documentos a la Postulación | Como usuario, quiero poder adjuntar mi currículum y otros documentos relevantes a mi postulación, para que el sistema envíe toda la información necesaria a la empresa en el formato adecuado. |
| 6 | Guardar Ofertas de Empleo para Postularse Más Tarde | Como usuario, quiero poder guardar ofertas de empleo en una lista para postularme más tarde, para que el sistema mantenga accesibles las ofertas seleccionadas desde mi perfil. |
| 7 | Ver el Estado de Mis Postulaciones | Como usuario, quiero poder ver el estado de mis postulaciones (en revisión, rechazado, entrevista) desde mi perfil, para que el sistema actualice automáticamente el estado de cada postulación en tiempo real. |
| 8 | Recibir Notificaciones de Actualización en Mis Postulaciones | Como usuario, quiero recibir notificaciones cuando el estado de mi postulación cambie o se actualicen detalles de la oferta de empleo, para que el sistema me informe automáticamente de estos cambios. |
| 9 | Revisar Aplicaciones Recibidas | Como empresa, quiero poder revisar todas las aplicaciones recibidas para una oferta de empleo desde la plataforma, para que el sistema organice y muestre todas las postulaciones en un único lugar. |
| 10 | Filtrar Candidatos por Requisitos | Como empresa, quiero poder filtrar a los candidatos según criterios como experiencia, habilidades y educación, para que el sistema muestre solo a los candidatos que cumplen con los requisitos establecidos para la oferta. |
| 11 | Contactar Candidatos Seleccionados | Como empresa, quiero poder contactar a los candidatos seleccionados directamente desde la plataforma, para que el sistema permita enviar mensajes o invitaciones a entrevistas a través de la misma aplicación. |
| 12 | Gestionar el Proceso de Selección | Como empresa, quiero poder organizar las etapas del proceso de selección (entrevistas, evaluaciones) desde la plataforma, para que el sistema gestione y facilite el flujo de selección de manera eficiente. |

### Mensajería y Notificaciones

| ID | Historia de Usuario | Descripción |
|----|---------------------|-------------|
| 1 | Enviar Mensajes Internos | Como usuario, quiero enviar mensajes internos a otros usuarios dentro de la plataforma para que el sistema gestione la comunicación de manera segura y privada entre los perfiles. |
| 2 | Recibir Mensajes Internos | Como usuario, quiero recibir mensajes internos de otros usuarios dentro de la plataforma para que los mensajes se muestren en mi bandeja de entrada en tiempo real. |
| 3 | Enviar Mensajes a Grupos de Usuarios | Como usuario, quiero poder enviar mensajes a varios usuarios al mismo tiempo dentro de la plataforma para que la funcionalidad de mensajería grupal esté disponible en un solo lugar. |
| 4 | Recibir Notificaciones en Tiempo Real | Como usuario, quiero recibir notificaciones en tiempo real para nuevas solicitudes de conexión, mensajes y actualizaciones de mi red para que el sistema me alerte automáticamente de cualquier novedad en mi perfil. |
| 5 | Gestionar el Tipo de Notificaciones | Como usuario, quiero poder gestionar el tipo de notificaciones que recibo (mensajes, solicitudes, comentarios) para que el sistema solo me envíe alertas relevantes según mis preferencias. |
| 6 | Gestionar la Frecuencia de las Notificaciones | Como usuario, quiero poder ajustar la frecuencia de las notificaciones para que el sistema limite la cantidad de alertas según los intervalos de tiempo que elija. |
| 7 | Ver Historial de Mensajes | Como usuario, quiero ver un historial completo de todos los mensajes que he enviado y recibido en la plataforma para que el sistema me permita acceder a conversaciones anteriores cuando lo necesite. |
| 8 | Ver Historial de Notificaciones | Como usuario, quiero ver un historial de las notificaciones anteriores que he recibido en la plataforma para que pueda revisar las actividades relevantes que sucedieron en mi perfil en cualquier momento. |
| 9 | Eliminar Mensajes y Notificaciones del Historial | Como usuario, quiero poder eliminar mensajes y notificaciones antiguos del historial para que el sistema mantenga mi bandeja de entrada y mis alertas más organizadas. |

### Privacidad y Configuración de la Cuenta

| ID | Historia de Usuario | Descripción |
|----|---------------------|-------------|
| 1 | Ajustar Privacidad del Perfil | Como usuario, quiero ajustar la privacidad de mi perfil para controlar quién puede ver mi información y publicaciones, de modo que el sistema permita una configuración flexible y personalizada de la visibilidad. |
| 2 | Seleccionar Visibilidad del Perfil | Como usuario, quiero seleccionar quién puede ver mi perfil (público, solo amigos, privado) para que el sistema permita restringir la visibilidad de mi información personal según mis preferencias. |
| 3 | Configurar Privacidad de Publicaciones | Como usuario, quiero ajustar la privacidad de mis publicaciones para que el sistema permita que solo las personas que elija puedan ver mis actualizaciones y fotos. |
| 4 | Ajustar Privacidad de Publicaciones Antiguas | Como usuario, quiero configurar opciones específicas para la visibilidad de mis publicaciones antiguas para que el sistema pueda hacerlas privadas o visibles solo para ciertos usuarios según mis decisiones. |
| 5 | Gestionar Configuración de Notificaciones | Como usuario, quiero gestionar la configuración de notificaciones (tipo, frecuencia) para que el sistema me permita ajustar cómo y cuándo recibo alertas de actividades en mi perfil. |
| 6 | Cambiar Contraseña | Como usuario, quiero cambiar mi contraseña para mantener la seguridad de mi cuenta, de modo que el sistema permita modificarla fácilmente cuando lo considere necesario. |
| 7 | Configurar Información de Contacto | Como usuario, quiero poder actualizar mi información de contacto (correo electrónico, número de teléfono) para que el sistema refleje los datos correctos en mi perfil y facilite la comunicación. |
| 8 | Eliminar Cuenta | Como usuario, quiero poder eliminar mi cuenta si decido que ya no deseo usar la plataforma, de modo que el sistema elimine todos mis datos y publicaciones de manera definitiva y segura. |
| 9 | Descargar Datos Personales | Como usuario, quiero descargar una copia de mis datos personales almacenados en la plataforma para revisar o mantener un registro de mi información en caso de que decida eliminar mi cuenta. |
| 10 | Gestionar Sesiones Activas | Como usuario, quiero ver y gestionar las sesiones activas en mi cuenta para que el sistema permita revisar en qué dispositivos estoy conectado y cerrar sesiones en caso de que detecte actividad sospechosa. |
| 11 | Configurar Autenticación de Dos Factores | Como usuario, quiero activar la autenticación de dos factores para añadir una capa adicional de seguridad a mi cuenta, de modo que el sistema requiera un segundo factor de autenticación además de la contraseña. |




### Tabla 1: Seguridad

| **ID** | **Fuente**      | **Estímulo**                              | **Artefacto** | **Ambiente**         | **Respuesta**                                                    | **Medida de Respuesta**               |
|--------|-----------------|------------------------------------------|---------------|----------------------|------------------------------------------------------------------|--------------------------------------|
| S1     | Usuario         | Intento de inicio de sesión con credenciales válidas | Sistema       | Operación normal     | El usuario es autenticado correctamente.                        | Tiempo de autenticación ≤ 2 segundos |
| S2     | Usuario         | Intento de inicio de sesión con credenciales inválidas | Sistema       | Operación normal     | El sistema bloquea el acceso y notifica al usuario sobre el error. | Tasa de errores de autenticación ≤ 1%  |
| S3     | Sistema         | Transmisión de datos sensibles             | Sistema       | Operación normal     | La información del usuario está cifrada.                        | Cifrado aplicado 100%                |

### Tabla 2: Escalabilidad

| **ID** | **Fuente**      | **Estímulo**                              | **Artefacto** | **Ambiente**         | **Respuesta**                                                    | **Medida de Respuesta**               |
|--------|-----------------|------------------------------------------|---------------|----------------------|------------------------------------------------------------------|--------------------------------------|
| E1     | Sistema         | Aumento gradual de usuarios y conexiones simultáneas | Sistema       | Operación normal     | El sistema maneja el aumento sin degradar el rendimiento.         | Tiempo de respuesta ≤ 3 segundos con 1000 usuarios concurrentes |
| E2     | Administrador   | Añadir nueva funcionalidad                 | Sistema       | Operación normal     | El sistema integra la nueva funcionalidad sin interrupciones.    | Tiempo para integrar ≤ 1 semana     |

### Tabla 3: Rendimiento

| **ID** | **Fuente**      | **Estímulo**                              | **Artefacto** | **Ambiente**         | **Respuesta**                                                    | **Medida de Respuesta**               |
|--------|-----------------|------------------------------------------|---------------|----------------------|------------------------------------------------------------------|--------------------------------------|
| R1     | Usuario         | Realización de una búsqueda                | Sistema       | Operación normal     | La búsqueda devuelve resultados en tiempo real.                   | Tiempo de respuesta ≤ 1 segundo      |
| R2     | Usuario         | Envío y recepción de mensajes              | Sistema       | Operación normal     | Los mensajes se envían y reciben en tiempo real.                 | Tiempo de entrega ≤ 2 segundos       |

### Tabla 4: Disponibilidad

| **ID** | **Fuente**      | **Estímulo**                              | **Artefacto** | **Ambiente**         | **Respuesta**                                                    | **Medida de Respuesta**               |
|--------|-----------------|------------------------------------------|---------------|----------------------|------------------------------------------------------------------|--------------------------------------|
| D1     | Administrador   | Monitoreo continuo del sistema            | Sistema       | Operación normal     | El sistema está disponible con un mínimo de tiempo de inactividad. | Tiempo de inactividad anual ≤ 1 hora |

### Tabla 5: Mantenibilidad

| **ID** | **Fuente**      | **Estímulo**                              | **Artefacto** | **Ambiente**         | **Respuesta**                                                    | **Medida de Respuesta**               |
|--------|-----------------|------------------------------------------|---------------|----------------------|------------------------------------------------------------------|--------------------------------------|
| M1     | Desarrollador   | Actualización del código                  | Sistema       | Operación normal     | El código se actualiza sin errores y sin impactar la funcionalidad existente. | Tiempo de actualización ≤ 2 días     |
| M2     | Desarrollador   | Revisión y refactorización del código     | Sistema       | Operación normal     | El código modular facilita la revisión y refactorización.        | Tiempo de refactorización ≤ 3 días   |

### Tabla 6: Usabilidad

| **ID** | **Fuente**      | **Estímulo**                              | **Artefacto** | **Ambiente**         | **Respuesta**                                                    | **Medida de Respuesta**               |
|--------|-----------------|------------------------------------------|---------------|----------------------|------------------------------------------------------------------|--------------------------------------|
| U1     | Usuario         | Interacción del usuario con la interfaz   | Sistema       | Operación normal     | La interfaz es intuitiva y permite realizar tareas fácilmente.   | Tasa de satisfacción de usuarios ≥ 85% |
| U2     | Usuario         | Uso de tutoriales o guías de uso          | Sistema       | Operación normal     | Los usuarios comprenden y utilizan las nuevas funcionalidades efectivamente. | Porcentaje de usuarios que completan los tutoriales ≥ 90% |

### Link Miro
https://miro.com/welcomeonboard/OUthS3pHNVl4M1hnUEsyallWbzRzZVJjc3JFc1BSTXEyckFkTGo1TkEzZ0FsWXNEbEFmaDVtcWM0UE9Zckt4WXwzNDU4NzY0NTk5OTQzOTkxNjk0fDI=?share_link_id=217920553360 

### Diagrama de clases
![DiagramClassProject](https://github.com/user-attachments/assets/0d1e7fe0-6cd4-47b4-9b21-e3fa98205a64)

### Diagrama de contexto
https://miro.com/welcomeonboard/U1dhQ3NFTzIwVGxSWjd3cFpzVzllUkt5aXE0aFRvcXowNVUxTW90WnNnbDNjeW80NWV1RFY0V3pBS3VLcW9RbnwzNDU4NzY0NTc5Njg2ODU2Njk4fDI=?share_link_id=523031445910

![DIAGRAMA CONTEXTO](https://github.com/user-attachments/assets/ddb5ab3f-0826-4157-9c53-77480af51e49)



