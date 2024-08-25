Los requisitos de calidad se definen como historias de arquitectura con el formato:

**Como** \<Fuente>  
**cuando** \<Estimulo>  
**dado que** \<Ambiente>,  
**quiero** \<Respuesta>  
**para** \<Beneficio>.  
**Esto debe suceder** \<Medida de la respuesta>.

# Dentro del alcance del proyecto final

## Latencia
### [PF-17: Acceso a la factura](https://miso-master.atlassian.net/browse/PF-17)
**Como** administrador del cliente,  
**cuando** solicito acceso a mi factura  
**dado que** el sistema opera normalmente,  
**quiero** ver el detalle de mi factura  
**para** tener una visión clara de mis gastos.  
**Esto debe suceder** en menos de 2 segundos.

## Disponibilidad
### [PF-20: Registro de un incidente](https://miso-master.atlassian.net/browse/PF-20)
**Como** componente RegistroAPI  
**cuando** se produce un error al registrar un incidente  
**dado que** el sistema está en operación normal,  
**quiero** que se detecte el error  
**para** asegurar que el incidente se registra correctamente.  
**Esto debe suceder** el 99% de las veces.

### Consulta de estado
**Como** componente monitor  
**cuando** el componente GestiónIncidentes no responde  
**dado que** el sistema está en operación normal,  
**quiero** que el componente se recupere  
**para** garantizar una resolución rápida de los incidentes.  
**Esto debe suceder** en 1 minuto.

### [PF-21: Registro de incidentes por aplicación web](https://miso-master.atlassian.net/browse/PF-21)
**Como** agente de ABCall  
**cuando** se produce un error al reportar un incidente por la aplicación web  
**dado que** el sistema está en operación normal,  
**quiero** que se detecte el error  
**para** saber que el incidente no haya sido registrado correctamente.  
**Esto debe suceder** el 99% de las veces.

## Confidencialidad
### [PF-23: Incidentes](https://miso-master.atlassian.net/browse/PF-23)
**Como** administrador del cliente  
**cuando** se registran incidentes  
**dado que** el sistema se encuentra en operación normal,  
**quiero** que solo los empleados autorizados de mi empresa pueden consultar los incidentes  
**para** conservar su confidencialidad.  
**Esto debe suceder** el 100% de las veces.

### [PF-24: Información compartida de incidentes](https://miso-master.atlassian.net/browse/PF-24)
**Como** agente de ABCall  
**cuando** un usuario de una empresa cliente consulta el estado de incidente  
**dado que** el sistema opera normalmente,  
**quiero** que el usuario pueda ver únicamente la información digirida para él y no información interna de ABCall o de la empresa cliente  
**para** proteger la confidencialidad de los datos internos y evitar la divulgación de información sensible.  
**Esto debe suceder** el 100% de las veces.

## Integridad
### [PF-25: Selección del plan](https://miso-master.atlassian.net/browse/PF-25)
**Como** administrador  
**cuando** se modifique el plan seleccionado  
**dado que** el sistema se encuentra en operación normal,  
**quiero** que se registre quién ha realizado el cambio  
**para** utilizarlo como evidencia si se niega haber realizado el cambio.  
**Esto debe suceder** el 100% de las veces.

### [PF-27: Modificar incidente](https://miso-master.atlassian.net/browse/PF-27)
**Como** agente de ABCall  
**cuando** se modifique el estado de un incidente  
**dado que** el sistema se encuentra en operación normal,  
**quiero** que se registre quién generó el escalamiento  
**para** utilizarlo como evidencia si se niega haber hecho el escalamiento.  
**Esto debe suceder** el 100% de las veces.

## Facilidad de modificación
### [PF-28: Actualización del modelo de IA generativa](https://miso-master.atlassian.net/browse/PF-28)
**Como** desarrollador  
**cuando** se requiere actualizar a un nuevo modelo de IA generativa  
**dado que** el sistema se encuentra en un ambiente de desarrollo,  
**quiero** realizar los cambios necesarios y probar el nuevo componente  
**para** mejorar las capacidades del modelo y ofrecer una mejor experiencia a los usuarios.  
**Esto debe suceder** sin afectar más que tres componentes.

## Escalabilidad
### [PF-31: Consulta de estado](https://miso-master.atlassian.net/browse/PF-31)
**Como** usuario de una empresa cliente  
**cuando** intento consultar el estado de un incidente  
**dado que** el sistema opera con carga máxima,  
**quiero** ver el detalle del incidente   
**para** mantenerme informado sobre el progreso de la resolución.  
**Esto debe suceder** en menos de 5 segundos pasando de 100 consultas por minuto a 1000 consultas por minuto por hasta 1 hora.

## Facilidad de integración
### [PF-32: Nuevo sistema de procesamiento de correos](https://miso-master.atlassian.net/browse/PF-32)
**Como** desarrollador  
**cuando** se requiere integrar un nuevo sistema de procesamiento de correos  
**dado que** el sistema se encuentra en un ambiente de desarrollo,  
**quiero** realizar las modificaciones necesarias, probar y desplegar el sistema modificado  
**para** garantizar una integración fluida y la continuidad del servicio.  
**Esto debe suceder** sin afectar más que cuatro componentes.

# Fuera del alcance del proyecto final
## Latencia
### [PF-18: Generación de informe](https://miso-master.atlassian.net/browse/PF-18)
**Como** empleado de analítica de una empresa cliente  
**cuando** solicito el envío de un informe consolidado  
**dado que** el sistema opera normalmente,  
**quiero** que el informe sea generado y enviado al medio que especifiqué  
**para** obtener la información que necesito de manera rápida y conveniente.  
**Esto debe suceder** en menos de 2 segundos.

### [PF-19: Consulta de indicador de importancia de cliente](https://miso-master.atlassian.net/browse/PF-19)
**Como** componente de RegistroTelefonico  
**cuando** el usuario da su número de identificación  
**dado que** el sistema opera normalmente,  
**quiero** informar el agente de ABCall sobre la importancia del cliente  
**para** que el agente pueda adaptar su atención y servicio de acuerdo al valor del cliente para la empresa.  
**Esto debe suceder** en menos de 1.5 segundos.

## Disponibilidad
### [PF-22: Generación de factura](https://miso-master.atlassian.net/browse/PF-22)
**Como** administrador de una empresa cliente  
**cuando** se detecta un error en la generación de factura  
**dado que** el sistema está en operación normal,  
**quiero** que el componente de facturación se recupere  
**para** poder acceder a las detallas de la factura y realizar los pagos.  
**Esto debe suceder** en 2 minutos.

## Integridad
### [PF-26: Actualización de datos personales](https://miso-master.atlassian.net/browse/PF-26)
**Como** usuario  
**cuando** me registro en la plataforma ABCall  
**dado que** el sistema se encuentra en operación normal,  
**quiero** que solo yo pueda editar mis datos personales  
**para** garantizar la validez de dicha información.  
**Esto debe suceder** el 100% de las veces.

## Facilidad de modificación
### [PF-29: Modificar el informe](https://miso-master.atlassian.net/browse/PF-29)
**Como** desarrollador  
**cuando** se requiere actualizar a un nuevo modelo de IA generativa  
**dado que** el sistema se encuentra en un ambiente de desarrollo,  
**quiero** realizar los cambios necesarios y probar el nuevo componente  
**para** mejorar las capacidades del modelo y ofrecer una mejor experiencia a los usuarios.  
**Esto debe suceder** sin afectar más que tres componentes.

## Escalabilidad
### [PF-30: Registro de incidentes por teléfono](https://miso-master.atlassian.net/browse/PF-30)
**Como** usuario de una empresa cliente  
**cuando** intento reportar un incidente por teléfono  
**dado que** el sistema opera con carga máxima con respecto a los registros de incidentes,  
**quiero** que se registre mi incidente  
**para** poder obtener soporte y una solución a mi problema.  
**Esto debe suceder** en menos de 5 segundos hasta 500 registros por minuto.

## Facilidad de integración
### [PF-33: Actualización del sistema de gestión de llamadas](https://miso-master.atlassian.net/browse/PF-33)
**Como** desarrollador  
**cuando** se requiere actualizar la integración con el sistema de gestión de llamadas a una nueva versión de este  
**dado que** el sistema se encuentra en un ambiente de desarrollo,  
**quiero** realizar las modificaciones necesarias, probar y desplegar el sistema modificado  
**para** poder responder rápidamente a cambios externos y garantizar la continuidad del servicio.  
**Esto debe suceder** en máximo 8 horas-personas.