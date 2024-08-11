## Ramas

| Nombre rama | Propósito
|-------------|----------
| main        | Rama principal del proyecto para integrar el código desarrollado por todos los integrantes. En esta rama también se encuentran cada una de las versiones liberadas del producto.
| develop     | Rama permanente para integrar los cambios desarrollados en cada feature.
| feature/*   | Ramas temporales sobre las cuales se realizará la implementación de funcionalidades o historias de usuario
| release/*   | Ramas temporales que contienen el paquete de funcionalidades que se incluirá en la próxima versión. En esta rama sólo se pueden realizar pequeños ajustes a la funcionalidad, las pruebas o la documentación del código.
| hotfixes/*  | Ramas temporales para la corrección rápida de errores críticos identificados en el entorno de producción

## Flujo

![image](https://github.com/user-attachments/assets/eb656357-3213-477b-a005-b66d9bf45795)

## Acuerdos

| Acción | Quíen | Cuándo | Dónde |
| -- | -- | -- | -- |
| Clonar el repositorio remoto | Desarrollador | Al inicio del proyecto | Computador del integrante
| Pull de la rama `develop` y crear rama `feature/<id_HU>`, por ejemplo `feature/RTC-2`, desde allá | Desarrollador | Al inicio del desarrollo de una nueva HU/correción | Repositorio local
| Solicitar pull request de `feature/<id_HU>` a `develop` | Desarrollador | Al terminar el desarrollo de una HU y después de haber verificado que cumple la DoD | GitHub |
| Solicitar pull request de `hotfix/*` a `main` | Desarrollador | Al corregir un error crítico | GitHub |
| Crear rama `release/SprintX` | Scrum Master | Al final del sprint | Repositorio remoto
| Solicitar pull request de `release/*` con `main` y crear tag `SprintX` | Scrum Master | Al verificar que todas pruebas pasan y que las HUs incluidas cumplen la DoD | GitHub
| Solicitar aprobación de algún otro integrante del equipo. | Desarrollador | Al solicitar un pull request. | Pull Request |
| Coordinación sobre resolución de conflictos | Desarrollador | Al encontrar conflictos durante un merge | Video llamada/Slack
