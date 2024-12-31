## 1)  Elección Plataforma Cloud

Hemos elegido Azure para el despliegue del sistema pues la persona encargada del despliegue se siente mas familiarizado con esta plataforma cloud que con AWS, y al tener una suscripción de estudiante de hasta 100$ tenemos la oportunidad de darle uso.

## 2)  Composición del Despliegue

El despliegue del sistema estará formado por 2 recursos: la aplicación web de la Cartera de proyectos y la base de datos donde se almacenarán los datos de los usuarios, solicitudes, etc...

A continuación detallamos algunas consideraciones tomadas a la hora de configurar cada uno de los recursos:

### 2.1) Aplicación Web

- Hemos usado Java 17.
- Hemos elegido un plan de tarifa para Linux pues es más eficiente para ejecutar aplicaciones Java y tiende a ser más económico que Windows en Azure.

### 2.2) Base de Datos