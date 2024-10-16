### Requisitos Funcionales
### Autenticación y Registro de Usuarios

| **Requisito** | **Descripción** |
|---------------|-----------------|
| RF1.1 | Permitir registro con correo electrónico y contraseña. |
| RF1.2 | Permitir registro con redes sociales. |
| RF2.1 | Enviar y requerir verificación de correo electrónico para activar la cuenta. |
| RF2.2 | Proveer opción para recuperar y restablecer contraseñas olvidadas mediante un enlace. |
| RF3.1 | Permitir inicio de sesión con correo electrónico y contraseña. |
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
### 1. Autenticación y Registro de Usuarios

| **ID** | **Historia de Usuario**                                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | Como usuario nuevo, quiero registrarme utilizando mi dirección de correo electrónico y una contraseña para que el sistema cree mi cuenta. |
| 2      | Como usuario nuevo, quiero poder registrarme utilizando mis cuentas de redes sociales para que el sistema simplifique el proceso de registro.|
| 3      | Como usuario nuevo, quiero que el sistema verifique mi dirección de correo electrónico durante el proceso de registro para asegurar su validez.|
| 4      | Como usuario registrado, quiero iniciar sesión de manera segura con mi correo electrónico y contraseña para proteger mi cuenta.                |
| 5      | Como usuario registrado, quiero poder habilitar la autenticación de dos factores en mi cuenta para añadir una capa de seguridad.              |
| 6      | Como usuario que ha olvidado mi contraseña, quiero recuperarla a través de un enlace enviado a mi correo electrónico para volver a acceder.  |
| 7      | Como usuario que se acaba de registrar, quiero recibir un correo de confirmación con un enlace para verificar mi cuenta.                     |
| 8      | Como usuario que no ha recibido el correo de confirmación, quiero solicitar el reenvío del enlace de verificación para completar la activación. |
| 9      | Como administrador de la plataforma, quiero que las cuentas se bloqueen temporalmente después de intentos fallidos de inicio de sesión.       |
| 10     | Como administrador de la plataforma, quiero que las cuentas bloqueadas temporalmente se desbloqueen automáticamente después de un tiempo específico. |
| 11     | Como administrador de la plataforma, quiero acceso a un registro de actividades de inicio de sesión para detectar accesos no autorizados.     |
| 12     | Como usuario registrado, quiero recibir notificaciones de intentos de acceso no autorizados en mi cuenta para estar al tanto de amenazas.    |
| 13     | Como representante de una empresa, quiero registrar la empresa utilizando una dirección de correo corporativa y una contraseña.               |
| 14     | Como representante de una empresa, quiero poder registrar la empresa utilizando una cuenta corporativa en redes sociales.                     |
| 15     | Como representante de una empresa, quiero que el sistema verifique la dirección de correo corporativo durante el registro.                   |
| 16     | Como representante de una empresa registrada, quiero poder iniciar sesión de manera segura con el correo corporativo y una contraseña.        |
| 17     | Como representante de una empresa, quiero habilitar la autenticación de dos factores para la cuenta de mi empresa.                            |
| 18     | Como representante de una empresa que ha olvidado la contraseña, quiero recuperarla mediante un enlace enviado al correo corporativo.       |

---

### 2. Gestionar Perfil de Usuario

| **ID** | **Historia de Usuario**                                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | Como usuario, quiero crear mi perfil profesional ingresando información personal para que el sistema registre esta información.              |
| 2      | Como usuario, quiero editar mi perfil profesional, modificando información para que el sistema actualice mi perfil en tiempo real.          |
| 3      | Como usuario, quiero cargar una foto de perfil para que el sistema actualice mi perfil con la imagen seleccionada.                          |
| 4      | Como usuario, quiero cargar un banner personalizado para hacer mi perfil más atractivo y único.                                           |
| 5      | Como usuario, quiero actualizar mi información personal desde una sección de configuración de perfil.                                       |
| 6      | Como usuario, quiero actualizar la sección de experiencia laboral desde mi perfil.                                                         |
| 7      | Como usuario, quiero actualizar la sección de educación desde mi perfil.                                                                    |
| 8      | Como usuario, quiero actualizar mis habilidades y certificaciones desde una sección de mi perfil.                                          |
| 9      | Como usuario, quiero ver una vista previa de mi perfil con los cambios realizados antes de guardarlos.                                    |
| 10     | Como representante de una empresa, quiero crear un perfil corporativo que incluya el nombre y la descripción de la empresa.                 |
| 11     | Como representante de una empresa, quiero editar la información del perfil corporativo.                                                    |
| 12     | Como representante de una empresa, quiero cargar un banner personalizado en el perfil corporativo.                                         |
| 13     | Como representante de una empresa, quiero cargar un video promocional en el perfil.                                                       |

---

### 3. Conexiones y Red de Contactos

| **ID** | **Historia de Usuario**                                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | Como usuario, quiero enviar solicitudes de conexión a otros usuarios, incluyendo un mensaje opcional.                                      |
| 2      | Como usuario, quiero recibir notificaciones cuando alguien me envíe una solicitud de conexión.                                               |
| 3      | Como usuario, quiero revisar todas las solicitudes de conexión pendientes en una sección dedicada.                                          |
| 4      | Como usuario, quiero tener la opción de aceptar o rechazar solicitudes de conexión con un solo clic.                                       |
| 5      | Como usuario, quiero poder eliminar conexiones existentes desde una sección de gestión de contactos.                                         |
| 6      | Como usuario, quiero ver un feed de noticias con las actualizaciones recientes de mis contactos.                                            |
| 7      | Como usuario, quiero enviar mensajes directos a mis conexiones utilizando una interfaz de mensajería en la plataforma.                       |
| 8      | Como usuario, quiero solicitar recomendaciones a mis conexiones proporcionando detalles específicos.                                          |
| 9      | Como usuario, quiero ver todas las recomendaciones que he recibido en una sección de mi perfil.                                             |
| 10     | Como usuario, quiero utilizar una función de búsqueda para encontrar usuarios específicos en la plataforma.                                   |
| 11     | Como representante de una empresa, quiero poder gestionar las conexiones establecidas con candidatos y colaboradores.                         |
| 12     | Como representante de una empresa, quiero poder publicar actualizaciones que se reflejen en el feed de noticias de las conexiones.            |

---

### 4. Gestión de Perfil y Publicaciones

| **ID** | **Historia de Usuario**                                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | Como usuario, quiero crear y publicar actualizaciones de estado desde mi perfil.                                                           |
| 2      | Como usuario, quiero poder crear y publicar artículos más largos desde una sección específica en mi perfil.                                  |
| 3      | Como usuario, quiero poder adjuntar y compartir fotos en mis publicaciones.                                                                |
| 4      | Como usuario, quiero poder adjuntar y compartir videos en mis publicaciones.                                                                |
| 5      | Como usuario, quiero poder adjuntar y compartir documentos en mis publicaciones.                                                            |
| 6      | Como usuario, quiero que otros usuarios puedan darle "me gusta" a mis publicaciones.                                                        |
| 7      | Como usuario, quiero que otros usuarios puedan comentar en mis publicaciones.                                                                |
| 8      | Como usuario, quiero poder editar mis publicaciones después de haberlas compartido.                                                        |
| 9      | Como usuario, quiero poder eliminar mis publicaciones en cualquier momento.                                                                |

---
### 5. Búsqueda y Exploración de Perfiles

| **ID** | **Historia de Usuario** | **Como** | **Quiero** | **Para** |
|--------|-------------------------|----------|------------|----------|
| 1      | Búsqueda de Perfiles    | usuario   | buscar perfiles de otros profesionales | encontrar personas relevantes para mi red de contactos o colaboraciones |
| 2      | Búsqueda de Empresas     | usuario   | buscar empresas por nombre o sector | identificar organizaciones de interés o con las que desee establecer contacto |
| 3      | Búsqueda de Ofertas de Empleo | usuario   | buscar ofertas de empleo utilizando palabras clave o filtros | mostrar oportunidades laborales que se alineen con mis habilidades y experiencia |
| 4      | Filtrar Búsqueda por Ubicación | usuario   | filtrar resultados de búsqueda por ubicación geográfica | encontrar perfiles o ofertas de empleo en una región específica |
| 5      | Filtrar Búsqueda por Industria | usuario   | filtrar resultados de búsqueda por industria o sector | descubrir oportunidades o profesionales en mi campo de interés |
| 6      | Filtrar Búsqueda por Nivel de Experiencia | usuario   | filtrar resultados de búsqueda por nivel de experiencia | enfocarme en perfiles o empleos que correspondan a mi nivel actual |
| 7      | Ver Nombre y Cargo en Resultados de Búsqueda | usuario   | ver el nombre y el cargo actual de una persona | evaluar rápidamente si el perfil es relevante |
| 8      | Ver Nombre de Empresa y Ubicación en Resultados | usuario   | ver el nombre de la empresa y su ubicación en los resultados | facilitar la identificación de organizaciones de interés |
| 9      | Ver Título y Resumen de Ofertas de Empleo | usuario   | ver el título del puesto y un resumen de las responsabilidades | determinar si vale la pena revisar la oferta en más detalle |
| 10     | Guardar Búsquedas Realizadas | usuario   | guardar las búsquedas que realizo frecuentemente | acceder a ellas rápidamente sin volver a ingresar filtros |
| 11     | Guardar Perfiles Favoritos | usuario   | guardar perfiles de personas que me interesen | volver a revisarlos más tarde |
| 12     | Guardar Ofertas de Empleo Favoritas | usuario   | guardar ofertas de empleo que me interesen | volver a aplicar o revisarlas cuando sea más conveniente |
| 13     | Búsqueda de Empresas     | usuario   | buscar empresas por nombre, ubicación, sector, y tamaño | conocer posibles empleadores y explorar nuevas oportunidades laborales |
| 14     | Filtro Avanzado en la Búsqueda de Empresas | usuario   | filtrar resultados de búsqueda de empresas | encontrar empresas que coincidan con mis intereses y perfil profesional |

### 6. Ofertas de Empleo

| **ID** | **Historia de Usuario** | **Como** | **Quiero** | **Para** |
|--------|-------------------------|----------|------------|----------|
| 1      | Publicar Ofertas de Empleo | empresa   | crear y publicar nuevas ofertas de empleo | registrar y mostrar estas ofertas a los usuarios interesados |
| 2      | Establecer Requisitos de la Oferta de Empleo | empresa   | definir requisitos específicos en las ofertas de empleo | permitir a los postulantes aplicar solo si cumplen con los criterios |
| 3      | Definir Fecha de Cierre para la Oferta de Empleo | empresa   | establecer una fecha límite para la recepción de postulaciones | retirar automáticamente la oferta cuando se alcance el plazo |
| 4      | Postularse a Ofertas de Empleo | usuario   | postularme a las ofertas de empleo | registrar mi postulación y enviarla a la empresa correspondiente |
| 5      | Adjuntar Documentos a la Postulación | usuario   | adjuntar mi currículum y otros documentos relevantes | enviar toda la información necesaria a la empresa |
| 6      | Guardar Ofertas de Empleo para Postularse Más Tarde | usuario   | guardar ofertas de empleo en una lista | mantener accesibles las ofertas seleccionadas desde mi perfil |
| 7      | Ver el Estado de Mis Postulaciones | usuario   | ver el estado de mis postulaciones | tener actualizaciones automáticas del estado de cada postulación |
| 8      | Recibir Notificaciones de Actualización en Mis Postulaciones | usuario   | recibir notificaciones cuando el estado de mi postulación cambie | informarme automáticamente de cambios |
| 9      | Revisar Aplicaciones Recibidas | empresa   | revisar todas las aplicaciones recibidas | organizar y mostrar todas las postulaciones en un único lugar |
| 10     | Filtrar Candidatos por Requisitos | empresa   | filtrar a los candidatos según criterios | mostrar solo a los candidatos que cumplen con los requisitos |
| 11     | Contactar Candidatos Seleccionados | empresa   | contactar a los candidatos seleccionados | enviar mensajes o invitaciones a entrevistas |

### 7. Mensajería y Notificaciones

| **ID** | **Historia de Usuario** | **Como** | **Quiero** | **Para** |
|--------|-------------------------|----------|------------|----------|
| 1      | Enviar Mensajes Internos | usuario   | enviar mensajes internos a otros usuarios | gestionar la comunicación de manera segura y privada |
| 2      | Recibir Mensajes Internos | usuario   | recibir mensajes internos de otros usuarios | mostrar los mensajes en mi bandeja de entrada en tiempo real |
| 3      | Enviar Mensajes a Grupos de Usuarios | usuario   | enviar mensajes a varios usuarios al mismo tiempo | tener la funcionalidad de mensajería grupal disponible |
| 4      | Recibir Notificaciones en Tiempo Real | usuario   | recibir notificaciones en tiempo real | alertar automáticamente de novedades en mi perfil |
| 5      | Gestionar el Tipo de Notificaciones | usuario   | gestionar el tipo de notificaciones que recibo | recibir alertas relevantes según mis preferencias |
| 6      | Gestionar la Frecuencia de las Notificaciones | usuario   | ajustar la frecuencia de las notificaciones | limitar la cantidad de alertas según mis intervalos elegidos |
| 7      | Ver Historial de Mensajes | usuario   | ver un historial completo de todos los mensajes | acceder a conversaciones anteriores cuando lo necesite |
| 8      | Ver Historial de Notificaciones | usuario   | ver un historial de las notificaciones anteriores | revisar actividades relevantes en mi perfil en cualquier momento |
| 9      | Eliminar Mensajes y Notificaciones del Historial | usuario   | eliminar mensajes y notificaciones antiguos | mantener mi bandeja de entrada y alertas organizadas |
| 10     | Mensajería Directa entre Empresa y Usuario | empresa   | enviar mensajes directos a usuarios conectados | programar entrevistas o coordinar detalles del proceso de selección |
| 11     | Notificaciones Personalizadas para Empresas | empresa   | recibir notificaciones cuando un candidato cumpla con los requisitos | evaluar su perfil y contactarlo oportunamente |

### 8. Privacidad y Configuración de la Cuenta

| **ID** | **Historia de Usuario** | **Como** | **Quiero** | **Para** |
|--------|-------------------------|----------|------------|----------|
| 1      | Ajustar Privacidad del Perfil | usuario   | ajustar la privacidad de mi perfil | controlar quién puede ver mi información y publicaciones |
| 2      | Seleccionar Visibilidad del Perfil | usuario   | seleccionar quién puede ver mi perfil | restringir la visibilidad de mi información personal |
| 3      | Configurar Privacidad de Publicaciones | usuario   | ajustar la privacidad de mis publicaciones | permitir que solo las personas que elija puedan ver mis actualizaciones |
| 4      | Ajustar Privacidad de Publicaciones Antiguas | usuario   | configurar opciones específicas para la visibilidad de mis publicaciones antiguas | hacerlas privadas o visibles solo para ciertos usuarios |
| 5      | Gestionar Configuración de la Cuenta | usuario   | gestionar la configuración de mi cuenta | personalizar la experiencia en la plataforma |
| 6      | Acceder a Configuración de Privacidad | usuario   | acceder a la configuración de privacidad | facilitar la modificación de quién puede ver mi información |
| 7      | Configurar Opciones de Notificación | usuario   | gestionar las opciones de notificación | ajustar la frecuencia y el tipo de alertas que recibo |
| 8      | Ajustar Visibilidad Predeterminada de Publicaciones | usuario   | configurar la visibilidad de mis publicaciones de manera predeterminada | aplicar configuraciones a todas mis nuevas actualizaciones |
| 9      | Gestionar Visibilidad de Datos Personales | usuario   | gestionar la visibilidad de mis datos personales | limitar el acceso a esta información a solo personas autorizadas |
| 10     | Recibir Notificación sobre Cambios en la Privacidad | usuario   | recibir una notificación cuando mi configuración de privacidad cambie | estar informado sobre cualquier ajuste que afecte la visibilidad de mi perfil |
| 11     | Notificación por Correo Electrónico sobre Cambios en Privacidad | usuario   | recibir una notificación por correo electrónico cuando se realicen cambios en la configuración de privacidad | mantenerme informado sobre ajustes recientes |
| 12     | Notificación en la Plataforma sobre Cambios en Publicaciones | usuario   | recibir una notificación en la plataforma cuando se cambie la visibilidad de mis publicaciones | revisar y ajustar

### Esenarios de calidad

### 1. Escenario de Seguridad

| **Descripción**                                | **Criterios de Aceptación**                                        |
|------------------------------------------------|---------------------------------------------------------------------|
| Proteger la información sensible del usuario.  | - Inicio de sesión en menos de **500 ms**.                         |
|                                                | - Contraseñas cifradas sin añadir más de **200 ms** al proceso de autenticación. |
|                                                | - Conexiones protegidas por HTTPS sin aumentar el tiempo de carga en más de **100 ms**. |


### 2. Escenario de Escalabilidad

| **Descripción**                                | **Criterios de Aceptación**                                        |
|------------------------------------------------|---------------------------------------------------------------------|
| Asegurar que la aplicación maneje más usuarios sin ralentizarse. | - Manejar **100 usuarios** simultáneos con tiempo de respuesta ≤ **2 segundos**. |
|                                                | - Con **200 usuarios**, tiempo de respuesta ≤ **3 segundos**.      |
|                                                | - Uso de CPU o memoria ≤ **70%** durante uso regular.              |


### 3. Escenario de Rendimiento

| **Descripción**                                | **Criterios de Aceptación**                                        |
|------------------------------------------------|---------------------------------------------------------------------|
| Evaluar la rapidez de respuesta del sistema bajo diferentes condiciones. | - Carga de la página principal en menos de **5 segundos** con < **100 usuarios**. |
|                                                | - Búsquedas de datos devuelven resultados en menos de **2 segundos**. |
|                                                | - Bajo carga de **500 usuarios**, tiempo de respuesta promedio ≤ **6 segundos**. |


### 4. Escenario de Disponibilidad

| **Descripción**                                | **Criterios de Aceptación**                                        |
|------------------------------------------------|---------------------------------------------------------------------|
| Garantizar que la plataforma esté disponible la mayor parte del tiempo y minimizar el tiempo de inactividad. | - Copias de seguridad con impacto mínimo y sin demoras > **10 segundos**. |
|                                                | - Recuperación del sistema en menos de **30 minutos**.             |
|                                                | - Tiempo de actividad mensual del **99.5%** o superior.            |


### 5. Escenario de Mantenibilidad

| **Descripción**                                | **Criterios de Aceptación**                                        |
|------------------------------------------------|---------------------------------------------------------------------|
| Facilitar el mantenimiento y la evolución del sistema mediante un código claro y bien documentado. | - Pruebas unitarias en menos de **15 minutos** y cobertura del **70%** del código. |
|                                                | - Actualizaciones aplicadas en menos de **5 minutos**.             |
|                                                | - Cambios en el código desplegados en menos de **4 horas**.       |


### 6. Escenario de Usabilidad

| **Descripción**                                | **Criterios de Aceptación**                                        |
|------------------------------------------------|---------------------------------------------------------------------|
| Hacer que la interfaz de usuario sea intuitiva y fácil de usar. | - Respuesta de acciones básicas en la interfaz en menos de **500 ms**. |
|                                                | - Tutoriales claros que permiten completar tareas en menos de **10 minutos**. |
|                                                | - Retroalimentación visible en menos de **1.5 segundos** al interactuar con la interfaz. |


### Link Miro
https://miro.com/welcomeonboard/OUthS3pHNVl4M1hnUEsyallWbzRzZVJjc3JFc1BSTXEyckFkTGo1TkEzZ0FsWXNEbEFmaDVtcWM0UE9Zckt4WXwzNDU4NzY0NTk5OTQzOTkxNjk0fDI=?share_link_id=217920553360 

### Diagrama de clases
![Imagen de WhatsApp 2024-10-16 a las 11 57 13_603c7d32](https://github.com/user-attachments/assets/b49c5327-8c58-4f95-9dbb-78a0e412a9b9)

### Diagrama de contexto
https://miro.com/app/board/uXjVLdtfMSg=/?share_link_id=702861784863

### Diagrama de componentes
https://miro.com/welcomeonboard/dkpLTVJ4UHA2ZXFvdHNIb3VQcHlkdm9udU1KRHRUZXE5b285emdFaGNjbFFPTU1sWGg2R2x2djg4eHpVd1BBWXwzNDU4NzY0NTk5Njc2OTAxMDkzfDI=?share_link_id=137156145894




