
A continuación, se presentan las restricciones de negocio y de tecnología identificadas para la aplicación de gestión de PQRs de ABCall.

# Restricciones de negocio

## Restricción 1
| Item                                                                              | Descripción                                                                                                                                                                          |
|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | Solo se cuentan con 8 semanas para diseñar la arquitectura del sistema, incluyendo pruebas de concepto y experimentos de arquitectura                                                |
| **Usuario que expresa la restricción**                                            | Director de ABCall                                                                                                                                                                   |
| **Justificación para esta restricción**                                           | Se debe tener un diseño de arquitectura listo al finalizar las 8 semanas debido  presupuesto limitado                                                                                |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | La arquitectura debe ser diseñada de manera ágil, se deben priorizar las funcionalidades mínimas solicitadas y las funcionalidades mas críticas que agreguen valor al producto final |

## Restricción 2
| Item                                                                              | Descripción                                                                                                                                                                                                                                            |
|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | Solo se cuenta con 8 semanas para desarrollar la primera versión de la aplicación una vez se tenga la arquitectura lista                                                                                                                               |
| **Usuario que expresa la restricción**                                            | Director de ABCall                                                                                                                                                                                                                                     |
| **Justificación para esta restricción**                                           | Se debe contar con un prototipo funcional al finalizar las 8 semanas debido a presupuesto limitado                                                                                                                                                     |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Se debe seguir una metodología ágil para el desarrollo, se debe desarrollar con enfoque en la modularidad para facilitar la implementación y las pruebas, se podría requerir la priorización de componentes críticos sobre características adicionales |

## Restricción 3
| Item                                                                              | Descripción                                                                                                                                                                                                                                   |
|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | El proyecto cuenta con un presupuesto limitado que solo permite un equipo de arquitectura de 4 personas por 8 semanas y un equipo de desarrollo de 4 personas por 8 semanas. Además, las 16 semanas totales de desarrollo no son modificables |
| **Usuario que expresa la restricción**                                            | Director de ABCall                                                                                                                                                                                                                            |
| **Justificación para esta restricción**                                           | El financiamiento del proyecto depende del cumplimiento de estos plazos y la presentación de una solución a ABCall al finalizar las 16 semanas planteadas                                                                                     |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Se debe diseñar para facilitar un desarrollo rápido y eficiente, se debe priorizar las funcionalidades clave, se debe diseñar y desarrollar con enfoque modular                                                                               |


# Restricciones de tecnología

## Restricción 1
| Item                                                                              | Descripción                                                                                                                                                                                  |
|-----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | El proyecto debe incluir el desarrollo de una aplicación web y una aplicación móvil                                                                                                          |
| **Usuario que expresa la restricción**                                            | CTO de ABCall                                                                                                                                                                                |
| **Justificación para esta restricción**                                           | Las aplicaciones web y móvil ofrecen diferentes funcionalidades tanto para los usuarios de los clientes como para los agentes de ABCall                                                      |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Se debe contar con un modulo de autenticación y autorización que permita acceder a las diferentes funcionalidades dependiendo del rol del usuario que use cualquiera de las dos aplicaciones |

## Restricción 2
| Item                                                                              | Descripción                                                                                                               |
|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | La aplicación móvil solo se desarrollará para el sistema operativo Android                                                |
| **Usuario que expresa la restricción**                                            | CTO de ABCall                                                                                                             |
| **Justificación para esta restricción**                                           | Android es la plataforma mas utilizada en la región objetivo (Latinoamérica), por ende se prioriza este sistema operativo |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | La arquitectura de la aplicación móvil debe ser optimizada específicamente para dispositivos Android                      |

## Restricción 3
| Item                                                                              | Descripción                                                                                                           |
|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | El backend debe ser desplegado en la nube                                                                             |
| **Usuario que expresa la restricción**                                            | CTO de ABCall                                                                                                         |
| **Justificación para esta restricción**                                           | Permite escalabilidad, alta disponibilidad y flexibilidad                                                             |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | Se debe diseñar pensando en una aplicación nativa en la nube, se puede generar dependencia de un proveedor especifico |

## Restricción 4
| Item                                                                              | Descripción                                                                           |
|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | La aplicación web debe ser desarrollada usando el framework Angular                   |
| **Usuario que expresa la restricción**                                            | CTO de ABCall                                                                         |
| **Justificación para esta restricción**                                           | Es el Framework que domina el equipo que será encargado de mantener la aplicación web |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | No debería afectar la arquitectura de la aplicación                                   |

## Restricción 5
| Item                                                                              | Descripción                                                                            |
|-----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| **Descripción de la restricción**                                                 | La aplicación móvil debe ser desarrollada en el lenguaje Kotlin                        |
| **Usuario que expresa la restricción**                                            | CTO de ABCall                                                                          |
| **Justificación para esta restricción**                                           | Es el lenguaje que domina el equipo que será encargado de mantener la aplicación móvil |
| **Cómo considera que pueda afectar la arquitectura del sistema esta restricción** | No debería afectar la arquitectura de la aplicación                                    |
