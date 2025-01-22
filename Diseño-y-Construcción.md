## 1.  Diseño de Alto nivel
### 1.1 Estilo Arquitectónico

Para el sistema web de gestión de la cartera de proyectos TI de la Universidad de Cádiz, el modelo arquitectónico que hemos pensado que es el más adecuado es la **Arquitectura en Capas**. Ya que este modelo es ideal para aplicaciones empresariales, donde se necesita una clara separación entre la presentación, la lógica de negocio y la persistencia de datos, facilitando así el mantenimiento, la escalabilidad y la evolución del sistema. Además, esta estructura modular mejora la reutilización de código y permite realizar modificaciones en una capa sin afectar a las demás, lo que es ideal para gestionar múltiples actores.   

Las capas son: 

* **Capa de Presentación** 
La capa de presentación es la interfaz visual con la que los usuarios interactuarán a través de un navegador web. Usando Vaadin, esta capa se encargará de renderizar las vistas necesarias para que los solicitantes, el CIO, los promotores, y la OTP puedan interactuar con el sistema de manera intuitiva. Proporcionará:  
  - La lógica para mostrar el estado actual de la cartera de proyectos y los proyectos registrados 
  - El control de acciones como agregar solicitudes, avalación y evaluación técnica y estratégica. 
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
 
### 1.2 Diagrama de la Arquitectura Física  

<img src="https://github.com/user-attachments/assets/f7a19386-dbc6-4294-9cdc-b326d6bd033e" width="800"> 

### 1.3 Representación de la arquitectura

Para representar nuestra arquitectura software hemos usado la herramienta  [Structurizr](https://structurizr.com/). 
Hemos hecho solo los diagramas de los niveles superiores de C4 para no aportar tanta información parecida cuando los niveles inferiores como el 3 y el 4 se ven mejor en el diseño a bajo nivel.

* Nivel 0 : Diagrama de Contexto 

<img src="https://github.com/user-attachments/assets/1c06aebb-a208-4842-817a-dcfb2e9bb817" width="400"> 


* Nivel 2 : Diagrama de Contenedores 

<img src="https://github.com/user-attachments/assets/b6e811c6-0228-41ea-a8db-8fae6c76a762" width="800" />

* Nivel 3 : Componentes Front-End 

<img src="https://github.com/user-attachments/assets/e9c71414-6a0a-494d-b8b5-1a74b534f073" width="500" />


* Nivel 3 : Componentes Back-End (Servicios)

<img src="https://github.com/user-attachments/assets/6864bba3-6aa3-4e70-ae39-1e25086254ac" width="600" />

* Nivel 4 : Hemos usado la herramienta https://www.chatdiagram.com/ para crear los diagramas UML de los componentes del sistema.

<img src="https://github.com/user-attachments/assets/942f14d5-dac9-4712-bbf3-1f3573dde43b" width="600" />

<img src="https://github.com/user-attachments/assets/7f8c52e4-a58c-46f8-8251-65fe1dc8501d" width="600" />

<img src="https://github.com/user-attachments/assets/2939c7e7-645c-4267-964d-b0bea49d2d37" width="600" />

<img src="https://github.com/user-attachments/assets/857d21bd-b4ad-47cd-a58a-dc5dfdc6dd3e" width="600" />

<img src="https://github.com/user-attachments/assets/d0aff561-952a-46bd-a6a8-b67948a78fb5" width="600" />

<img src="https://github.com/user-attachments/assets/2637438a-e3ef-44ca-8cd1-1bf517dbf76f" width="600" />

<img src="https://github.com/user-attachments/assets/f2b00ca9-160a-4aef-8597-6479e12376a8" width="600" />


***

## 2. Diseño de Bajo nivel
### 2.1 Historias de Usuario y Casos de uso

*  La historias de usuario son:

<img src="https://github.com/user-attachments/assets/5250af23-bf67-4cb2-9415-83ad71dafa70" width="700" />

***

* Los casos de uso son:

#### Hacer Solicitud
- **Actor:** Solicitante
- **Descripción:** El solicitante completa y envía un formulario de solicitud para un nuevo proyecto de TI.
- **Precondiciones:** El solicitante está autenticado en el sistema.
- **Flujo principal:**
  1. El solicitante accede a la opción "Hacer Solicitud".
  2. Completa los campos requeridos (nombre, descripción, fecha de presentación, etc.).
  3. Selecciona al promotor correspondiente para avalar la solicitud.
  4. Envia la solicitud.
  5. El sistema confirma que la solicitud ha sido enviada y muestra el estado “pendiente de avalación”.
- **Postcondiciones:** La solicitud se registra y queda pendiente de avalación por el promotor.

#### Avalar Solicitud
- **Actor:** Promotor
- **Descripción:** El promotor visualiza las solicitudes en las que ha sido asignado y decide si avalar o rechazar la solicitud.
- **Precondiciones:** El promotor está autenticado y tiene solicitudes pendientes de avalar.
- **Flujo principal:**
  1. El promotor accede a la lista de solicitudes asignadas a él.
  2. Revisa los detalles de cada solicitud.
  3. Selecciona “Avalar” o “Rechazar” según su criterio.
  4. Si avala, la solicitud pasa al estado “pendiente de evaluación técnica”; si rechaza, el solicitante es notificado.
- **Postcondiciones:** La solicitud es avalada o rechazada, y el solicitante recibe una notificación del cambio de estado.


### Obtener el listado de potenciales promotores

- **Actor**: Solicitantes  
- **Descripción**: El solicitante puede consultar de forma dinámica un listado actualizado de los promotores disponibles para avalar solicitudes de proyectos.  
- **Precondiciones**: El solicitante está autenticado en el sistema.  
- **Flujo principal**:  
  i. El solicitante accede a la opción “Obtener listado de promotores”.  
  ii. El sistema muestra un listado con los nombres, departamentos y áreas de especialización de los promotores habilitados.  
- **Postcondiciones**: El solicitante visualiza el listado actualizado de promotores disponibles para avalar solicitudes.  


#### Evaluación Técnica y Requisitos
- **Actor:** Miembro de la OTP
- **Descripción:** El miembro de la OTP realiza la evaluación técnica de las solicitudes en estado "pendiente de evaluación técnica".
- **Precondiciones:** La solicitud ha sido avalada por el promotor.
- **Flujo principal:**
  1. El miembro de la OTP visualiza las solicitudes en estado “pendiente de evaluación técnica”.
  2. Selecciona una solicitud para evaluar.
  3. Completa la evaluación técnica indicando la idoneidad técnica y los recursos humanos y económicos necesarios.
  4. El sistema guarda la evaluación técnica y actualiza el estado a "evaluación técnica completada".
- **Postcondiciones:** La evaluación técnica es registrada, y el solicitante es notificado.

#### Evaluación Estratégica
- **Actor:** CIO
- **Descripción:** El CIO evalúa estratégicamente las solicitudes para determinar su alineación con los objetivos de la universidad. Si lo considera necesario, puede cancelar la solicitud en este punto en función de su alineación estratégica.
- **Precondiciones:** Que la solicitud esté en espera de evaluación estratégica.
- **Flujo principal:**
  1. El CIO visualiza las solicitudes en estado “pendiente de evaluación estratégica”.
  2. Selecciona una solicitud para evaluar.
  3. Completa la evaluación estratégica en función de la alineación con los objetivos de la universidad.
  4. Si la solicitud no está alineada con los objetivos estratégicos, el CIO puede optar por cancelar la solicitud.
     - El sistema cambia el estado a “cancelada” y notifica al solicitante.
  5. Si la solicitud está alineada estratégicamente, el sistema guarda la evaluación y actualiza el estado a "evaluación estratégica completada".
- **Postcondiciones:** La evaluación estratégica es registrada, y el solicitante recibe una notificación del cambio de estado o de la cancelación de su solicitud, si aplica.

#### Cancelar Proyecto
- **Actor:** CIO
- **Descripción:** El CIO cancela un proyecto en curso si no cumple con los objetivos o ha superado su fecha límite.
- **Precondiciones:** El proyecto está en curso.
- **Flujo principal:**
  1. El CIO selecciona un proyecto en curso.
  2. Accede a la opción “Cancelar Proyecto”.
  3. Confirma la cancelación.
  4. El sistema actualiza el estado a “cancelado” y notifica al solicitante.
- **Postcondiciones:** El proyecto es cancelado y el solicitante recibe una notificación.

#### Priorizar Solicitudes
- **Actor:** CIO
- **Descripción:** El CIO prioriza las solicitudes en estado "pendiente de priorización".
- **Precondiciones:** Las solicitudes deben haber completado la evaluación técnica y estratégica.
- **Flujo principal:**
  1. El CIO visualiza las solicitudes en estado “pendiente de priorización”.
  2. Determina la prioridad en función de la oportunidad estratégica y recursos disponibles.
  3. Registra la prioridad y confirma la acción.
- **Postcondiciones:** Las solicitudes son priorizadas y notificadas al solicitante.

#### Asignar Recursos (Iniciar Proyecto)
- **Actor:** CIO
- **Descripción:** El CIO asigna los recursos necesarios para iniciar un proyecto basado en una solicitud priorizada.
- **Precondiciones:** La solicitud debe estar priorizada.
- **Flujo principal:**
  1. El CIO selecciona una solicitud priorizada.
  2. Asigna los recursos humanos y económicos requeridos.
  3. La solicitud se convierte en un proyecto en ejecución.
  4. El sistema actualiza el estado y notifica al solicitante.
- **Postcondiciones:** La solicitud pasa a ser un proyecto en ejecución.

#### Modificar Recursos
- **Actor:** CIO
- **Descripción:** El CIO ajusta los recursos asignados a un proyecto en curso según las necesidades actuales.
- **Precondiciones:** El proyecto está en ejecución.
- **Flujo principal:**
  1. El CIO selecciona un proyecto en ejecución.
  2. Modifica los recursos humanos y económicos asignados.
  3. Confirma los cambios.
- **Postcondiciones:** Los recursos del proyecto son actualizados en el sistema.

#### Visualizar Estado de la Cartera de Proyectos
- **Actor:** Todos los usuarios
- **Descripción:** Cualquier usuario puede consultar el estado general de la cartera de proyectos.
- **Precondiciones:** El usuario está autenticado en el sistema.
- **Flujo principal:**
  1. El usuario accede a la opción “Visualizar Cartera de Proyectos”.
  2. El sistema muestra el estado global de todos los proyectos.
- **Postcondiciones:** El usuario visualiza el estado general de la cartera de proyectos.

#### Visualizar Estado de un Proyecto
- **Actor:** Todos los usuarios
- **Descripción:** Los usuarios pueden consultar el estado específico de un proyecto.
- **Precondiciones:** El proyecto debe estar registrado en la cartera de proyectos.
- **Flujo principal:**
  1. El usuario selecciona un proyecto de la cartera.
  2. El sistema muestra los detalles y el estado actual del proyecto.
- **Postcondiciones:** El usuario visualiza el estado del proyecto seleccionado. 

***

### 2.2 Diagrama de clases

![Diagrama Conceptual](https://github.com/user-attachments/assets/3cb312ac-31c6-40fe-82d1-d888e6186a32)
### 2.3 Diagramas de secuencia

Para hacer los diagramas de secuencia hemos usado la herramienta  [PlantText](https://www.planttext.com/). 
Hemos realizado solo los diagramas de alguno de los casos de uso mas significativos para no hacer de cada uno. 

* Diagrama Avalar Solicitud
<img src="https://github.com/user-attachments/assets/7f65121b-8344-4fc3-a36f-2a3fbd982056" width="500" /> 

* Diagrama Evaluacion Estratégica
<img src="https://github.com/user-attachments/assets/ebf8ce15-cc6b-482b-85ac-6432f123a4fc" width="500" /> 

* Diagrama Asignar Recursos
<img src="https://github.com/user-attachments/assets/d7ad0d3d-4a62-43c3-bbfc-db50711dd6d9" width="500" /> 

***

### 2.4 Contrato de las operaciones

#### `crearSolicitud(solicitudData)`

- **Responsabilidad:** Crear una nueva solicitud de TI en el sistema cuando el solicitante completa y envía el formulario.
- **Precondiciones:**
  - El solicitante está autenticado.
  - Los datos del formulario están completos y correctos.
- **Postcondiciones:**
  - La solicitud se registra en el sistema con el estado "pendiente de avalación".
  - El sistema notifica al promotor correspondiente.
- **Efectos Colaterales:** La solicitud queda visible para el promotor asignado.

#### `aprobarSolicitud(solicitudId)`

- **Responsabilidad:** Cambiar el estado de una solicitud a "Avalada" si el promotor decide aprobarla.
- **Precondiciones:**
  - El promotor está autenticado y la solicitud está en estado "pendiente de avalación".
- **Postcondiciones:**
  - El estado de la solicitud cambia a "pendiente de evaluación técnica".
  - El solicitante recibe una notificación de que su solicitud ha sido aprobada.
- **Efectos Colaterales:** La solicitud pasa a estar visible para los miembros de la OTP.

#### `rechazarSolicitud(solicitudId)`

- **Responsabilidad:** Cambiar el estado de una solicitud a "Rechazada" si el promotor decide no avalarla.
- **Precondiciones:**
  - El promotor está autenticado y la solicitud está en estado "pendiente de avalación".
- **Postcondiciones:**
  - La solicitud se marca como "Rechazada".
  - El solicitante recibe una notificación del rechazo de su solicitud.
- **Efectos Colaterales:** La solicitud ya no es accesible para la evaluación técnica o estratégica.

#### `evaluarTecnica(solicitudId, evaluacionData)`

- **Responsabilidad:** Registrar la evaluación técnica de una solicitud, indicando la viabilidad técnica y los recursos necesarios.
- **Precondiciones:**
  - La solicitud ha sido aprobada por el promotor y está en estado "pendiente de evaluación técnica".
- **Postcondiciones:**
  - La evaluación técnica se guarda en el sistema y la solicitud se actualiza a "evaluación técnica completada".
  - El solicitante recibe una notificación sobre la finalización de la evaluación técnica.
- **Efectos Colaterales:** La solicitud queda disponible para la evaluación estratégica.

#### `evaluarEstrategia(solicitudId, evaluacionData)`

- **Responsabilidad:** Registrar la evaluación estratégica de una solicitud, evaluando su alineación con los objetivos estratégicos de la universidad. Permitir al CIO cancelar la solicitud si no está alineada estratégicamente.
- **Precondiciones:** La solicitud está en estado "pendiente de evaluación estratégica".
- **Postcondiciones:**
  - Si la solicitud no está alineada, se marca como "Cancelada" y el solicitante es notificado.
  - Si la solicitud está alineada, la evaluación se guarda y la solicitud se actualiza a "evaluación estratégica completada".
  - El solicitante es notificado del resultado de la evaluación estratégica o de la cancelación.
- **Efectos Colaterales:** La solicitud se mueve al siguiente paso del proceso si la evaluación es completada positivamente.

#### `priorizarSolicitud(solicitudId, prioridad)`

- **Responsabilidad:** Asignar una prioridad a una solicitud evaluada técnica y estratégicamente.
- **Precondiciones:**
  - La solicitud ha completado las evaluaciones técnica y estratégica y está en estado "pendiente de priorización".
- **Postcondiciones:**
  - La prioridad se registra en el sistema.
  - El solicitante es notificado de la asignación de la prioridad.
- **Efectos Colaterales:** La solicitud priorizada queda disponible para la asignación de recursos.

#### `asignarRecursos(solicitudId, recursosData)`

- **Responsabilidad:** Asignar los recursos necesarios para convertir una solicitud en un proyecto en ejecución.
- **Precondiciones:**
  - La solicitud ha sido priorizada y está lista para iniciar el proyecto.
- **Postcondiciones:**
  - La solicitud se convierte en un proyecto en ejecución.
  - El estado del proyecto es actualizado a "En ejecución" y el solicitante recibe una notificación.
- **Efectos Colaterales:** El proyecto pasa a estar visible en el sistema de gestión de la cartera de proyectos.

#### `modificarRecursosProyecto(proyectoId, recursosData)`

- **Responsabilidad:** Ajustar los recursos asignados a un proyecto en ejecución según las necesidades actuales.
- **Precondiciones:**
  - El proyecto está en ejecución.
- **Postcondiciones:**
  - Los recursos del proyecto se actualizan en el sistema.
- **Efectos Colaterales:** Los cambios en recursos son reflejados en el sistema y accesibles para el CIO y otros usuarios relevantes.

#### `mostrarEstadoCarteraProyectos()`

- **Responsabilidad:** Permitir a los usuarios consultar el estado general de la cartera de proyectos.
- **Precondiciones:** El usuario está autenticado en el sistema.
- **Postcondiciones:**
  - El sistema muestra la información actualizada de la cartera de proyectos.
- **Efectos Colaterales:** No hay efectos colaterales, ya que se trata de una operación de consulta.

#### `mostrarEstadoProyecto(proyectoId)`

- **Responsabilidad:** Mostrar el estado y los detalles específicos de un proyecto en particular.
- **Precondiciones:** El proyecto está registrado en la cartera de proyectos.
- **Postcondiciones:**
  - El sistema muestra los detalles y el estado actual del proyecto seleccionado.
- **Efectos Colaterales:** No hay efectos colaterales, ya que se trata de una operación de consulta.

#### `enviarNotificación(usuarioId, mensaje)`

- **Responsabilidad:** Enviar notificaciones a los usuarios sobre cambios de estado en sus solicitudes o proyectos.
- **Precondiciones:** Un evento en el sistema requiere notificar al usuario (por ejemplo, cambio de estado de una solicitud o proyecto).
- **Postcondiciones:**
  - El usuario recibe una notificación con el mensaje correspondiente.
- **Efectos Colaterales:** Mejora la comunicación entre el sistema y los usuarios, manteniéndolos informados.


***


### 2.5 Modelo lógico de la base de datos
Para la base de datos, vamos a usar una BD relacional. En nuestro caso haremos uso de mySQL, pues el problema planteado puede resumirse básicamente en realizar un programa de gestión administrativa, cosa que, para obtener una mayor claridad y orden de los datos, será mejor el uso de un modelo relacional:

<img src="https://github.com/user-attachments/assets/00b134e6-1681-4a01-8d52-bd8d4686329d" width="800" />
***

## 3. Componentes de Acción (Servicios)

Los servicios identificados una vez revisados los casos de uso, separado responsabilidades, identificado responsabilidades transversales como las notificaciones y evaluado los cambios de estado de las entidades como las solicitudes y los proyectos, son:

Aquí tienes la información de los servicios actualizada, utilizando el formato especificado para los **Casos de Uso**.

### 3.1 Servicio de Gestión de Solicitudes 
* **Casos de Uso Relacionados:**
   * **Hacer Solicitud:** Crear nuevas solicitudes de proyectos TI.
   * **Avalar Solicitud:** Permitir que un promotor apruebe o rechace una solicitud.
   * **Modificar Estado de Solicitud / Proyecto:** Actualizar el estado de las solicitudes o proyectos según el flujo de trabajo.
   * **Obtener el listado de potenciales promotores** Permitir que el solicitante visualice la lista de promotores actual
* **Responsabilidades:**
   * Permitir a los solicitantes presentar solicitudes de proyectos TI.
   * Gestionar la eliminación de solicitudes que no cumplan los criterios de avalación.
   * Actualizar el estado de las solicitudes y proyectos (e.g., "pendiente de avalación", "pendiente de evaluación técnica").
   * Registrar y gestionar el aval o rechazo de solicitudes por parte de los promotores.
   * Facilitar la visualización de los promotores actuales

### 3.2 Servicio de Notificaciones
* **Casos de Uso Relacionados:**
   * **Enviar Notificación de Cambio de Estado:** Enviar notificaciones automáticas a los usuarios cuando haya un cambio en el estado de la solicitud o el proyecto.
   * **Modificar Estado de Solicitud / Proyecto:** Detectar y notificar cambios en el estado actual de una solicitud o un proyecto.
* **Responsabilidades:**
   * Detectar cambios en el estado de las solicitudes y proyectos.
   * Enviar notificaciones a los solicitantes sobre cambios importantes en sus solicitudes o proyectos para mantenerlos informados del progreso.

### 3.3 Servicio de Evaluación Técnica (OTP)
* **Casos de Uso Relacionados:**
   * **Evaluación Técnica y Requisitos:** Permitir a los miembros de la OTP evaluar la viabilidad técnica de las solicitudes.
* **Responsabilidades:**
   * Registrar y gestionar las evaluaciones técnicas de los proyectos, incluyendo viabilidad técnica, recursos humanos y económicos necesarios.
   * Actualizar el estado de la solicitud a "evaluación técnica completada" una vez que la evaluación técnica haya sido registrada.

### 3.4 Servicio de Evaluación Estratégica (CIO)
* **Casos de Uso Relacionados:**
   * **Evaluación Estratégica:** Permitir al CIO evaluar estratégicamente las solicitudes y cancelar aquellas que no estén alineadas con los objetivos de la universidad.
* **Responsabilidades:**
   * Registrar la evaluación estratégica de cada solicitud.
   * Determinar el alineamiento de la solicitud con los objetivos de la universidad y cancelar aquellas que no cumplan los criterios.
   * Notificar al solicitante sobre el resultado de la evaluación o la cancelación, si corresponde.

### 3.5 Servicio de Priorización de Proyectos (CIO)
* **Casos de Uso Relacionados:**
   * **Priorizar Solicitudes:** Establecer la prioridad de las solicitudes en función de los recursos disponibles, evaluación técnica y alineación estratégica.
* **Responsabilidades:**
   * Asignar prioridades a las solicitudes de proyectos en función de su evaluación técnica y estratégica.
   * Gestionar la lista de prioridades de proyectos para facilitar la toma de decisiones sobre cuáles proyectos ejecutar primero.
   * Notificar al solicitante sobre la prioridad asignada a su solicitud.

### 3.6 Servicio de Gestión de Proyectos
* **Casos de Uso Relacionados:**
   * **Visualizar Estado de la Cartera de Proyectos:** Mostrar el estado general de todos los proyectos en la cartera.
   * **Visualizar Estado de un Proyecto:** Permitir a los usuarios ver el estado de una solicitud o proyecto específico.
   * **Modificar Recursos:** Permitir al CIO ajustar los recursos asignados (humanos o financieros) a un proyecto en curso.
   * **Asignar Recursos** El CIO asigna los recursos necesarios para iniciar un proyecto basado en una solicitud priorizada..
* **Responsabilidades:**
   * Gestionar el estado y los detalles de los proyectos en la cartera, asegurando visibilidad y trazabilidad de cada uno.
   * Permitir al CIO modificar los recursos asignados a cada proyecto en función de las necesidades actuales.
   * Facilitar la visualización del estado de la cartera de proyectos a todos los usuarios y permitir la consulta específica de proyectos.

### 3.7 Servicio de Autenticación y Control de Acceso
* **Casos de Uso Relacionados:**
   * **Autenticar Usuarios:** Autenticar a los usuarios antes de que accedan a las funcionalidades del sistema.
* **Responsabilidades:**
   * Validar las credenciales de los usuarios para garantizar el acceso seguro.
   * Gestionar el control de acceso en función de los roles de los usuarios (Interesado, Promotor, CIO, OTP) para limitar el acceso a funcionalidades específicas según los permisos de cada rol.

## 4. Procesos de Negocio

Para modelar los procesos de negocio hemos usado la herramienta de [Camunda Modeler](https://camunda.com/download/modeler/). Hemos realizado un diagrama BPMN: 

<img src="https://github.com/user-attachments/assets/81a6e751-cc7a-4848-89be-1c64832bc9ba" width="800" />
