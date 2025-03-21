# **1. Seguridad**
## **RNF-001:** El acceso a los datos personales debe estar restringido mediante roles y permisos adecuados.

## **RNF-002:** Las contraseñas deben cumplir con estándares de seguridad, incluyendo longitud mínima, caracteres especiales y mayúsculas/minúsculas.

# **2. Rendimiento y Escalabilidad**
## **RNF-003:** El tiempo de respuesta de las operaciones críticas (inicio de sesión, creación de solicitudes/reclamos) no debe superar los 3 segundos en condiciones normales de carga.

## **RNF-004:** El sistema debe ser capaz de manejar al menos 100 usuarios concurrentes sin degradación del rendimiento.

# **3. Disponibilidad y Fiabilidad**
## **RNF-005:** El sistema debe garantizar una disponibilidad del 100%, salvo en periodos de mantenimiento programado.

## **RNF-006: **Las solicitudes y reclamos deben guardarse en un estado de persistencia para guardar datos y recuperarlos incluso después de que la aplicación se cierre o el sistema se reinicie.

# **4. Usabilidad**
## **RNF-007:** Los usuarios deben recibir notificaciones en tiempo real sobre cambios en sus solicitudes o reclamos.

## **RNF-008:** La aplicación debe proporcionar una interfaz gráfica simple y fácil de usar, con menús y botones claramente etiquetados para que un usuario sin experiencia previa pueda navegar sin necesidad de entrenamiento.


# **5. Compatibilidad**
## **RNF-008:** El sistema debe ser compatible con los navegadores más usados: Google Chrome, Mozilla Firefox, Microsoft Edge y Safari.

## **RNF-009:** Los archivos adjuntos deben aceptar formatos estándar como PDF, JPG, PNG y DOCX, con un tamaño máximo de 10MB por archivo

# **6. Mantenimiento y Actualización**
## **RNF-010:** Se debe implementar registro de logs de todas las operaciones críticas (inicio de sesión, eliminación de cuenta, adjuntar documentos, etc.)