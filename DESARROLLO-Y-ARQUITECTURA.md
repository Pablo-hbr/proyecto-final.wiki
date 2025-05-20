##  Estructura del Repositorio y Organización del Código

El proyecto sigue una estructura típica de aplicaciones Spring Boot, organizada según el modelo MVC:


---

##  Diseño General de la Aplicación

La aplicación está diseñada como un sistema de gestión de academia de idiomas, con distintas vistas según el rol del usuario (admin o alumno). Permite:

- Registro e inicio de sesión de usuarios.
- Visualización y filtrado de cursos por idioma.
- Gestión de clases y usuarios desde el panel de administración.

---

##  Arquitectura

Se utiliza una arquitectura **MVC (Model-View-Controller)**:

- **Model**: entidades (`Usuario`, `Clase`, `Token`) y modelos (`Idioma`, `Perfil`, etc.).
- **View**: páginas HTML con JS y CSS ubicadas en `static/`.
- **Controller**: controladores REST como `IdiomasController`.
- **Service**: lógica de negocio (`IdiomasService`, etc.).

---

##  Dependencias Importantes

- `spring-boot-starter-web` – Para crear servicios REST.
- `spring-boot-starter-data-jpa` – Para el acceso a base de datos.
- `spring-boot-starter-security` – Para autenticación.
- `h2` – Base de datos en memoria.
- `spring-boot-devtools` – Para recarga en desarrollo.

Estas están gestionadas en el archivo [`pom.xml`](./pom.xml).

---

##  Ramas de Desarrollo

El repositorio sigue un flujo de trabajo profesional con Git:

- `main` – Rama principal con el código en producción.
- `develop` – Rama base para desarrollo e integración de nuevas funcionalidades.


---

