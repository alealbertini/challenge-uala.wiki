# **Introducción**
Se crea esta aplicación similar a Twitter para poder seguir a usuarios, postear tweet y poder obtenerlos cronológicamente. El lenguaje utilizado es .NET 8 y la base de datos está en un docker con PostgreSQL.


# **Arquitectura**
La arquitectura que se usó es Clean Architecture con las siguientes capas:

## **TwitterUala**
Punto de entrada de la aplicación. Acá se encuentran los controllers, el appsettings con el connection string para conectarse al docker de la base de datos postgreSQL, el program con todos los servicios inyectados y el Dockerfile con compatibilidad para contenedores linux. Además, se encuentra una carpeta de Migrations con los scripts ya generados para que se cree la base de datos la primera vez que se levanta la aplicación.

## **Infrastructure**
Es la capa donde se encuentran las implementaciones que no tienen lógica de negocio. Acá se encuentran los repositorios, la implementación del patrón UnitOfWork para consumir la base de datos y una implementación del ExceptionHandler para manejar todas las excepciones de una forma global.

**Unit of work:** Es un patrón que sirve para evitar implementaciones iguales en los Repository. Con solo pasarle la entidad con la que se debe interactuar, esta interfaz provee operaciones básicas como Add o FirstOrDefault, por lo tanto, todos los casos de usos que deseen realizar esas operaciones básicas, pueden utilizar el patrón UnitOfWOrk sin necesidad de escribir código en los Repository.

**ExceptionHandler:** Este handler cumple con la función de centralizar el manejo de excepciones y devolver un mensaje claro, en formato JSON. Es importante manejar las excepciones para no devolver el stacktrace o mensaje que el usuario no debería ver en las respuestas de los requests utilizados. Además, evita el uso excesivo de try catch, en caso de ejecutar alguna acción particular en los catch, reduciendo la cantidad de líneas de código.

## **Application**
Es la capa donde se encuentran los casos de usos y las interfaces. En contracts están las interfaces tanto de la capa de Application como las de la capa de Infrastructure, separadas en esas dos carpetas. Luego, están los casos de usos separados por funcionalidad. La idea es que a medida que crezca la aplicación, no se agregue código en los casos de uso que ya existen sino que se agreguen nuevos y cada uno con su interfaz correspondiente para que la aplicación no se acople.

## **Domain**
Acá se encuentran las entidades que son el modelo que mapea con la base de datos. 

## **Test**
Tests integrales y unitarios. Hay una clase test por cada caso de uso y en donde se encuentran todos los tests para cada uno de los servicios. Para testear todos los casos de prueba, se utilizó la librería Entity Framework Core In Memory.


# **Arquitectura Clean Architecture**

Se usó ésta arquitectura ya que permite la separación clara de capas, cada una con sus responsabilidades, separando la lógica de negocio de la implementación, en caso de que haya que hacer cambios en la implementación no habría que tocar la lógica de negocio.
Incentiva el uso de interfaces y hace que la aplicación pueda escalar, se creen los casos de usos que se necesiten y la aplicación quede desacoplada.
El hecho de usar casos de usos, permite que no haya servicios genéricos que crezcan con el tiempo y sean difíciles de agregar cambios o modificaciones. Además, facilita la búsqueda y lectura del código y cumple con los principios SOLID ya que cada clase tiene una única responsabilidad y es fácil de modificar.


# **Tablas**

## **User**
IdUser: Id autoincremental  
Username: Nombre del usuario creado

## **Tweet**
IdTweet: Id autoincremental  
UserTweet: Id del usuario que creó el Tweet  
TweetMessage: Mensaje del Tweet que se creó  
TweetPosted: Fecha y hora que se creó el tweet

## **Following**
UserId: Id del usuario actual que empieza a seguir a UserToFollowId  
UserToFollowId: Id del usuario que lo empezaron a seguir


# **Endpoints**

**POST** User (username): Se crea un usuario con el nombre dado.

**POST** PublishTweet (userTweet, tweetMessage) : Se publica un tweet para el usuario dado.

**POST** FollowUser (userId, userToFollowId): Dado un usuario, se empieza a seguir al usuario userToFollowId.

**GET** TimelineByUserId (userId): Se obtiene la lista de tweets ordenados cronológicamente para el usuario dado.


# **Como ejecutar la imágen de PostgreSQL**
```
docker pull postgres
```

![uala1](https://github.com/user-attachments/assets/5e4dbdf3-19a6-4d0f-b57a-212cab01e7a2)


Con el comando anterior, se descarga la imágen de docker para PostgreSQL.
```
docker run -d --name postgresDB -p 5432:5432 -e POSTGRES_PASSWORD=uala123 postgres
```

![uala2](https://github.com/user-attachments/assets/2b8cb37b-f1ed-46b9-908e-aca44cee0da6)


Se genera el contenedor para PostgreSQL y queda corriendo para poder usarse.


# **Migrations**
La base de datos se genera a través de Migrations. Se define el modelo en el OnModelCreating del TwitterDbContext y a partir de eso, se generan unos scripts que lo que hacen es crear la base de datos cuando se levanta la aplicación. Si la base de datos ya se encuentra creada, entonces no se ejecutan los scripts de Migrations. Los scripts se guardan en TwitterUala -> Migrations:  
![uala3](https://github.com/user-attachments/assets/93c88168-316c-41a0-92a3-e8f77e9db92b)


Para generar los scripts de Migrations para crear la base de datos, primero se debe eliminar la carpeta Migrations del proyecto TwitterUala y luego se debe ejecutar el siguiente comando en Package Manager Console:
```
Add-Migration InitialCreate
```

Cada vez que se quiera volver a generar una nuevo modelo, se debe primero eliminar la carpeta Migrations y luego eliminar la base de datos twitter_uala, para que Migrations detecte que no está la base creada y ejecute los scripts nuevamente.  
1. Eliminar la carpeta Migrations  
2. Eliminar la base de datos twitter_uala  
3. Ejecutar el comando Add-Migration InitialCreate en el Package Manager Console


# **Ejecutar los tests**
Para ejecutar todos los tests, hay que hacer click derecho en el proyecto TwiterUalaTest y seleccionar la opción Run Tests.


# **Sonar**
Sonar es una herramienta que permite detectar mejoras en el código.
Para ver los warnings de Sonar, ir a la solapa de Error List y seleccionar los warnings para que aparezcan.
![uala4](https://github.com/user-attachments/assets/fc19f457-5483-4513-9207-908acd1acbd6)




# **Bibliografía**

Cómo levantar la imagen de PostgreSQL:
https://www.commandprompt.com/education/how-to-create-a-postgresql-database-in-docker/

Cómo llegar al host de Docker para poder conectarse a la base de datos de PostgreSQL:
https://forums.docker.com/t/how-to-reach-localhost-on-host-from-docker-container/113321

Códigos de error HTTP:
https://developer.mozilla.org/es/docs/Web/HTTP/Status

Manejo de excepciones centralizadas (Global Exception Handling): 
https://www.milanjovanovic.tech/blog/global-error-handling-in-aspnetcore-8

Entity Framework Core In Memory:
https://medium.com/codenx/ef-core-in-memory-database-unit-testing-02d4658a9c78




