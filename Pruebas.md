# Pruebas en el proyecto

Durante el desarrollo del proyecto, se llevaron a cabo pruebas exhaustivas para garantizar la funcionalidad y la estabilidad de cada componente. A continuación, se detalla cómo diseñamos y ejecutamos las pruebas más importantes del sistema. (esto son los test que hemos decidido hacer. Para el sistema completo, se ha probado directamente con los datos que pasa la vista):

1. Pruebas Unitarias

Las pruebas unitarias se centraron en validar la lógica de negocio de los servicios principales, como los relacionados con la gestión de usuarios, solicitudes y evaluaciones. Para ello:

   - Framework utilizado: Usamos JUnit 5 como marco de pruebas principal, aprovechando su capacidad para estructurar tests y ejecutar casos de prueba individuales.
   - Mocks: Utilizamos Mockito para simular dependencias externas como repositorios y servicios secundarios. Esto nos permitió centrarnos exclusivamente en la lógica del servicio bajo prueba.
    Pruebas específicas:
        * UsuarioService: Verificamos la correcta creación, verificación y autenticación de usuarios, incluyendo validaciones como la duplicidad de correos o la expiración de códigos de verificación.
*         SolicitudService: Probamos la creación de solicitudes, la asignación de promotores y los cambios de estado, asegurándonos de que las notificaciones se enviaran correctamente.
*         EvaluacionEstrategicaService y EvaluacionTecnicaService: Validamos que las evaluaciones fueran registradas correctamente, se actualizaran los estados de las solicitudes y se enviaran notificaciones al usuario correspondiente.


2. Pruebas de Integración

Las pruebas de integración verificaron que los diferentes componentes del sistema (controladores, servicios, y repositorios) trabajaran juntos de forma coherente.

    - Base de datos embebida: Usamos H2 Database para emular la base de datos MySQL en un entorno de pruebas. Esto permitió realizar pruebas en un entorno controlado sin alterar los datos de producción.
    - Test de controladores: Usamos MockMvc para simular peticiones HTTP a los endpoints y verificar las respuestas esperadas. Por ejemplo:
        * Verificamos que los usuarios no autenticados no pudieran acceder a rutas protegidas.
*         Probamos que las solicitudes creadas a través del controlador se almacenaran correctamente en la base de datos simulada.
3. Pruebas Funcionales

Se probaron casos de uso reales para asegurarnos de que el sistema cumpliera con los requisitos funcionales.

    - Pruebas manuales:
        Realizamos pruebas de extremo a extremo desde la creación de un usuario, la verificación de su cuenta, hasta la creación de solicitudes y su evaluación.
    - Pruebas automatizadas:
        Configuramos pruebas para flujos completos, como el registro de usuarios, validación de correos electrónicos y recuperación de evaluaciones técnicas

