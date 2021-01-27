# Coffaine - Microservicio de usuarios

## El nivel de acabado al que se presentan

Nivel hasta 10 puntos.

## Justificación de cómo han ido consiguiendo cada uno de los requisitos del microservicio

<ins>Requisitos del microservicio básico:</ins>

1. **El backend debe ser una API REST tal como se ha visto en clase implementando al menos los métodos GET, POST, PUT y DELETE y devolviendo un conjunto de códigos de estado adecuado.**

Al entrar en http://coffaine-users.herokuapp.com/api-docs, se puede observar la definición del API REST con los métodos GET, POST, PUT y DELETE implementados en los recursos acordados tras el análisis de requisitos. Se pueden observar también los códigos de estado que puede devolver cada método y los motivos por los que son devueltos.

2. **Debe tener un frontend que permita hacer todas las operaciones de la API (este frontend puede ser individual o estar integrado con el resto de frontends).**

Hemos creado un frontend común para el proyecto, disponible en http://coffaine.herokuapp.com/. El repositorio de dicho frontend está en https://github.com/Proyecto-FIS/frontend. En la carpeta src/components, existe una carpeta por cada microservicio con los componentes desarrollados por cada pareja para su microservicio, así como una carpeta Common con los componentes compartidos por el resto de la aplicación.

3. **Debe estar desplegado en la nube y ser accesible en una URL.**

Este microservicio puede accederse mediante la siguiente URL: http://coffaine-users.herokuapp.com/. El despliegue se ha realizado en Heroku utilizando una imagen Docker del microservicio.

4. **La API que gestione el recurso también debe ser accesible en una dirección bien versionada.**

Para acceder a la API debe añadirse lo siguiente a la URL anterior: /api/v1/[nombre del recurso].

Por ejemplo: http://coffaine-users.herokuapp.com/api/v1/toasters devuelve el conjunto de todos los tostadores.

5. **Se debe tener una documentación de todas las operaciones de la API incluyendo las posibles peticiones y las respuestas recibidas.**

Se ha documentado el API del microservicio usando Swagger. Puede consultarse aquí: http://coffaine-users.herokuapp.com/api-docs

6. **Debe tener persistencia utilizando MongoDB**

El microservicio usa MongoDB para la persistencia de datos. Usamos el ORM Mongoose para acceder a la misma. Los detalles para su conexión están en variables de entorno. En producción estamos usando MongoDB Atlas para montar un pequeño cluster para la persistencia de los datos y aumentar la disponibilidad de los mismos.

7. **Utilizar gestión del código fuente y mecanismos de integración continua: El código debe estar subido a un repositorio de Github siguiendo Github flow; el código debe compilarse y probarse automáticamente usando Travis.ci en cada commit**

Para gestionar el código fuente, usamos git y GitHub para el almacenamiento del código en la nube. La URL del repositorio es la siguiente: https://github.com/Proyecto-FIS/users, y estamos usando GitHub Actions para montar el sistema de integración continua, donde ejecutamos los test previos a la aceptación de cualquier Pull Request, y además tenemos automatizado el despliegue en Heroku. Esto se puede observar en la siguiente carpeta: https://github.com/Proyecto-FIS/users/tree/main/.github/workflows

Como prácticas de gestión de ramas usamos GitHub flow, por lo que creamos una rama por cada nueva feature y antes de fusionar con main es necesario realizar un Pull Request con la revisión positiva del código por algún miembro del equipo.

8. **Debe haber definida una imagen Docker del proyecto**

La imagen Docker del microservicio está disponible aquí: [https://github.com/Proyecto-FIS/users/blob/main/Dockerfile](https://github.com/Proyecto-FIS/users/blob/main/Dockerfile)

9. **Debe haber pruebas unitarias implementadas en Javascript para el código del backend utilizando Jest (el usado en los ejercicios) o Mocha y Chai o  similar. Como norma general debe haber tests para todas las funciones no triviales de la aplicación. Probando tanto escenarios positivos como negativos.**

Para los test, hemos utilizado Jest como test runner, y Supertest para los test de integración y end-to-end. Los test están disponibles aquí: https://github.com/Proyecto-FIS/users/tree/main/tests. Como se puede observar en estos test, se prueban tanto escenarios positivos como negativos, a fin de que los test aporten utilidad a largo plazo.

10. **Debe haber pruebas de integración con la base de datos.**

En este enlace (https://github.com/Proyecto-FIS/users/tree/main/tests/integration) se pueden ver los test de integración con la base de datos.

11. **Debe tener un mecanismo de autenticación en la API**

La autenticación de los usuarios se ha realizado con un sistema de tokens. Para ello hacemos uso de un sistema de autenticación avanzado con JWT (JSON Web Tokens). Además, para facilitar la autenticación al resto de microservicios, hemos dotado a nuestra API de un método público que permite validar los tokens.

<ins>Requisitos del microservicio avanzado (para los 10 puntos son necesarias 8 características)</ins>

1. **Implementar un frontend con rutas y navegación**

Como se puede observan en https://github.com/Proyecto-FIS/frontend/blob/main/src/index.js, estamos usando react-router para implementar un sistema de rutas en el frontend.

2. **Implementación de pruebas en la interfaz de usuario**

Bajo la carpeta __tests__ de cada subcarpeta contenida en el código del frontend (https://github.com/Proyecto-FIS/frontend/tree/main/src) tenemos test unitarios de todos los componentes, servicios y utilidades realizados para el frontend correspondiente a este microservicio.

Las llamadas a la API, Redux y el LocalStorage son mockeadas. Además, no solo comprobamos el renderizado correcto de los componentes sino también su respuesta a eventos del usuario.

3. **Consumo de algún API externa (distinta de las de los grupos de práctica).**
Con el objetivo de que los usuarios puedan añadir una imagen de perfil y generar una imagen de gatitos o cafés cuando no aporten una imagen propia, hemos utilizado 3 apis externas placekitten y alex.coffee para generar las imágenes aleatorias y amazón S3 para almacenar dichas imágenes, la utilización de estos servicios puede verse en https://github.com/Proyecto-FIS/users/blob/main/controllers, en los métodos POST y PUT tanto de customers como de toasters.

4. **Uso de redux como forma de gestionar el estado de los componentes de React en el frontend.**

Como se puede observar en https://github.com/Proyecto-FIS/frontend/tree/main/src/redux, tenemos una store de redux definida, así como un conjunto de reducers y acciones para facilitar la gestión dinámica de los datos de la aplicación.

5. **Añadir validación no trivial a los formularios del frontend.**

Tenemos una serie de validadores definidos en la siguiente URL: https://github.com/Proyecto-FIS/frontend/blob/main/src/utils/Validators.js, donde un método de validación no trivial es usando expresiones regulares.

Un ejemplo de un componente correspondiente a este microservicio con un formulario que usa validación reactiva es el siguiente: https://github.com/Proyecto-FIS/frontend/blob/main/src/routes/RegisterCustomer.js

En el ejemplo anterior, se pueden observar los validadores usados en cada uno de los campos del formulario, así como el tratamiento de los errores y la prevención de enviar el formulario si hay errores de validación en el mismo.

6. **Uso de Mongoose para validar los objetos antes de almacenarlos en la base de datos.**

Si miramos los ficheros de modelos del microservicio (https://github.com/Proyecto-FIS/users/tree/main/models) los campos de cada modelo presentan validación de datos en su definición.

7. **Tener el API REST documentado con Swagger.**

Puede consultarse aquí: http://coffaine-users.herokuapp.com/api-docs

8. **Implementación de un mecanismo de autenticación más completo.**

Para la autenticación de los usuarios hacemos uso de un sistema de autenticación avanzado mediante tokens, para ello nos hemos ayudado de la librería JWT (JSON Web Tokens).

9. **Utilizar algún otro tipo de almacenamiento de datos en cloud como Amazon S3**

Con el objetivo de que los usuarios puedan añadir una imagen de perfil cuando se registran en el sistema, hemos utilizado un almacenamiento de datos en la nube, en concreto, Amazon Simple Storage Service (Amazon S3). Para ello hemos utlizado el SDK que nos proveen, la utilización de estos servicios se pueden ver en [https://github.com/Proyecto-FIS/users/blob/main/controllers](https://github.com/Proyecto-FIS/users/blob/main/controllers/customer_controller.js), en los métodos PUT y POST tanto de customers como de toasters.


<ins>Requisitos de la aplicación basada en microservicios básica (solo hay 1 requisito)</ins>

1. **Interacción completa entre todos los microservicios de la aplicación integrando información.**

Este microservicio es el que se utiliza para autenticar a los usuarios, por lo que el resto de microservicios tienen que hacer uso de nuestra API para validar los tokens. Además de esto, nos comunicamos con el microservicio de ventas para borrar el historial de compras de un cliente cuando éste decida darse de baja del sistema, así como sus suscripciones de pago, en caso de tenerlas.

<ins>Requisitos de la aplicación basada en microservicios avanzada (para los 10 puntos son necesarias 6 características)</ins>

Para este caso se especificarán las tareas realizadas por esta pareja para lograr los objetivos comunes de la aplicación.

1. **Implementación del patrón "circuit breaker" en las comunicaciones con otros servicios.**

Hemos usado HystrixJS para implementar el patrón Circuit Breaker, usado tanto en la comunicación con los otros microservicios de coffaine con con las APIs externas de imagenes de gatitos y cafés y Amazon Web Services. Además, hemos implementado el Dashboard de Hystrix para monitorizar los flujos de paquetes entre nuestro microservicio y el resto de servicios: http://coffaine-users.herokuapp.com

2. **Tener un front end común que integre los frontends de cada uno de los microservicios.**

Hemos creado un frontend común para el proyecto, disponible en http://coffaine.herokuapp.com/. El repositorio de dicho frontend está en https://github.com/Proyecto-FIS/frontend. En la carpeta src/components, existe una carpeta por microservicio con los componentes desarrollados por cada pareja para su microservicio, así como una carpeta Common con los componentes compartidos por el resto de la aplicación.

3. **Realizar pruebas de integración automatizadas con los otros microservicios utilizando el sistema de integración continua.**

En las pruebas end-to-end (https://github.com/Proyecto-FIS/users/tree/main/tests/e2e) las rutas que hacen uso de otros microservicios necesitan que los microservicios pertinentes estén arrancados en producción y funcionen adecuadamente. En caso contrario, los test fallarán. Este tipo de test nos ha ayudado mucho para saber cuándo ha habido cambios en la API de algún microservicio que ha afectado a la funcionalidad del nuestro.

4. **Uso de Kubernetes para el despliegue completo de todos los microservicios.**

Hemos creado un repositorio (https://github.com/Proyecto-FIS/kubernetes) donde hemos almacenado los manifiestos para el despliegue en Kubernetes de la aplicación completa (microservicios, API Gateway y frontend). Hemos logrado este despliegue en local haciendo uso de Minikube, aunque los manifiestos son completamente válidos para un despliegue en la nube (como AWS) o en un cluster de equipos que tengamos de forma física (usando kubeadm, por ejemplo).

5. **Hacer uso de un API Gateway.**

En el siguiente repositorio (https://github.com/Proyecto-FIS/api-gateway) hemos configurado un API Gateway para proporcionar un punto de entrada único a la aplicación basada en microservicios (backend). Este API Gateway se encuentra desplegado en la siguiente URL: http://coffaine-api-gateway.herokuapp.com/

Se puede probar usando esta URL para obtener la lista de tostadores de la aplicación: http://coffaine-api-gateway.herokuapp.com/toasters

6. **Implementación de un mecanismo de autenticación homogéneo para todos los microservicios.**

Como se ha comentado, desde el microservicio de usuarios proveemos al resto de microservicios de los métodos necesarios para puedan validar los tokens y autenticar a los usuarios.

## Análisis de los esfuerzos (en horas) dedicadas por cada uno

Hemos usado la aplicación web de Clockify para tomar nota de las horas de esfuerzo dedicadas por cada uno.

### Arturo Pérez Sánchez

Se puede observar el reporte aquí: https://clockify.me/shared/6011729bfce26d5736fa351b

Y un detalle de las actividades realizadas aquí: https://clockify.me/shared/600384e72b5fb641a81cf7bd

### Jacinto José Ruiz Díaz

Se puede observar el reporte aquí: https://clockify.me/shared/6010d046d0277a42967cb77c

Y un detalle de las actividades realizadas aquí: https://clockify.me/shared/6010d0e32b5fb641a81cfaa7
