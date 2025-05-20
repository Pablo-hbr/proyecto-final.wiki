** 2. Modelo de Datos**
El modelo de datos constituye uno de los pilares fundamentales del desarrollo del sistema, ya que define la estructura lógica con la que se organizan, almacenan y relacionan los datos de la aplicación. En este proyecto, el diseño de la base de datos se ha realizado con tecnologías modernas orientadas a objetos, específicamente mediante el uso de Java Persistence API (JPA) para el mapeo objeto-relacional, y una base de datos embebida H2 como motor de persistencia para el entorno de desarrollo y pruebas.
**2.1. Tecnologías empleadas**
El sistema utiliza JPA (específicamente con Hibernate como proveedor de implementación) para mapear las entidades del dominio a tablas en la base de datos relacional. Esta técnica permite mantener el modelo de datos alineado con las clases Java, facilitando la lectura, mantenimiento y escalabilidad del código.

Como sistema gestor de base de datos se ha optado por H2, una base embebida que se integra fácilmente con aplicaciones Spring Boot. Su principal ventaja es que permite realizar pruebas rápidas sin necesidad de una base de datos externa, manteniendo un entorno ligero y ágil.


**2.2. Entidades principales**
El modelo está compuesto por tres entidades principales: Usuario, Clase y Token. A continuación se describen cada una de ellas y sus relaciones:

**2.2.1. Usuario**
Esta entidad representa tanto a alumnos como a profesores. Contiene información básica de identificación y autenticación, así como una referencia a la clase (en el caso de los alumnos) o a las clases que imparte (en el caso de los profesores).

Atributos principales:

id: identificador único (clave primaria).

nombre: nombre completo del usuario.

email: correo electrónico (único).

password: contraseña cifrada.

rol: puede ser ALUMNO o PROFESOR.

Relaciones:

Un alumno pertenece a una única clase (@ManyToOne hacia Clase).

Un profesor puede impartir múltiples clases (@OneToMany desde Clase hacia Usuario).

2.2.2. Clase
La clase representa un grupo o conjunto de alumnos inscritos en una asignatura de un idioma específico, bajo la tutela de un profesor.

Atributos principales:

* id: identificador de clase.

* nombre: nombre designado por el profesor.

* idioma: tipo enumerado que indica el idioma de la clase (por ejemplo: INGLÉS, FRANCÉS, etc.).

* aforo: número máximo de alumnos permitidos.

* profesor: relación con la entidad Usuario como profesor asignado.

Relaciones:

* Una clase tiene un único profesor (@ManyToOne).

* Una clase puede tener varios alumnos (@OneToMany hacia Usuario).

**2.2.3. Token**
Esta entidad se utiliza para la gestión de sesiones. Al realizar login, el sistema genera un token que se asocia a un usuario específico, permitiendo la autenticación de sus peticiones futuras al backend.

Atributos principales:

* id: identificador único.

* value: cadena generada como identificador de sesión.

* usuario: relación uno a uno con el usuario autenticado.

* fechaExpiracion: fecha de caducidad del token.

Relaciones:

* Cada usuario tiene, como máximo, un token activo (@OneToOne).

**2.3. Diagrama de la base de datos**
A continuación, se muestra el diagrama lógico del modelo de datos que refleja las entidades y relaciones descritas anteriormente:





**2.4. Consideraciones de diseño**
El modelo ha sido diseñado buscando la simplicidad, la normalización y la coherencia entre las entidades. Se han respetado las mejores prácticas de modelado relacional, evitando redundancias, permitiendo integridad referencial y facilitando futuras ampliaciones (por ejemplo, incorporación de horarios, evaluaciones, u otros tipos de usuarios).

El uso de enumeraciones (enum) para el campo idioma permite mantener una lista cerrada y controlada de idiomas admitidos, evitando errores de escritura y facilitando la validación.
