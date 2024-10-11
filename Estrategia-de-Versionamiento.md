## Enfoque: Versionamiento Semántico

Se utilizará la estrategia de versionamiento semántico, siguiendo la nomenclatura `v.MAJOR.MINOR.PATCH`:

* **Cambios `MAJOR`:** Corresponden a modificaciones que afectan la compatibilidad con versiones anteriores. Estos incluyen cambios significativos en la interfaz de usuario tanto de la aplicación web como móvil que alteren la usabilidad, cambios en la interacción entre los microservicios o con el API Gateway, o la eliminación de endpoints críticos para el funcionamiento de las aplicaciones. Un ejemplo sería migrar la estrategia de autenticación de `JWT` a `OAuth`.

* **Cambios `MINOR`:** Se refieren al desarrollo e implementación de nuevas funcionalidades o historias de usuario sobre la base del código existente. Un ejemplo de esto sería la adición de vistas detalladas a una lista de elementos.

* **Cambios `PATCH`:** Son actualizaciones que corrigen errores o bugs que no afectan el flujo general de la aplicación ni agregan nuevas funcionalidades. Un ejemplo sería corregir un formulario que permita el ingreso incorrecto de caracteres especiales.

## Consideraciones Generales
* El versionamiento de la aplicación web, la aplicación móvil y cada uno de los microservicios involucrados en la arquitectura del proyecto será gestionado de manera independiente.
* Se realizarán despliegues semanales de los componentes desarrollados hasta la fecha, con el fin de proporcionar demostraciones de avance.
