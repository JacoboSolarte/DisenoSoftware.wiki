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
