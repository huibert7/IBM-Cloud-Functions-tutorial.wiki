# Desarrollo de una aplicación web usando microservicios implementados como FaaS (Serverless) en IBM Cloud
## Introducción
### ¿Qué son los MicroServicios?
Las primeras aplicaciones eran monolíticas. Toda la funcionalidad de la aplicación estaba contenida en un único programa. Esto generaba muchos problemas, las aplicaciones eran complejas de mantener, probar y documentar. Este problema quedó patente en los años 90 y se buscó romper esos monolitos y pasar a un modelo de componentes, los cuales podían ejecutarse en distintas máquinas, usando la red para comunicarse. La primera tecnología exitosa fue CORBA, presentada en 1991. Sin embargo, la adopción de CORBA fue limitada porque aunque era un estándar abierto, requería del uso de un broker propietario para conectar los distintos componentes.

En el 2001 surgen los servicios SOAP, basados en el intercambio de archivos XML. Se trata de una tecnología desarrollada por IBM, Microsoft y SAP, cuyo principal objetivo era poder hacer comunicar componentes que residían en distintas plataformas de cómputo con distintas arquitecturas de hardware (mainframe, iSeries, RISC e Intel) y sistemas operativos (z/OS, OS/400, UNIX, Linux y Windows). La principal innovación fue que ya no se requería un broker para intercambiar mensajes punto a punto y esto facilitaba la interconexión de sistemas diversos.

El uso de los servicios SOAP fue muy popular hasta bien entrada la década de los 2010, sin embargo, mucha gente criticaba la complejidad de los mismos y el tamaño de los mensajes que se tenían que intercambiar. El resultado es que el uso de XML y de los servicios SOAP empezó a decaer y fue reemplazado por los servicios REST (REpresentational State Transfer) usando mensajes en formato JSON (JavaScript Object Notation).

Los servicios REST se usaron inicialmente para exponer APIs que fueran fácilmente consumibles desde cualquier aplicación multicanal. Sin embargo, rápidamente se descubrió que los microservicios podían ayudar a una aplicación a escalar de forma casi lineal, usando una plataforma de orquestación de contenedores como es Kubernetes u OpenShift de Red Hat. Actualmente, las aplicaciones Cloud-native, diseñadas específicamente para poder escalar en plataformas de nube, se diseñan utilizando una arquitectura de microservicios, en la que los servicios REST ya no se usan solo para exponer APIs, sino para implementar toda la lógica de negocios de la aplicación.

Actualmente se suelen ejecutar los microservicios en contenedores, corriendo sobre runtimes ligeros como Node.js o application servers muy eficientes como OpenLiberty, WAS Liberty o JBoss. Esos contenedores son administrados por una plataforma de orquestación de contenedores como Kubernetes u OpenShift, escalando de forma automática el número de instancias del pod, dependiendo de la demanda.

### ¿Qué es FaaS o Serverless?
Para aquellos que quieren desarrollar microservicios en la nube sin necesidad de tener que administrar un cluster de Kubernetes, existe otra opción. Todos los proveedores de nube (IBM, AWS, GCP, Azure, etc.) suelen ofrecer una plataforma de FaaS (Function as a Service) que permite crear microservicios de forma sencilla, sin necesidad de administrar servidores y preocuparse de cómo funciona la plataforma. Por este motivo, FaaS también se conoce como Serverless. No es que no necesitemos servidores, sino que no necesitamos preocuparnos de cómo se administra la infraestructura, solo debemos proveer el código.

En un esquema de Serverless, el desarrollador provee el código del microservicio. Cuando una aplicación invoca el servicio, la plataforma levanta una instancia y atiende la solicitud. Después de un tiempo, si no llegan más solicitudes, los recursos se liberan. Lo más interesante de este esquema es que solo se paga por los recursos utilizados en cada invocación del servicio. Para aplicaciones que no son muy utilizadas, esto permite reducir ls costos de infraestructura de forma significativa. Sin embargo, para aplicaciones de muy alto volumen, suele ser más rentable administrar su propia infraestructura de FaaS sobre su propio cluster de Kubernetes (usando por ejemplo Apache OpenWhisk). Sea cual sea su caso de uso, es importante entender como funciona FaaS porque todo indica que se trata del futuro de los microservicios.

### IBM Cloud
IBM Cloud es la plataforma PaaS (Platform as a Service) de IBM. Con IBM Cloud es posible crear todo tipo de aplicaciones (web, móviles o de big data) sin necesidad de tener que invertir de antemano en infraestructura, ya sea de hardware o de software. Con los múltiples servicios que esta plataforma ofrece a los desarrolladores (bases de datos, colas de mensajes, notificaciones, etc.), se pueden crear todo tipo de aplicaciones, desde las más sencillas hasta las más complejas.

IBM Cloud también provee una plataforma de FaaS llamada IBM Cloud Functions, la cual es conceptualmente similar a ofrecimientos de AWS (Lambda), Google (Cloud Functions) o Azure (Azure functions). Sin embargo, hay diferencias, tanto a nivel de los lenguajes soportados (por ejemplo IBM es el único en soportar Swift como lenguaje de programación), de performance o de uso de la plataforma (les dejo la responsabilidad de comparar la nube de IBM con las de sus competidores, pero pueden llevarse sorpresas).

## Nuestro proyecto
En este proyecto crearemos una sencilla aplicación web que nos permitirá convertir números decimales en números romanos y vice-versa. Usaremos microservicios para realizar la conversión de los datos. Crearemos dos versiones de los microservicios, una en JavaScript y otra en Swift 4.2 para ver cómo se pueden usar distintos lenguajes de programación para obtener el mismo resultado y analizar las diferencias entre las dos versiones.

### Creación de una cuenta en IBM Cloud
Para empezar a desarrollar su primer proyecto sobre IBM Cloud conéctese a http://cloud.ibm.com/login

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/1. Login.png|alt=Login]]

Si aún no tiene un ID de IBM, como parte del proceso de registro deberá obtener uno, el cual le servirá para poder acceder a su cuenta de IBM Cloud. Además de ser un requisito para poder usar la plataforma PaaS, tener un ID de IBM le permitirá realizar otras operaciones en el sitio web de IBM como por ejemplo obtener white papers, descargar software de evaluación de IBM o participar en los foros de discusión de IBM developerWorks (http://www.ibm.com/ developerworks), un sitio web que es una mina de oro para desarrolladores.

Si ya tiene un ID de IBM, puede usarlo para solicitar su cuenta de evaluación y una vez completado el proceso podrá usar el servicio con el ID de IBM que ya tenía.

Para obtener su ID de IBM, pulse el siguiente botón:

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/2. Create Account.png|alt=Create Account]]

A continuación le aparecerá la siguiente forma, la cual deberá rellenar para poder obtener su ID de IBM y poder empezar a trabajar.

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/3. Registration.png|alt=Registration]]

Primero rellene los datos de su correo electrónico y valídelo. Posteriormente rellene los datos de la forma y pulse el siguiente botón:

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/4. Create Account.png|alt=Create Account]]

A continuación, IBM le mandará un correo electrónico a la dirección que proporcionó. Lea el correo y siga las instrucciones para terminar el proceso de registro. Ya está listo para empezar a usar la plataforma PaaS de IBM.

### Nuestro primer microservicios en Swift

Una vez que se haya autentificado en la página dee IBM Cloud, lo primero que verá es el Dashboard. En esta página se muestra toda la información importante acerca de su espacio de trabajo en la nube. Como apenas estamos empezados, de momento no va a ver mucha información, pero si ya tuviera varias aplicaciones corriendo sobre la nube, en esta página tendría información al respecto.

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/5. Dashboard.png|alt=Dashboard]]

Nuestro primer paso va a ser crear una IBM Cloud Function. Para ello, vamos a pulsar el botón "Create resource"

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/6. Create resource.png|alt=Create resource]]

Esto nos va a llevar al catálogo de recursos que se pueden crear en IBM Cloud. Existe una gran variedad de recursos en este catálogo, que van desde servidores bare-betal a instancias de base de datos administradas por IBM. Si no conoce el ofrecimiento de IBM en la nube, este puede ser un buen momento para ver todos los ofrecimientos existentes.

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/7. Services Catalog.png|alt=Services Catalog]]

Seleccione "Compute" en la barra de la izquierda y navegue en la página hasta encontrar el ofrecimiento "Functions"

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/8. Compute.png|alt=Compute]]

Haga clic sobre el recurso "Functions".

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/9. Functions.png|alt=Functions]]

Esto nos lleva a la página principal de IBM Cloud Functions, que es donde nosotros podemos crear y administrar nuestras funciones.

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/10. IBM Cloud Functions.png|alt=IBM Cloud Functions]]

Ya estamos listos para poder crear nuestra primera función. Simplemente pulse el botón "Start Creating"

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/11. Start Creating.png|alt=Start Creating]]

Indique el tipo de función que quiere crear.

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/12. Create.png|alt=Create]]

En este ejercicio vamos a crear acciones. Pulse la opción "Actions"

[[https://github.com/huibert7/IBM-Cloud-Functions-tutorial/blob/master/Documentation/Images/12. Create Action.png|alt=Create Action]]

