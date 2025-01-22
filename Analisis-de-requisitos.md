## 1. Objetivos de Negocio 

La Universidad de Cádiz quiere gestionar de manera eficiente y 
alineada con la estrategia institucional todos los proyectos 
tecnológicos que se llevan a cabo en la universidad. 

## 2. Objetivos del Sistema 

Desarrollo de un sistema web para la gestión anual de la 
cartera de proyectos TI en la Universidad de Cádiz. 

Proporcionar un front-office para los interesados donde: 

* El sistema permitirá a los interesados solicitar proyectos de TI. Los promotores se
encargarán de avalar las propuestas presentadas. 
* La aplicación, además de permitir presentar las propuestas, notificará los cambios de
estado tanto de la solicitud y, en su caso, de los proyectos admitidos. 
* Además, cualquier usuario podrá acceder a una web con información sobre el estado actual de la
cartera y el estado de todos los proyectos registrados.

Proporcionar un back-office para el CIO y la OTP: 

* El CIO - Chief Information Officer (e.g. Vicerrector de Transformación Digital) será el
responsable de valorar el alineamiento estratégico de los proyectos con respecto a la
estrategia global de la Universidad.
* Por otro lado, los miembros de la Oficina Técnica de Proyectos (v.g. técnicos del Área de
Sistemas Informáticos) serán los encargados de valorar la idoneidad técnica de las
diferentes alternativas posibles para el proyecto y la estimación de recursos necesarias.
Para ello se utilizarán rúbricas parametrizables. 
* El sistema asistirá a al CIO a realizar la priorización en base a la oportunidad estratégica,
idoneidad técnica y recursos (humanos y económicos) disponibles. También permitirá
gestionar el grado de avance de los proyectos

***

## 3. Requisitos 
### 3.1 Funcionales

* Agregar solicitud 
   - El sistema agrega una solicitud TI cuando el solicitante rellena correctamente el formulario.
* Modificar solicitud  
   - El sistema modifica el estado de una solicitud para que sea acorde al estado actual, para definir su prioridad por el CIO o porque se deban corregir otros datos que sean incorrectos. 
* Eliminar solicitud  
   - El sistema elimina solicitudes cuando bien el promotor no avale aquellas que no cumplan con los criterios básicos  
o bien el CIO cancele aquellas que decida que no son acordes al plan estratégico de la universidad.
* Mostrar solicitud
   - El sistema muestra los datos de una solicitud.
* Agregar proyecto
   - El sistema agrega un proyecto elegido por el CIO.
* Eliminar proyecto
   - El sistema elimina un proyecto en su implantación que el CIO considere que no cumple con los objetivos previstos 
o porque haya superado su fecha límite.
* Mostrar proyecto
   - El sistema muestra los datos de un proyecto.
* Modificar proyecto
   - El sistema modifica modifica los recursos de un proyecto según las indicaciones del CIO.
* Agregar evaluación técnica  
   - El sistema registra la idoneidad técnica de la solicitud y la estimación de los recursos económicos y humanos necesarios.
* Mostrar evaluación técnica
   - El sistema muestra los datos de la evaluación técnica de la OTP para que pueda ser visualizada por el CIO o el solicitante.
* Agregar evaluación estratégica  
   - El sistema registra la evaluación estratégica realizada por el CIO para una solicitud basada en la alineación con los objetivos estratégicos de la universidad.
* Mostrar evaluación estratégica
   - El sistema muestra los datos de la evaluación estratégica del CIO para que pueda ser visualizada por el CIO o el solicitante.
* Autenticar usuarios 
   - El sistema autentica a los usuarios al sistema según sus roles (solicitantes, promotores, evaluadores, CIO).
* Enviar notificación
   - El sistema notifica a los solicitantes de los cambios de estado de sus proyectos y solicitudes.
* Mostrar promotores
   - El sistema obtendrá de forma dinámica el listado de potenciales promotores.

### 3.2 Reglas de negocio

* Una solicitud necesita ser avalada por un promotor para proceder a su evaluación técnica y su evaluación estratégica. 
* Una solicitud necesita tener su evaluación técnica y estratégica para poder proceder a su priorización.
* Una solicitud solo puede ser avalada por el promotor indicado en dicha solicitud.
* Una solicitud necesita haber sido evaluada tecnicamente para proceder a su evaluación estratégica
* Los únicos roles que pueden eliminar una solicitud son el promotor y el CIO.
* Los únicos que pueden visualizar los detalles de una evaluación técnica o estratégica de una solicitud son el propio solicitante y el CIO.
* El único rol que puede crear, eliminar y modificar un proyecto es el CIO.
* Si un proyecto no está finalizado para su fecha límite es eliminado.
* Un proyecto necesita haber cumplido con sus objetivos para ser finalizado.
* El solicitante debe ser notificado de cada cambio en sus solicitudes o proyectos.
* Todos los usuarios deben poder visualizar el estado de la cartera de proyectos.
* Los usuarios mediante el mecanismo de autenticación solo deben ser capaces de acceder a las funcionalidades de su rol.
* El CIO debe realizar la priorización de los proyectos en base a la oportunidad estratégica, la idoneidad técnica y los recursos (humanos y económicos) disponibles.
* Los promotores son seleccionados de la lista actual de promotores de la UCA.

### 3.3 De Tecnología

* Java 17/21 
* Spring Framework 6 
*  Vaadin 24 

### 3.4 De Información

* **Solicitud**: Las solicitudes incluirán información como nombre del proyecto propuesto, descripción, fecha de presentación, estado actual (pendiente avalación, pendiente evaluación, pendiente priorización), fecha de funcionamiento, promotor que debe avalarla, la importancia para el promotor etc...
* **Proyecto**: Son las solicitudes que han comenzado su ejecución una vez se les ha asignado recursos, el sistema debe almacenar información de los proyectos como nombre, descripción, estado actual, recursos asignados (humanos y financieros), fecha de inicio , objetivos, etc...
* **Evaluacion Técnica**: La evaluación contendrá datos como la descripción, la idoneidad técnica, recursos humanos y económicos estimados.
* **Evaluacion Estratégica**: La evaluación contendrá datos como la descripción y alineamiento estratégico.
* **Usuario**: Contendran información como el nombre, rol, usuario y contraseña.

### 3.5 No funcionales

Aquí están los que hemos considerado que son mas relevantes para nuestro sistema.

* **Rendimiento**: El tiempo de respuesta no debe superar los 2 segundos para mostrar laas solicitudes, proyectos, etc...
* **Escalabilidad**: El sistema debe ser capaz de soportar múltiples usuarios simultáneamente, sin degradar el rendimiento, dado que varios usuarios pueden acceder al sistema a la vez.
* **Seguridad**: El sistema debe incluir autenticación y autorización de usuarios para que cada rol pueda acceder solo a sus respectivas funciones.
* **Usabilidad**: La web debe ser sencilla de usar, intuitiva y de fácil aprendizaje para garantizar una experiencia cómoda a los usuarios.
* **Accesibilidad**: La web debe ser accesible para usuarios como capacidades limitadas.

***

## 4. Técnica captación requisitos usada

Los requisitos se han captado gracias a la información aportada por el profesorado y las preguntas realizadas a este. 

## 5. Técnica definición requisitos usada

Para definir los requisitos hemos usado distintas herramientas para tener distintos enfoques que puedan aportar varias formas de entender el sistema para facilitar su comprensión:

* Lenguaje Natural.
* Casos de Uso, los cuales vienen especificados en el diseño de bajo nivel.
* Historias de Usuario, los cuales vienen especificados en el diseño de bajo nivel.

## 6. Técnica modelado requisitos usada

Hemos usado la herramienta de modelado Draw.io para hacer el modelado usando UML. 

## 7. Bocetos de las pantallas principales

Hemos realizado algunos bocetos (wireframes) con la herramienta Balsamiq para ir plasmando como podría lucir la app web:

- Pantalla bienvenida. 

<img src="https://github.com/user-attachments/assets/106bd1c2-5f54-4057-bc9e-a8b6139bef49" width="600" />

- Pantalla login.

<img src="https://github.com/user-attachments/assets/bb2596db-5430-40b4-bccc-4cd1ec0b8cde" width="600" />

- Pantallas del formulario de la solicitud.

<img src="https://github.com/user-attachments/assets/d0bb5a5d-47ee-40dd-8a89-ab1bc86b5af8" width="600" />
  
<img src="https://github.com/user-attachments/assets/cf9d2fc7-6c6c-46fa-b7bf-14721b98bd9f" width="600" />
  
<img src="https://github.com/user-attachments/assets/bb4fc250-f656-4131-a866-24f0aac0257c" width="600" />  

- Pantalla de Evaluación Técnica.

<img src="https://github.com/user-attachments/assets/480874af-d381-4a88-93a3-edd9fe0cd7cc" width="600" />

