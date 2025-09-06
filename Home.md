# pp1-devsoft2-LuisMiguelLassoMesa wiki!

## Requerimientos Funcionales (RF)

1. **RF1 – Registro y autenticación de usuarios**  
   El sistema debe permitir que los usuarios se registren mediante correo electrónico o número de teléfono, y que accedan de forma segura mediante autenticación con usuario/contraseña y MFA

2. **RF2 – Gestión de dispositivos IoT**  
   El sistema debe permitir la vinculación, configuración y administración de dispositivos de monitoreo (sensores de apertura, humo, CO₂, temperatura, signos vitales y botones de pánico).  

3. **RF3 – Definición de reglas personalizadas de monitoreo**  
   Los usuarios deben poder definir reglas de monitoreo, como activar alertas cuando se abre una ventana o cuando la temperatura supere cierto umbral. Estas reglas deben aplicarse en **≤ 5 segundos** desde su creación.  

4. **RF4 – Monitoreo en tiempo real**  
   El sistema debe mostrar en la aplicación móvil y web el estado en tiempo real de cada ubicación, incluyendo aperturas de puertas/ventanas, condiciones ambientales y signos vitales.  

5. **RF5 – Notificaciones y alertas automáticas**  
   Ante la detección de un evento crítico, el sistema debe enviar notificaciones inmediatas por SMS, correo electrónico, notificaciones push y llamadas automáticas al propietario, familiares y autoridades.  

6. **RF6 – Botón de pánico**  
   Los usuarios deben contar con un botón de pánico físico y digital (en la app móvil) que, al activarse, genere una alarma inmediata hacia la central y servicios de emergencia.  

7. **RF7 – Generación de reportes**  
   El sistema debe permitir la generación de reportes históricos sobre eventos, reglas aplicadas, alertas y métricas de monitoreo. Cada reporte debe generarse en **≤ 3 segundos**.  

8. **RF8 – Visualización geográfica de ubicaciones**  
   Los operadores de la central deben poder visualizar las ubicaciones monitoreadas en un mapa digital y recibir actualizaciones en **≤ 2 segundos**.  

9. **RF9 – Administración de cuentas y perfiles**  
   El sistema debe contar con diferentes perfiles (usuario final, operador, administrador) y permitir la gestión de permisos y accesos diferenciados.  

10. **RF10 – Escalabilidad de clientes**  
   El sistema debe soportar el crecimiento proyectado de clientes (de 2,500 a 30,000 en 12 meses), garantizando la continuidad del servicio sin degradación del rendimiento.  

---

## Requerimientos No Funcionales (RNF)

1. **RNF1 – Rendimiento de procesamiento**  
   Cada señal de monitoreo recibida por la central debe ser procesada en **≤ 2 segundos**.  

2. **RNF2 – Disponibilidad del sistema**  
   La central de monitoreo debe estar disponible con un SLA de **99.95%**, funcionando en un esquema **7x24x365**.  

3. **RNF3 – Escalabilidad**  
   El sistema debe poder procesar al menos **10,000 señales por minuto** en condiciones normales, con capacidad de manejar **hasta 50,000 señales por minuto** en casos excepcionales.  

4. **RNF4 – Seguridad y confidencialidad**  
   Todos los datos de usuarios (personales, reglas, alarmas y dispositivos) deben estar cifrados en tránsito y en reposo, evitando accesos no autorizados y ataques de suplantación.  

5. **RNF5 – Usabilidad**  
   La aplicación móvil y web deben ser intuitivas, accesibles en Android, iOS y navegadores modernos, con tiempos de respuesta de interfaz ≤ 2 segundos.  

6. **RNF6 – Confiabilidad**  
   El sistema debe garantizar la entrega de notificaciones y alarmas con una tasa de éxito ≥ 99%.  

7. **RNF7 – Escenarios de recuperación**  
   En caso de falla del sistema central, el servicio debe contar con mecanismos de recuperación automática en **≤ 5 minutos**.  

8. **RNF8 – Tiempos de consulta**  
   Las consultas a eventos históricos de los últimos 30 días deben responder en **≤ 2 segundos**.  

9. **RNF9 – Interoperabilidad**  
   El sistema debe ser capaz de integrarse con dispositivos IoT de diferentes fabricantes bajo estándares abiertos de comunicación (ej. MQTT, HTTPs, WebSockets).  

10. **RNF10 – Privacidad y cumplimiento legal**  
   El sistema debe cumplir con normativas de protección de datos (ej. GDPR, leyes locales de habeas data) en cada país donde opere.
