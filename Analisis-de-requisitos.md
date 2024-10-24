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
   - Permitir a los interesados solicitar proyectos TI para gestionar eficientemente la cartera de proyectos de la universidad.
* Agregar avalación (Promotor) 
   - Garantizar que los proyectos propuestos cumplen con los requisitos iniciales antes de ser evaluados por el CIO y la OTP.
* Eliminar solicitud (Promotor) 
   - Filtrar proyectos que no cumplan con los criterios básicos antes de continuar con su evaluación técnica y estratégica.
* Enviar notificación avance proyecto 
   - Mantener a los interesados informados sobre el estado de sus solicitudes y fomentar la transparencia en el proceso de gestión de proyectos.
* Agregar Idoneidad Técnica (OTP) 
   - Asegurar que los proyectos propuestos son viables desde el punto de vista técnico.
* Agregar evaluación (CIO) 
   - Evaluar la alineación de los proyectos con los objetivos estratégicos de la universidad.
* Agregar prioridad (CIO) 
   - Establecer un orden de ejecución para los proyectos basándose en su alineación estratégica, idoneidad técnica, y recursos disponibles.
* Mostrar cartera de proyectos 
   - Ofrecer acceso a los usuarios para visualizar el estado global de los proyectos y la cartera de proyectos.
* Mostrar proyecto específico 
   - Permitir a los interesados y evaluadores ver el estado detallado de un proyecto en particular.
* Modificar recursos del proyecto 
   - Distribuir recursos humanos y económicos a los proyectos según las prioridades y disponibilidad.
* Autenticar usuarios 
   - Definir y controlar el acceso de usuarios al sistema según sus roles (interesados, promotores, evaluadores, CIO).
* Modificar estado proyecto a finalizado 
   - Registrar y almacenar los proyectos finalizados para su consulta histórica y seguimiento posterior.
* Mostrar Historial de Cambios en Proyecto 
   - Mantener un registro de todas las modificaciones realizadas en los proyectos para asegurar la trazabilidad y responsabilidad.
* Mostrar Evaluaciones de Proyecto 
   - Permitir la revisión de las evaluaciones técnicas y estratégicas realizadas sobre un proyecto por la OTP y el CIO.
### 3.2 Reglas de negocio

* Un proyecto solo puede ser evaluado por el CIO y la OTP si ha sido previamente avalado por al menos un promotor. 
* Un proyecto debe tener tanto una evaluación técnica por parte de la OTP como una evaluación estratégica por parte del CIO para pasar a la fase de priorización. 
* El sistema debe permitir que las evaluaciones técnicas se basen en criterios predefinidos sobre calidad del producto, mantenibilidad, portabilidad y soporte​(Criterios-de-valoracion). 
* El CIO debe priorizar los proyectos en función de la alineación estratégica con los objetivos institucionales y la disponibilidad de recursos​(Criterios-de-valoracion). 
* Los interesados deben recibir notificaciones en tiempo real sobre cualquier cambio en el estado de sus proyectos o solicitudes. 

### 3.3 De Tecnología

* Java 17/21 
* Spring Framework 6 
*  Vaadin 24 

### 3.4 De Información

* **Solicitudes**: Las solicitudes incluirán información como nombre del proyecto propuesto, descripción, fecha de presentación, estado actual (pendiente, avalada, rechazada), y los promotores que han dado el aval.
* **Proyectos**: El sistema debe almacenar información de los proyectos como nombre, descripción, estado actual, recursos asignados (humanos y financieros), fechas de inicio y fin, y alineación con los objetivos estratégicos.
* **Evaluaciones**: Las evaluaciones contendrán datos como el puntaje técnico otorgado por la OTP y el puntaje estratégico otorgado por el CIO, así como notas sobre riesgos, beneficios, e impacto​(Criterios-de-valoracion).
* **Historial de estados**: El sistema mantendrá un registro completo del ciclo de vida de cada proyecto, desde su presentación como solicitud hasta su finalización, con fechas clave y cambios de estado.

### 3.5 No funcionales

* **Rendimiento**: El tiempo de respuesta no debe superar los 2 segundos para cargar la lista de proyectos o solicitudes en condiciones normales de operación. 
* **Escalabilidad**: El sistema debe ser capaz de soportar múltiples usuarios simultáneamente, sin degradar el rendimiento, dado que varios interesados, evaluadores y administradores accederán al sistema a la vez.
* **Seguridad**: El sistema debe incluir autenticación y autorización de usuarios para que cada rol pueda acceder solo a sus respectivas funciones.
* **Compatibilidad**: El sistema debe ser accesible desde navegadores web modernos y dispositivos móviles.
* **Usabilidad**: La web debe ser sencilla de usar, intuitiva y de fácil aprendizaje para garantizar una experiencia cómoda a los usuarios.
* **Accesibilidad**: La web debe ser accesible para usuarios como capacidades limitadas.

***

## 4. Técnica captación requisitos usada

Los requisitos se han captado gracias a la información aportada por el profesorado y las preguntas realizadas a este. 

## 5. Técnica definición requisitos usada

Para definir los requisitos hemos usado distintas herramientas para tener distintos enfoques que puedan aportar varias formas de entender el sistema para facilitar su comprensión:

* Lenguaje Natural.
* Casos de Uso.
* Historias de Usuario.

El enlace a la definición de los requisitos usando estas herramientas está aqui: [Definición de Requisitos](https://drive.google.com/file/d/147azp5bEAq6h1vQrJwXu-KWr9iFA7mX9/view?usp=sharing)

## 6. Técnica modelado requisitos usada

Hemos usado la herramienta de modelado Draw.io para hacer el modelado usando UML. 

El modelo es el siguiente: [Diagrama UML](https://drive.google.com/file/d/1Qger2HoW92goefFdjNxo2i5Qxy8BNOFP/view?usp=sharing)