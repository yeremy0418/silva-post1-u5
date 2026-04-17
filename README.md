# Biblioteta API

API REST para la gestión de libros construida con Spring Boot, Spring Data JPA, H2 y validación con Jakarta Validation.

## Arquitectura

El proyecto sigue una arquitectura por capas:

- `controller`: expone los endpoints HTTP y recibe las peticiones REST.
- `service`: concentra la lógica de negocio y las reglas de validación funcional.
- `repository`: accede a la persistencia mediante `JpaRepository` y consultas derivadas o JPQL.
- `model`: define la entidad `Libro` y sus restricciones de validación.

Flujo general:

1. El cliente llama a un endpoint bajo `/api/libros`.
2. El controlador delega en el servicio.
3. El servicio aplica reglas de negocio y usa el repositorio.
4. El repositorio persiste en H2 en memoria.

La aplicación arranca en el puerto `8080` y crea la base de datos en memoria al iniciar.

## Dependencias necesarias

Dependencias principales declaradas en el proyecto:

- Spring Boot Web MVC.
- Spring Data JPA.
- Spring Boot Validation.
- H2 Database.
- Lombok.
- Dependencias de prueba para JPA, validación y Web MVC.

## Requisitos

- Java 25.
- Maven 3.9+ o el wrapper incluido en el proyecto.

## Cómo ejecutar el proyecto

Con el wrapper de Maven:

```bash
./mvnw spring-boot:run
```

En Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

También puedes compilar y ejecutar la aplicación con:

```bash
./mvnw clean test
./mvnw clean package
```

La API quedará disponible en `http://localhost:8080`.

### Consola H2

La consola H2 está habilitada en:

`http://localhost:8080/h2-console`

Credenciales configuradas:

- URL JDBC: `jdbc:h2:mem:biblioteca_db`
- Usuario: `sa`
- Contraseña: vacía

## Endpoints disponibles

Base path: `/api/libros`

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `GET` | `/api/libros` | Lista todos los libros. |
| `GET` | `/api/libros/{id}` | Obtiene un libro por su identificador. |
| `POST` | `/api/libros` | Crea un libro nuevo. |
| `PUT` | `/api/libros/{id}` | Actualiza un libro existente. |
| `DELETE` | `/api/libros/{id}` | Elimina un libro. |
| `GET` | `/api/libros/buscar?q=texto` | Busca libros por coincidencia parcial en el título. |

## Capturas de pantalla


### Crear libro

![Crear libro](docs/post-libro.png)

### Listar libros

![Listar libros](docs/get-libros.png)

### Buscar libro

![Buscar libro](docs/buscar-libros.png)

### Eliminar libro

![Eliminar libro](docs/delete-libro.png)

### Ejemplo de payload

```json
{
  "titulo": "Clean Code",
  "autor": "Robert C. Martin",
  "isbn": "9780132350884",
  "anioPublicacion": 2008,
  "categoria": "Software"
}
```

## Reglas de negocio y validación

- `titulo`, `autor` e `isbn` no pueden estar vacíos.
- `anioPublicacion` debe ser mayor o igual a `1800`.
- El `isbn` no puede repetirse al crear un libro.
- Si un libro no existe para actualización o eliminación, el servicio lanza un error de no encontrado.

## Progreso incremental y commits

Para mantener un historial limpio y fácil de revisar, los commits deben ser descriptivos y pequeños. Un enfoque razonable es dividir el trabajo en pasos como:

1. base del proyecto y configuración.
2. entidad y repositorio.
3. lógica de servicio.
4. endpoints REST.
5. documentación y ajustes finales.

Ejemplos de mensajes útiles:

- `feat: crear entidad Libro y repositorio`
- `feat: añadir endpoints REST para libros`
- `docs: completar README con arquitectura y uso`
- `fix: validar ISBN único al crear libros`

## Estructura del proyecto

```text
src/main/java/com/universidad/patrones/
├── BibliotetaApiApplication.java
├── controller/LibroController.java
├── model/Libro.java
├── repository/LibroRepository.java
└── service/LibroService.java
```
