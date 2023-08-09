Un despliegue se refiere al proceso de lanzar o poner en funcionamiento un aplicativo o software en un entorno para el posterior uso de los usuarios. Existen múltiples maneras de hacer este despliegue, a continuación algunos de ellos:

## Despliegue en un único servidor (Monolítico):
Como su nombre lo menciona, el software corre en un único servidor. Realizado cuando la aplicación sigue una arquitectura monolítica, por lo tanto no es muy escalable ni flexible, y si existen cambios requiere reiniciar el servidor.

## Despliegue en varios servidores (Escalado vertical y horizontal):
Para ser posible mayor escalabilidad y disponibilidad, la aplicación corre en varios servidores, con la posibilidad de escalar verticalmente con más recursos un servidor o escalar horizontalmente poniendo más servidores. Permite manejar una mayor carga de trabajo.

## Despliegue en contenedores:
Contenedores como Docker o Kubernetes empaquetan una aplicación junto con sus dependencias en una unidad única y portátil. Esto ayuda a la implementación en diferentes entornos y que hace un proceso de despliegue más predecible y eficiente.

## Blue/Green:
La estrategia más común es utilizar una implementación green-blue. La nueva versión (la versión blue) se presenta para prueba y evaluación, mientras que los usuarios todavía usan la versión estable (la versión green). Cuando esté listo, los usuarios cambiarán a la versión blue. Si surge un problema, puede volver a la versión green.Esto permite un cambio rápido y seguro entre las versiones.

## Canary Release:
Es un despliegue parcial en función del tiempo y el comportamiento de la nueva versión a desplegar, por ejemplo la liberación del 10 % del trafico en intervalos de 1 hora siempre y cuando los errores no superen 5% del total de las respuestas. Esto permite probar la nueva versión en condiciones de producción reales pero con un impacto limitado. Si no se observan problemas, gradualmente se incrementa el tráfico hacia la nueva versión. Si surgen problemas, el impacto se limita a una pequeña porción de usuarios.

## Rolling update:
Se realiza un actualización en serie del servicio, actualizando de uno en uno los componentes, este despliegue tiende a ser muy lento tanto su ejecución como su rollback y por lo general no se utiliza solo, siempre es en combinación con alguna otra. Esto permite una transición suave sin interrupciones significativas en el servicio, puede ser más lento pero garantiza una transición suave.

## Despliegue continuo (Continuous Deployment): 
Esta metodología implica automatizar todo el proceso de implementación, desde la integración de código hasta la entrega en producción. Cualquier cambio aprobado en el código se implementa automáticamente en el entorno de producción. Esto acelera el ciclo de desarrollo y reduce los riesgos asociados con las implementaciones manuales.

## Red/black: 
muy parecido a blue/green, con la diferencia que se realiza un pequeño desvío del tráfico de la versión black (estable) a la nueva versión, luego de estudiar su comportamiento se realiza un desvío aún más grande del tráfico para posteriormente redireccionar la totalidad de este, sin dejar de mantener la versión black en linea para poder realizar un rollback de manera rápida en caso de necesitar.

