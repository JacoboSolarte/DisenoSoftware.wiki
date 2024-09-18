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

