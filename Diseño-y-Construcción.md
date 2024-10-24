## 1.  Diseño de Alto nivel
### 1.1 Estilo Arquitectónico

Para el sistema web de gestión de la cartera de proyectos TI de la Universidad de Cádiz, el modelo arquitectónico que hemos pensado que es el más adecuado es la **Arquitectura en Capas**. Ya que este modelo es ideal para aplicaciones empresariales, donde se necesita una clara separación entre la presentación, la lógica de negocio y la persistencia de datos, facilitando así el mantenimiento, la escalabilidad y la evolución del sistema. Además, esta estructura modular mejora la reutilización de código y permite realizar modificaciones en una capa sin afectar a las demás, lo que es ideal para gestionar múltiples actores y reglas de negocio complejas, como las evaluaciones de proyectos por parte de diferentes roles.   

Las capas son: 

* **Capa de Presentación** 
La capa de presentación es la interfaz visual con la que los usuarios interactuarán a través de un navegador web. Usando Vaadin, esta capa se encargará de renderizar las vistas necesarias para que los interesados, el CIO, los promotores, y la OTP puedan interactuar con el sistema de manera intuitiva. Proporcionará:  
  - La lógica para mostrar el estado actual de los proyectos. 
  - El control de acciones como agregar solicitudes, evaluaciones y la visualización de proyectos. 
  - Delegará las acciones al back-end (capa de negocio). 

* **Capa de Negocio**
La capa de negocio manejará toda la lógica relacionada con las reglas del sistema y la ejecución de los casos de uso. Aquí, el Spring Framework jugará un papel clave al proporcionar los servicios que: 
  - Controlan la creación y evaluación de solicitudes. 
  - Determinan la viabilidad técnica y estratégica de los proyectos. 
  - Aseguran que los proyectos se prioricen según criterios predefinidos. 
  - Esta capa se comunicará con la capa de datos para recuperar o almacenar la información relacionada con los proyectos, y será independiente de la tecnología utilizada en la presentación, lo que permitirá la reutilización en diferentes tipos de interfaces. 

* **Capa de Datos**
La capa de datos será responsable de interactuar con las bases de datos y otros sistemas de almacenamiento. En este proyecto, gestionará los usuarios, solicitudes, evaluaciones y proyectos. Utilizando APIs específicas (como JDBC para SQL), se encargará de: 
  - Consultar y almacenar la información de los proyectos. 
  - Transformar objetos del dominio en representaciones que puedan ser almacenadas en formato SQL. 
  - Esta capa garantizará que la información se mantenga consistente y accesible para las demás capas del sistema. 

### 1.2 Representación de la arquitectura

Para representar nuestra arquitectura software hemos usado la herramienta  [Structurizr](https://structurizr.com/). 
Hemos hecho solo los diagramas de los niveles superiores de C4 para no aportar tanta información parecida cuando los niveles inferiores como el 3 y el 4 se ven mejor en el diseño a bajo nivel.

* Nivel 0 : [ System Context](https://drive.google.com/file/d/1GyU3wswhZEi3ybvA6iXO_DvnLy39tesL/view?usp=sharing)
* Nivel 1 : [Contenedores](https://drive.google.com/file/d/1DD2woGriBUzrhFNN5R7MhGMB0jXIx8JL/view?usp=sharing)
* Nivel 2 Front-Office : [ Component](https://drive.google.com/file/d/1qtZs8BB6ULUaIFI4yMD4ipPhP8GR3HdX/view?usp=sharing)
* Nivel 2 Back-Office : [Component](https://drive.google.com/file/d/1dMWpAfbIDEZ3bfhwz-MaCTXLUAzNprIv/view?usp=sharing)

***

## 2. Diseño de Bajo nivel
### 2.1 Historias de Usuario y Casos de uso

La historias de usuario se pueden visualizar aquí:  [Historias de Usuario](https://drive.google.com/file/d/1mSS6Lc3jhB3mzA8oEmhBk1aEaAzQsJTU/view?usp=sharing)   
Los casos de uso se puede visualizar aquí: [Casos de Uso](https://drive.google.com/file/d/147azp5bEAq6h1vQrJwXu-KWr9iFA7mX9/view?usp=sharing)

### 2.2 Diagrama de clases

El diagrama de clases se puede consultar aquí: [Modelo de Clases](https://drive.google.com/file/d/1Qger2HoW92goefFdjNxo2i5Qxy8BNOFP/view?usp=sharing)

### 2.3 Diagramas de secuencia

Para hacer los diagramas de secuencia hemos usado la herramienta  [PlantText](https://www.planttext.com/). 
Hemos realizado solo los diagramas de alguno de los casos de uso mas significativos para no hacer de cada uno. 

* Diagrama [Avalar_Rechazar_Solicitud](https://drive.google.com/file/d/1bNjKPvVXcuzMFE4qbBvQccpuuHCrPcZ8/view?usp=sharing)
* Diagrama [Agregar_Solicitud](https://drive.google.com/file/d/1M4gb4_kc3nJ2m7mVQ3GGQFtqluK4dtU1/view?usp=sharing)
* Diagrama [Evaluar_Proyecto](https://drive.google.com/file/d/1foRth_Xl_TolZ3GOnBeF3xU3ENKfpets/view?usp=sharing)

### 2.4 Contrato de las operaciones

Se ha realizado el contrato de las operaciones mas relevantes del sistemas: [Contratos](https://drive.google.com/file/d/1w9snHNTFLnUXJtbn_qjGegiBAoMSNlij/view?usp=sharing)

### 2.5 Modelo lógico de la base de datos
Para la base de datos, vamos a usar una BD relacional. En nuestro caso haremos uso de mySQL, pues el problema planteado puede resumirse básicamente en realizar un programa de gestión administrativa, cosa que, para obtener una mayor claridad y orden de los datos, será mejor el uso de un modelo relacional

***

## 3. Componentes de Acción (Servicios)

Los servicios identificados una vez revisados los casos de uso, separado responsabilidades, identificado responsabilidades transversales como las notificaciones y evaluado los cambios de estado de las entidades como las solicitudes y los proyectos, son:

### 3.1 Servicio de Gestión de Solicitudes 
* Casos de uso relacionados:
   * Agregar Solicitud: Crear nuevas solicitudes de proyectos.
   * Eliminar Solicitud: Permitir que un promotor elimine una solicitud que no cumple con los criterios.
   * Agregar Avalación (Promotor): Registrar el aval o rechazo de un promotor a una solicitud.
   * Modificar Estado del Proyecto a Finalizado: Cambiar el estado de un proyecto a "Finalizado".
* Responsabilidades:
   * Crear, validar y almacenar solicitudes de proyectos TI.
   * Eliminar solicitudes que no cumplen con los criterios.
   * Actualizar el estado de las solicitudes (pendiente, aprobada, finalizada).
   * Registrar el aval o rechazo de los promotores. 
### 3.2 Servicio de Notificaciones
* Casos de uso relacionados:
   * Enviar Notificación de Avance de Proyecto: Enviar notificaciones automáticas a los usuarios cuando haya un cambio en el estado de la solicitud o el proyecto.
   * Modificar Estado del Proyecto a Finalizado: Notificar al interesado cuando el CIO marca un proyecto como finalizado.
* Responsabilidades:
   * Detectar cambios en el estado de las solicitudes y proyectos.
   * Enviar notificaciones a los usuarios involucrados (interesados, promotores, CIO, OTP) sobre cambios importantes en el sistema.
### 3.3 Servicio de Evaluación Técnica (OTP)
* Casos de uso relacionados:
   * Agregar Idoneidad Técnica (OTP): Permitir a los miembros de la OTP evaluar la viabilidad técnica de los proyectos y registrar sus evaluaciones.
   * Mostrar Evaluaciones de Proyecto: Mostrar las evaluaciones técnicas registradas para los proyectos.
* Responsabilidades:
   * Registrar y gestionar las evaluaciones técnicas de los proyectos.
   * Verificar y almacenar la viabilidad técnica de los proyectos propuestos.
### 3.4 Servicio de Evaluación Estratégica (CIO)
* Casos de uso relacionados:
   * Agregar Evaluación (CIO): Registrar la evaluación del CIO sobre la alineación estratégica de los proyectos con los objetivos de la universidad.
   * Mostrar Evaluaciones de Proyecto: Mostrar las evaluaciones estratégicas realizadas por el CIO.
* Responsabilidades:
   * Registrar la evaluación estratégica y el alineamiento con los objetivos de la universidad.
   * Mostrar las evaluaciones estratégicas a los usuarios autorizados.
### 3.5 Servicio de Priorización de Proyectos (CIO)
* Casos de uso relacionados:
   * Agregar Prioridad (CIO): Establecer la prioridad de los proyectos en función de los recursos, evaluación técnica y alineación estratégica.
* Responsabilidades:
   * Asignar prioridades a los proyectos con base en su evaluación técnica y estratégica.
   * Gestionar la lista de prioridades de proyectos para facilitar la toma de decisiones sobre cuáles proyectos ejecutar primero.
### 3.6 Servicio de Gestión de Proyectos
* Casos de uso relacionados:
   * Mostrar Cartera de Proyectos: Mostrar el estado general de todos los proyectos en la cartera.
   * Mostrar Proyecto Específico: Mostrar los detalles de un proyecto específico.
   * Modificar Recursos del Proyecto: Permitir al CIO modificar los recursos asignados (humanos o financieros) a un proyecto.
   * Mostrar Historial de Cambios en Proyecto: Mostrar el historial de cambios realizados en un proyecto.
* Responsabilidades:
   * Gestionar el estado de los proyectos en la cartera.
   * Mostrar los detalles específicos de cada proyecto.
   * Permitir al CIO ajustar los recursos asignados a cada proyecto.
   * Registrar y mostrar el historial de cambios en cada proyecto para trazabilidad.
### 3.7 Servicio de Autenticación y Control de Acceso
* Casos de uso relacionados:
   * Autenticar Usuarios: Autenticar a los usuarios antes de que accedan a las funcionalidades del sistema.
* Responsabilidades:
   * Validar las credenciales de los usuarios.
   * Gestionar el control de acceso en función de los roles de los usuarios (Interesado, Promotor, CIO, OTP).

## 4. Diseño de las Reglas de Negocio
## 5. Procesos de Negocio

Para modelar los procesos de negocio hemos usado la herramienta de [Camunda Modeler](https://camunda.com/download/modeler/). Hemos realizado los siguientes diagramas BPMN para representar estos procesos: 
* 
* 
* 
* 
* 
* 
* 
* 
