# Seguridad
Escenario:

• Fuente: Un atacante externo.

• Estímulo: Intenta acceder sin autorización a información confidencial.

• Artefacto: Sistema de autenticación y autorización.

• Entorno: El sistema está en producción con usuarios legítimos activos.

• Respuesta: Se detecta el intento y se bloquea el acceso.

• Medida de respuesta: Intento registrado en los logs, cuenta bloqueada después de 3 intentos fallidos, notificación enviada al administrador.



# Rendimiento
Escenario:

• Fuente: Un usuario legítimo.

• Estímulo: Envía una solicitud para consultar un reporte.

• Artefacto: Servicio de generación de reportes.

• Entorno: El sistema está en uso con 1000 usuarios simultáneos.

• Respuesta: El sistema procesa la solicitud y entrega el reporte.

• Medida de respuesta: El reporte se entrega en menos de 2 segundos.



# Escalabilidad
Escenario:

• Fuente: Crecimiento en la cantidad de usuarios.

• Estímulo: El número de usuarios simultáneos aumenta de 1000 a 10000.

• Artefacto: Servidores de aplicación y base de datos.

• Entorno: Sistema en producción.

• Respuesta: Se agregan instancias adicionales automáticamente.

• Medida de respuesta: No hay degradación del tiempo de respuesta (>95% de las solicitudes responden en menos de 2s).



# Disponibilidad
Escenario:

• Fuente: Un fallo en un servidor.

• Estímulo: Un nodo de la aplicación deja de responder.

• Artefacto: Sistema de balanceo de carga.

• Entorno: Producción con usuarios activos.

• Respuesta: El tráfico se redirige a otro nodo automáticamente.

• Medida de respuesta: La interrupción es menor a 1 segundo.



# Usabilidad
Escenario:

• Fuente: Un usuario nuevo.

• Estímulo: Intenta realizar una tarea sin capacitación previa.

• Artefacto: Interfaz de usuario.

• Entorno: Primera vez que usa la aplicación.

• Respuesta: Completa la tarea con éxito.

• Medida de respuesta: El usuario logra la tarea en menos de 3 minutos sin ayuda externa.



# Compatibilidad
Escenario:

• Fuente: Un usuario con un navegador desactualizado.

• Estímulo: Accede a la aplicación con Internet Explorer 11.

• Artefacto: Aplicación web.

• Entorno: Sistema en producción.

• Respuesta: La aplicación se adapta o muestra un mensaje de actualización.

• Medida de respuesta: 100% de las funciones críticas son accesibles o se sugiere una alternativa.



# Mantenibilidad
Escenario:

• Fuente: Un desarrollador del equipo.

• Estímulo: Realiza un cambio en el código.

• Artefacto: Código fuente del backend.

• Entorno: Entorno de desarrollo.

• Respuesta: El cambio se implementa sin afectar otras partes del sistema.

• Medida de respuesta: Menos de 2 horas de esfuerzo y menos de 3 pruebas fallidas.



# Auditoría y Registro
Escenario:

• Fuente: Un auditor interno.

• Estímulo: Revisa los registros de acceso de usuarios.

• Artefacto: Sistema de logs.

• Entorno: Periodo de revisión de seguridad.

• Respuesta: Los registros están disponibles, organizados y protegidos.

• Medida de respuesta: Acceso a los últimos 12 meses de logs en menos de 5 segundos.



# Accesibilidad
Escenario:

• Fuente: Un usuario con discapacidad visual.

• Estímulo: Usa un lector de pantalla para navegar.

• Artefacto: Interfaz de usuario.

• Entorno: Navegador web con lector de pantalla activado.

• Respuesta: La aplicación se adapta correctamente.

• Medida de respuesta: Todas las funciones críticas son accesibles mediante comandos de voz o teclado.



# Localización e Internacionalización
Escenario:

• Fuente: Un usuario en Japón.

• Estímulo: Intenta cambiar el idioma de la aplicación a japonés.

• Artefacto: Interfaz de usuario y sistema de localización.

• Entorno: Aplicación web en producción.

• Respuesta: La interfaz cambia al japonés sin reiniciar la sesión.

• Medida de respuesta: 100% de los textos se traducen correctamente en menos de 1 segundo.



# Portabilidad
Escenario:

• Fuente: Un equipo de TI.

• Estímulo: Desean migrar la aplicación de AWS a Azure.

• Artefacto: Infraestructura en la nube.

• Entorno: Periodo de prueba antes de la migración.

• Respuesta: La aplicación se despliega sin cambios en el código.

• Medida de respuesta: Migración completada en menos de 2 días sin interrupciones.



# Legalidad y Cumplimiento
Escenario:

• Fuente: Un regulador financiero.

• Estímulo: Solicita una auditoría de privacidad conforme a GDPR.

• Artefacto: Módulo de gestión de datos personales.

• Entorno: Inspección regulatoria.

• Respuesta: Se generan y presentan los reportes de cumplimiento.

• Medida de respuesta: 100% de los datos personales rastreables y eliminables en menos de 24 horas.



# Confiabilidad
Escenario:

• Fuente: Un usuario.

• Estímulo: Envía una solicitud de compra.

• Artefacto: Módulo de procesamiento de pedidos.

• Entorno: Carga normal de usuarios.

• Respuesta: La orden se procesa sin fallos.

• Medida de respuesta: 99.99% de transacciones completadas sin errores en un mes.



# Eficiencia Energética
Escenario:

• Fuente: Un administrador de servidores.

• Estímulo: Analiza el consumo energético del sistema.

• Artefacto: Infraestructura de servidores.

• Entorno: Horas de baja demanda.

• Respuesta: El sistema reduce el uso de recursos automáticamente.

• Medida de respuesta: Disminución del 30% en consumo energético en periodos de inactividad.



# Extensibilidad
Escenario:

• Fuente: Un desarrollador.

• Estímulo: Agrega una nueva funcionalidad al sistema.

• Artefacto: Código del backend.

• Entorno: Entorno de desarrollo.

• Respuesta: La nueva funcionalidad se integra sin afectar el sistema existente.

• Medida de respuesta: Implementación en menos de 5 días y sin más de 5 pruebas fallidas.



# Interoperabilidad
Escenario:

• Fuente: Un cliente corporativo.

• Estímulo: Desea conectar su ERP con la aplicación.

• Artefacto: API del sistema.

• Entorno: Entorno de producción.

• Respuesta: El ERP se integra exitosamente a través de la API.

• Medida de respuesta: 100% de las funciones clave disponibles en la API REST.



# Experiencia del Usuario (UX)
Escenario:

• Fuente: Un usuario nuevo.

• Estímulo: Realiza su primera compra en la aplicación.

• Artefacto: Interfaz de usuario.

• Entorno: Aplicación móvil en producción.

• Respuesta: Completa la compra sin errores ni confusión.

• Medida de respuesta: Más del 90% de los usuarios nuevos completan el proceso en menos de 3 minutos.



# Tiempo de Recuperación Ante Fallos
Escenario:

• Fuente: El sistema de monitoreo.

• Estímulo: Detecta un fallo en la base de datos.

• Artefacto: Módulo de recuperación de desastres.

• Entorno: Producción con usuarios activos.

• Respuesta: Se activa un respaldo y el sistema vuelve a funcionar.

• Medida de respuesta: Recuperación completada en menos de 5 minutos sin pérdida de datos.