### Integrantes: Mauro Castillo y Gocella Rocio
### Informe Poc Kubernetes
* > La evolución de contenedores, como lo es Docker, ha sido imparable en la tecnología y ha ganado una gran importancia en cualquier departamento IT.
* > Sabiendo que la ventaja de utilizar la infraestructura de microservicios, se destaca principalmente distribuir las cargas de los sistemas y optimizar el desarrollo de estas, nos vendría bien el uso de un orquestador de contenedores.
* > El que prácticamente se ha convertido en estándar es el  mencionado Kubernetes (K8S abreviado).
* > Kubernetes es una plataforma de orquestación de contenedores de código abierto que automatiza la implementación, la administración, el scaling y la red de contenedores .
* > Fue originalmente un proyecto creado por Google, el cual tiene experiencia de más de 15 años gestionando contenedores. Ahora se trata de un proyecto de código abierto, bajo el paraguas de Cloud Native Computing Foundation (CNCF) y la Fundación Linux.
*  > ### Ventajas:
*  > Entre algunas de sus características, se encuentran:
*  > Opera a nivel del contenedor y no a nivel del hardware.
*  > No limita el tipo de aplicaciones que soporta.
*  > La capacidad de colocar contenedores automáticamente según sus requisitos de recursos, sin afectar la disponibilidad.
*  > Poder mezclar cargas de trabajo críticas y de mejor esfuerzo para aumentar su uso y poder optimizar los recursos.
*  > Permitir la orquestación del almacenamiento: montar automáticamente el sistema de almacenamiento como un proveedor de nube pública. 
*  > Autocuración: reiniciar los contenedores que fallan, reemplazar y re-programarlos cuando los nodos mueran. Eliminar asimismo los contenedores que no responden y no publicarlos hasta que estén listos.
*  > Y así podríamos nombrar muchísimas ventajas de utilizar kubernetes.
*  > ### Desventajas:
*  > kubernetes también tiene desventajas o bien llamados requisitos. 
*  > Se recomienda que las empresas grandes los utilicen.
*  > Es más complejo de administrar. Por ello, los diferentes actores que ofrecen productos basados en esta tecnología buscan facilitar la complejidad de su uso.

*  > ## Conclusión:
*  >  Kubernetes no es un mero sistema de orquestación. De hecho, Kubernetes elimina la necesidad de orquestar. Orquestación se define como la ejecución de un flujo de trabajo definido: haz A, luego B y entonces C. Kubernetes está compuesto de un conjunto de procesos de control independientes y combinables entre si que llevan el estado actual hacia el estado deseado. No debería importar demasiado como llegar de A a C. No se requiere control centralizado y, como resultado, el sistema es más fácil de usar, más poderoso, robusto, resiliente y extensible.
