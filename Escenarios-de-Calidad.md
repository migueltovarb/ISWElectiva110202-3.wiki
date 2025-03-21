# **1. Seguridad**

**EC-001:** El acceso a los datos personales debe estar restringido mediante roles y permisos adecuados

Escenario:

• Fuente: Un usuario no autorizado 

• Estímulo: Intento de acceso a datos restringidos dentro de la aplicación.

• Artefacto: Módulo de autenticación y autorización.

• Entorno: Aplicación en ejecución en un entorno normal de uso.

• Respuesta: Se deniega el acceso y se registra el intento en los logs de seguridad.

• Medida de respuesta: El intento de acceso no autorizado debe ser bloqueado en menos de 1 segundo y registrado en los logs de eventos del sistema.

**EC -002:** Las contraseñas deben cumplir con estándares de seguridad

Escenario:

• Fuente: Un usuario creando o cambiando su contraseña.

• Estímulo: Ingreso de una contraseña no segura.

• Artefacto: Módulo de autenticación.

• Entorno: Durante el proceso de registro o cambio de contraseña.

• Respuesta: Se muestra un mensaje de error indicando los requisitos de seguridad que no se cumplen.

• Medida de respuesta: La contraseña debe ser validada y los errores deben mostrarse en menos de 1 segundo.

# **2. Rendimiento y Escalabilidad**

**EC -003:** El tiempo de respuesta de operaciones críticas no debe superar los 3 segundos

Escenario:

• Fuente: Un usuario autenticado.

• Estímulo: El usuario realiza una operación crítica (inicio de sesión, creación de solicitudes o reclamos).

• Artefacto: Servidor de la aplicación y base de datos.

• Entorno: Carga normal de usuarios.

• Respuesta: La operación se ejecuta y se muestra el resultado.

• Medida de respuesta: El tiempo total de respuesta no debe superar los 3 

**EC -004**: El sistema debe manejar al menos 100 usuarios concurrentes sin degradación del rendimiento

Escenario:

• Fuente: Múltiples usuarios concurrentes.

• Estímulo: 100 usuarios inician sesión y realizan solicitudes simultáneamente.

• Artefacto: Servidor y base de datos.

• Entorno: Condiciones de carga máxima simulada.

• Respuesta: La aplicación sigue funcionando sin degradación notable.

• Medida de respuesta: El tiempo de respuesta de operaciones críticas sigue siendo menor a 3 segundos.

# **3. Disponibilidad y Fiabilidad**

**EC -005:** El sistema debe garantizar disponibilidad del 100% salvo en mantenimiento programado

Escenario:

• Fuente: Un usuario accediendo a la aplicación.

• Estímulo: Intento de acceso al sistema fuera del periodo de mantenimiento.

• Artefacto: Infraestructura del sistema 

• Entorno: Condiciones normales de operación.

• Respuesta: El usuario accede correctamente sin errores.

• Medida de respuesta: No se reportan tiempos de inactividad no programados 

**EC -006:** Las solicitudes y reclamos deben persistir después de un reinicio

Escenario:

• Fuente: Un usuario autenticado.

• Estímulo: Reinicio del servidor mientras hay solicitudes o reclamos en la base de datos.

• Artefacto: Sistema de almacenamiento de datos.

• Entorno: Después de un reinicio del sistema.

• Respuesta: Los datos de solicitudes y reclamos siguen estando accesibles para el usuario.

• Medida de respuesta: No debe haber pérdida de datos y los datos deben de recuperarse

# **4. Usabilidad**

**EC-007**: Notificaciones en tiempo real sobre cambios en solicitudes o reclamos

Escenario:

• Fuente: Un usuario autenticado.

• Estímulo: Cambio en el estado de una solicitud/reclamo.

• Artefacto: Sistema de notificaciones en tiempo real.

• Entorno: Aplicación en ejecución con conexión estable.

• Respuesta: Se envía una notificación en la interfaz.

• Medida de respuesta: La notificación debe ser enviada en menos de 2 segundos después del cambio de estado.

**EC -008:** Interfaz gráfica simple y fácil de usar

Escenario:

• Fuente: Un usuario nuevo sin experiencia previa en la aplicación.

• Estímulo: El usuario intenta realizar una acción básica como crear una solicitud.

• Artefacto: Interfaz de usuario.

• Entorno: Uso normal de la aplicación en dispositivos estándar.

• Respuesta: El usuario puede completar la tarea sin necesidad de instrucciones adicionales.

• Medida de respuesta: Los usuarios nuevos pueden realizar la acción sin asistencia 

# **5. Compatibilidad**

**EC -009**: Compatibilidad con navegadores más usados

Escenario:

• Fuente: Un usuario accediendo desde diferentes navegadores (Chrome, Firefox, Edge, Safari).

• Estímulo: Intento de cargar la aplicación en un navegador soportado.

• Artefacto: Aplicación web y su compatibilidad con navegadores.

• Entorno: Diferentes dispositivos y versiones de navegadores.

• Respuesta: La aplicación se muestra y funciona correctamente sin errores visuales o de funcionalidad.

• Medida de respuesta: La aplicación debe pasar pruebas de compatibilidad en la mayoría de casos posibles

**EC -010**: Aceptación de archivos adjuntos en formatos estándar

Escenario:

• Fuente: Un usuario intentando adjuntar un archivo a una solicitud.

• Estímulo: Subida de un archivo en formato PDF, JPG, PNG o DOCX.

• Artefacto: Módulo de gestión de archivos adjuntos.

• Entorno: Aplicación en ejecución con una conexión de internet estable.

• Respuesta: El archivo es validado y almacenado sin errores.

• Medida de respuesta: La carga de archivos debe completarse en menos de 5 segundos en el 95% de los casos.

6. Mantenimiento y Actualización

**EC -011**: Registro de logs de operaciones críticas

Escenario:

• Fuente: Un usuario autenticado realizando una operación crítica (inicio de sesión, eliminación de cuenta, adjuntar documentos).

• Estímulo: Ejecución de una operación crítica en la aplicación.

• Artefacto: Módulo de gestión de logs.

• Entorno: Aplicación en ejecución en condiciones normales.

• Respuesta: Se genera un registro en los logs con la información relevante (usuario, acción, fecha y hora).

• Medida de respuesta: El log debe registrarse en menos de 1 segundo después de la acción y debe poder ser consultado cuando sea necesario.



