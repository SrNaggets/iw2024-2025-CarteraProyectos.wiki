## 1)  Elección Plataforma Cloud

Hemos elegido Azure para el despliegue del sistema pues la persona encargada del despliegue se siente mas familiarizado con esta plataforma cloud que con AWS, y al tener una suscripción de estudiante de hasta 100$ tenemos la oportunidad de darle uso.

## 2)  Composición del Despliegue

El despliegue del sistema estará formado por 2 recursos: la aplicación web de la Cartera de proyectos y la base de datos donde se almacenarán los datos de los usuarios, solicitudes, etc...

A continuación detallamos algunas consideraciones tomadas a la hora de configurar cada uno de los recursos:

### 2.1) Aplicación Web

- Hemos usado Java 19.
- Hemos elegido un plan de tarifa para Linux pues es más eficiente para ejecutar aplicaciones Java y tiende a ser más económico que Windows en Azure.
- Hemos elegido una maquina con 2 vCPU en lugar de 1 que suele ser el plan básico para poder tolerar más la carga de solicitudes concurrentes y así reducir el tiempo de respuesta, mejorando el rendimiento.
- Hemos habilitado Caché, 250 MB, para datos que son consultados repetidamente por ejemplo estados de las solicitudes o datos de sesiones, reduciendo así la latencia y aumentando el rendimiento.

### 2.2) Base de Datos