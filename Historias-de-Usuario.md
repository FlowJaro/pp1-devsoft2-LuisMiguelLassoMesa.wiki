##  Historias de Usuario 

### HU1 – Alertas por apertura de ventanas
**Como** usuario residente,  
**quiero** recibir una alerta inmediata cuando una ventana o puerta se abra sin autorización,  
**para** proteger mi hogar contra intrusos.  

**Criterios de aceptación:**
- El sistema debe detectar aperturas en ≤ 2 segundos.  
- El sistema debe enviar notificación push y SMS al usuario registrado.  
- El evento debe quedar registrado en el historial.  

---

### HU2 – Monitoreo de condiciones ambientales
**Como** usuario,  
**quiero** monitorear la temperatura y humedad de mi oficina,  
**para** mantener un ambiente saludable y seguro.  

**Criterios de aceptación:**
- Los valores de temperatura y humedad deben actualizarse en tiempo real (< 2 seg).  
- La app debe mostrar el rango recomendado y alertar si se excede.  

---

### HU3 – Botón de pánico
**Como** usuario,  
**quiero** activar un botón de pánico físico o digital,  
**para** pedir ayuda inmediata en caso de emergencia.  

**Criterios de aceptación:**
- La activación debe enviar notificación en ≤ 1 segundo.  
- La central de monitoreo debe recibir el evento de forma prioritaria.  
- Deben notificarse familiares y autoridades configuradas.  

---

### HU4 – Definir reglas personalizadas
**Como** usuario avanzado,  
**quiero** configurar reglas personalizadas de monitoreo (ej. “si temperatura > 35°C, generar alerta”),  
**para** adaptar el sistema a mis necesidades.  

**Criterios de aceptación:**
- El usuario debe poder crear, editar y eliminar reglas.  
- Una regla nueva debe aplicarse en ≤ 5 segundos.  
- El sistema debe permitir múltiples reglas simultáneas.  


---

### HU5 – Visualización geográfica
**Como** operador de la central,  
**quiero** visualizar las ubicaciones de los clientes en un mapa digital,  
**para** responder rápidamente ante incidentes.  

**Criterios de aceptación:**
- El mapa debe actualizarse en ≤ 2 segundos tras un evento.  
- Cada ubicación debe mostrar estado (normal, alerta, emergencia).  
- Debe poder filtrarse por tipo de evento.  


---

### HU6 – Consultar historial de eventos
**Como** usuario,  
**quiero** consultar los eventos de monitoreo de las últimas 24 horas,  
**para** analizar incidentes y tomar decisiones.  

**Criterios de aceptación:**
- El sistema debe permitir filtrar por fecha, tipo de evento y ubicación.  
- La consulta debe ejecutarse en ≤ 2 segundos.  


---

### HU7 – Acceso móvil y web
**Como** usuario,  
**quiero** acceder a la aplicación desde mi celular y navegador,  
**para** poder monitorear mi hogar desde cualquier lugar.  

**Criterios de aceptación:**
- La aplicación debe estar disponible en Android, iOS y navegadores modernos.  
- Los tiempos de carga no deben superar los 3 segundos.  

---

### HU8 – Privacidad de datos
**Como** administrador,  
**quiero** que la información personal y de monitoreo esté protegida,  
**para** evitar accesos no autorizados o robo de datos.  

**Criterios de aceptación:**
- Toda comunicación debe estar cifrada con TLS 1.3.  
- Las contraseñas deben almacenarse con hash seguro (ej. bcrypt).  

---

### HU9 – Reportes rápidos
**Como** usuario,  
**quiero** generar reportes rápidos de mi monitoreo,  
**para** tomar decisiones y compartirlos con terceros.  

**Criterios de aceptación:**
- El reporte debe generarse en ≤ 3 segundos.  
- El reporte debe exportarse en PDF y Excel.  

---

### HU10 – Alta disponibilidad
**Como** usuario,  
**quiero** que el sistema esté disponible todo el tiempo,  
**para** confiar en el servicio de monitoreo.  
