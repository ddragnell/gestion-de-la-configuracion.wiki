En este documento se presentarán algunos de los tipos, estrategias y enfoques de despliegue de Software existentes, pero para saber de qué hablamos, una pequeña descripción sobre qué son los despliegues de Software.

Un despliegue de software son todas las actividades que hacen que un sistema de software esté disponible para su uso fuera de un ambiente controlado de pruebas, listo para ser usado por clientes o usuarios diferentes al desarrollador.


# Tipos de despliegue

## Autónomo

Un despliegue autónomo incluye la base de datos, la Consola de gestión y un agente desplegado en un único host. Este despliegue se utiliza normalmente para fines de evaluación y desarrollo en ambientes controlados.

## Normal

Una instalación normal coloca la base de datos, la Consola de gestión y los agentes en distintos hosts. Este despliegue es el entorno de producción utilizado más habitualmente.

## DEspliegue escalonado

En un despliegue escalonado, normalmente hay tres despliegues:

### Desarrollo 
Se utiliza para crear proyectos nuevos. También se utiliza como el área inicial para las actualizaciones que se vayan a implementar.

### Prueba
Lo utiliza el personal de desarrollo y asesoramiento de calidad para probar el sistema dentro de un ambiente controlado lleno de pruebas.

### Producción: 
Lo utiliza todo el personal para ejecutar trabajos en operaciones de negocio cotidianas.


## Despliegue Blue-Green:

Es un enfoque utilizado en el desarrollo y la implementación de software para minimizar el riesgo y la interrupción durante el proceso de actualización. Se basa en mantener dos entornos separados para gestionar los cambios dentro de una aplicación;

###Entorno Azul (Blue): Este es el entorno en producción que contiene la versión estable y actualmente utilizada de la aplicación. Los usuarios finales interactúan con esta versión en funcionamiento.

###Entorno Verde (Green): Este es el nuevo entorno que contiene la versión actualizada o la nueva característica de la aplicación. Sin embargo, los usuarios finales aún no tienen acceso a este entorno.

La forma en la que se ejecuta es la siguiente:

1. Despliegue Inicial (Blue): La versión actual de la aplicación se encuentra en el entorno azul, donde los usuarios interactúan con ella.

2. Despliegue de la Nueva Versión (Green): La nueva versión de la aplicación se implementa en el entorno verde, que es una réplica del entorno azul pero con los cambios actualizados.

3. Pruebas y Verificación: Antes de cambiar el tráfico de los usuarios al entorno verde, se realizan pruebas exhaustivas para asegurarse de que la nueva versión funcione correctamente y no tenga problemas.

4. Cambio de Tráfico: Una vez que se confirma que la nueva versión es estable y funcional, se redirige el tráfico de los usuarios desde el entorno azul al entorno verde. Ahora, los usuarios interactúan con la nueva versión.

5. Respaldo y Preparación: El entorno azul, que ahora está inactivo, se mantiene como respaldo y preparación para un posible retroceso rápido si surgen problemas con la nueva versión en el entorno verde.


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
https://blogs.oracle.com/cloud-infrastructure/post/announing-new-deployment-strategies-with-oci-devops-service
https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/