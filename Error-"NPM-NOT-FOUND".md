# ¿Qué es este error?

Cuando instalas NodeJs, existe la probabilidad de que te encuentres con un error que diga "npm command not found" al intentar usar el gestor de dependencias npm(Node Package Manager) que viene integrado con NodeJs, esto ocurre debido a que cuando se realizó la instalación, no se guardó en la variable del ambiente del sistema "PATH" donde se encuentran los directorios que el sistema operativo usa para ejecutar comandos desde la terminal.

# ¿Por qué puede pasar esto?

La razón más común es que la instalación de npm haya tenido algún problema, ya sea desde una interrupción del sistema hasta una sobrecarga de RAM cuando se realizaba la instalación, otra razón puede ser que no se actualizó el PATH durante la instalación de npm o se modificó después de haberse instalado, por lo que el sistema no reconoce el comando.

# ¿Cómo arreglar este error?

### Verificar NPM:
Lo primero que se debe hacer es verificar si npm se encuentra instalado en el sistema, puesto que no habrá ninguna información en el PATH si no existe el gestor de paquetes. Esto se puede verificar con el comando `npm -v`

Si está instalado npm pero el error continúa, intenta instalar una versión más actualizada de [NodeJs](https://nodejs.org/es/download).

### Actualizar el PATH:

Para actualizar el PATH e incluir el directorio donde se encuentra instalado npm, debes editar las variables del ambiente del sistema, para hacerlo en Windows sigue el siguiente [tutorial](https://phoenixnap.com/kb/npm-command-not-found)