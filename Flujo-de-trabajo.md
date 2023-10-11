### Repositorios
| Nombre | Ubicación (url/directorio) | Propósito |
| ---- | ---- | ---- |
| Repo App Movil | https://github.com/jjpenad/MISW4203-AppMoviles | Repositorio principal que contiene el código de la aplicación móvil en Kotlin. |


### Ramas
| Nombre rama |  Propósito |
| ---- | ---- |
| master/main | Esta rama principal será utilizada para almacenar las versiones más estables de la aplicación. El código de "producción". Solo se puede ingresar código en esta mediante pull requests desde la rama develop|
| develop | Esta rama la de desarrollo, aquella que se usará para contener las versiones de desarrollo y donde podrán converger las "feature branches". El código estable de esta rama será enviado hacia la rama principal |
| feature/"feature-name"-#"issue-number" | Corresponde a las feature branches que usará el equipo como mecanismo de desarrollo de las funcionalidades de la aplicación. Por lo general estarán asociadas a un issue y pull requests. Todo cambio en estas ramas solo se puede enviar hacia la rama develop mediante un pull request. |
| release/v"major-version"-"minor-version"-"patch-version" | Corresponde a las release branches que usará el equipo como mecanismo de entrega para las versiones estables de la aplicación que deben cumplir con ciertos estándares de calidad de test y código. EN nombramiento de estas ramas irá de acuerdo a practicas de Semantic Versioning. |

### Acuerdos
| Acción | Quién | Cuándo | Donde |
| ----- | -----| -----| ----- |
| Creación de feature branch | Todo el equipo | Cuando se requiera la creación de una feature branch se debe avisar al resto del equipo | La rama se debe crear desde github siguiendo la convención antes mencionada |
| Clonar repositorio | Todo el equipo | Para colaborar al desarrollo cualquier integrante del equipo puede clonar el repositorio remoto, solo recordar que los cambios se deben hacer en las feature branches | Equipo local |
| Pull request | Todo el equipo | Cuando se hayan realizado cambios a la aplicación, se debe crear un pull request con al menos un integrante del equipo como revisor de este para discutir los cambios. Estos pull reuqest se hacen desde una feature branch hacia develop. Luego el equipo decidirá cuando se puede pasar cierto código a la rama principal, pero también debe ser mediante pull requests. | Github |
