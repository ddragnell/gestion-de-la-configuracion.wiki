# Tipos de despliegue

## Autónomo

Un despliegue autónomo incluye la base de datos, la Consola de gestión y un agente desplegado en un único host. Este despliegue se utiliza normalmente para fines de evaluación y desarrollo.



## Normal

Una instalación normal coloca la base de datos, la Consola de gestión y los agentes en distintos hosts. Este despliegue es el entorno de producción utilizado más habitualmente.

## Instalación escalonada

En un despliegue escalonado, normalmente hay tres despliegues normales:

### Desarrollo (también denominado scratch o sandbox) 
el personal de desarrollo lo utiliza para crear proyectos nuevos. También se utiliza como el área inicial para las actualizaciones.
### Prueba
el personal de desarrollo y asesoramiento de calidad lo utilizan para probar el sistema.
### Producción: 
lo utiliza todo el personal para ejecutar trabajos en operaciones de negocio cotidianas.


## Despliegue Blue-Green:
Una estrategia de despliegue Blue-Green permite a los equipos de DevOps publicar una nueva versión de su aplicación mediante dos entornos idénticos en los que uno de ellos está activo en un momento determinado. La versión actual de la aplicación se aprovisiona en el entorno activo, mientras que la nueva versión se despliega en el entorno en espera.

El despliegue en el entorno en espera no afecta al entorno activo ni al tráfico del usuario. El pipeline de la versión DevOps puede ejecutar pruebas de validación en la nueva versión y, una vez aprobado, pasa a producción simplemente cambiando el tráfico de usuario al entorno en espera. Este proceso se repetirá para cada nueva versión de la aplicación.

La principal ventaja de esta estrategia es que ofrece un tiempo de inactividad casi cero y capacidades de rollback instantáneo. Si surgen problemas con la nueva versión, el tráfico puede volver al instante a la versión estable anterior. Además, el entorno en espera está disponible para depurar problemas con la versión de la aplicación.

Un despliegue de Blue Green ofrece estas ventajas:
Permite despliegues rápidos y sin riesgos.
Ofrece un mecanismo de rollback eficaz y sencillo.
Es una forma eficaz de organizar pruebas de software A/B.
Requiere poco o ningún tiempo de inactividad, ya que la producción siempre es servida por uno de los entornos activos (controlado por un equilibrador de carga).
Sin embargo, debe tener en cuenta estos inconvenientes:
Ejecutar entornos idénticos es caro y el mantenimiento requiere muchos recursos.
Al gestionar una versión entre dos entornos idénticos, debe supervisar de cerca ambos entornos.
La gestión de dependencias de base de datos entre despliegues puede ser complicada.

## Despliegue de Canarias
Con una estrategia de despliegue Canary, la versión de la aplicación se produce incrementalmente en un subjuego de usuarios. Inicialmente, la nueva versión se despliega en un entorno canario sin tráfico de usuario. El pipeline de la versión DevOps puede ejecutar pruebas de validación con la nueva versión y, una vez listo, enrutar solo un subjuego de usuarios al entorno canario.

Esta técnica permite al equipo DevOps evaluar la nueva versión de la aplicación con respecto al tráfico de usuario real. Pueden comparar las dos versiones de la aplicación en paralelo antes de desplegar la nueva versión en una base de usuarios más grande. También ofrece mitigación de riesgos, ya que la nueva versión solo está activada para un pequeño subconjunto de usuarios. Estos usuarios pueden volver fácilmente a la versión anterior si surgen problemas.

Los despliegues canarios ofrecen estas ventajas:
Puede probar dos versiones de aplicaciones en paralelo con usuarios reales.
Sin tiempo de inactividad para las nuevas versiones.
La reversión a una versión anterior es muy fácil y conlleva el menor riesgo.
Sin embargo, debe tener en cuenta estos inconvenientes:
La prueba y validación de una nueva versión a escala puede ser compleja.
La recuperación de los comentarios de las pruebas de usuario en una nueva versión requiere mucho tiempo.



#Bibliografía
https://www.ibm.com/docs/es/rational-build-forge/7.1.3?topic=installation-types-deployments
https://docs.oracle.com/es/solutions/mod-app-deploy-strategies-oci/index.html#GUID-2207DEDA-718D-4264-B851-144EBF0E57CF
https://www.ibm.com/docs/es/storage-fusion/2.5?topic=deployment-storage-cluster-approaches