# Escena del Crimen – Videoclub (Backend)

API REST desarrollada con Spring Boot que gestiona el catálogo de películas del videoclub **Escena del Crimen**. Persiste los datos en MySQL y expone endpoints consumidos por el frontend React.

---

## Tabla de contenidos

- [Descripción](#descripción)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Configuración de la base de datos](#configuración-de-la-base-de-datos)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Endpoints de la API](#endpoints-de-la-api)
- [Modelo de datos](#modelo-de-datos)
- [Configuración de CORS](#configuración-de-cors)
- [Licencia](#licencia)
- [Autor](#autor)

---

## Descripción

El backend expone una API REST completa (CRUD) sobre la entidad `Movie`. Gestiona la persistencia en una base de datos **MySQL** a través de **Spring Data JPA** y responde a las peticiones del frontend React que corre en `localhost:5173`.

---

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 21 | Lenguaje principal |
| Spring Boot | 3.3.5 | Framework principal |
| Spring Web (MVC) | — | Capa REST / controladores |
| Spring Data JPA | — | Acceso y persistencia de datos |
| Hibernate | — | ORM (implementación de JPA) |
| MySQL | 8+ | Base de datos relacional |
| MySQL Connector/J | — | Driver JDBC |
| Spring Boot DevTools | — | Recarga en caliente en desarrollo |
| Maven | 3.9+ | Gestión de dependencias y build |

---

## Estructura del proyecto

```
EscenaDelCrimenVideoclub/
├── src/
│   ├── main/
│   │   ├── java/Inditex/EscenaDelCrimenVideoclub/
│   │   │   ├── EscenaDelCrimenVideoclubApplication.java   # Clase principal (entry point)
│   │   │   ├── controller/
│   │   │   │   └── MovieController.java    # Endpoints REST
│   │   │   ├── model/
│   │   │   │   └── Movie.java              # Entidad JPA
│   │   │   ├── repository/
│   │   │   │   └── MovieRepository.java    # Interfaz Spring Data JPA
│   │   │   └── service/
│   │   │       └── MovieService.java       # Lógica de negocio
│   │   └── resources/
│   │       └── application.properties      # Configuración de la aplicación
│   └── test/
│       └── java/Inditex/EscenaDelCrimenVideoclub/
│           └── EscenaDelCrimenVideoclubApplicationTests.java
├── pom.xml
├── mvnw / mvnw.cmd                         # Maven Wrapper
└── README.md
```

---

## Requisitos previos

- **Java 21** → [adoptium.net](https://adoptium.net) o [oracle.com/java](https://www.oracle.com/java/technologies/downloads/)
- **Maven 3.9+** (o usar el Maven Wrapper incluido `./mvnw`)
- **MySQL 8+** → [dev.mysql.com/downloads](https://dev.mysql.com/downloads/mysql/)

---

## Configuración de la base de datos

### 1. Crear la base de datos en MySQL

Conecta a tu servidor MySQL y ejecuta:

```sql
CREATE DATABASE escenaDelCrimen CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2. Credenciales por defecto

El archivo `src/main/resources/application.properties` usa estas credenciales:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/escenaDelCrimen
spring.datasource.username=root
spring.datasource.password=root
```

> Si tus credenciales de MySQL son diferentes, edita ese archivo antes de arrancar.

### 3. Creación automática de tablas

La propiedad `spring.jpa.hibernate.ddl-auto=update` hace que Hibernate cree o actualice la tabla `movies` automáticamente al arrancar la aplicación. No es necesario ejecutar ningún script SQL adicional.

---

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/webermuros1-oss/Proyecto-videoclub-acabado.git
cd Proyecto-videoclub-acabado
git checkout dev
cd EscenaDelCrimenVideoclub
```

### 2. Compilar y arrancar con Maven Wrapper

**Linux / macOS:**
```bash
./mvnw spring-boot:run
```

**Windows:**
```cmd
mvnw.cmd spring-boot:run
```

**Con Maven instalado globalmente:**
```bash
mvn spring-boot:run
```

### 3. Verificar que está funcionando

Abre en el navegador o usa curl:

```
http://localhost:8080/movies
```

Deberías recibir un array JSON (vacío `[]` si la base de datos está vacía).

### 4. Generar el JAR ejecutable (opcional)

```bash
./mvnw clean package
java -jar target/EscenaDelCrimenVideoclub-0.0.1-SNAPSHOT.jar
```

---

## Endpoints de la API

La API escucha en `http://localhost:8080`.

| Método HTTP | Endpoint | Descripción | Body requerido |
|---|---|---|---|
| `GET` | `/movies` | Devuelve todas las películas | — |
| `GET` | `/movies/ASC` | Devuelve las películas ordenadas alfabéticamente | — |
| `GET` | `/movies/category/{category}` | Filtra películas por categoría | — |
| `POST` | `/movies` | Crea una nueva película | JSON de película |
| `PUT` | `/movies/{id}` | Actualiza una película existente | JSON de película |
| `DELETE` | `/movies/{id}` | Elimina una película por su ID | — |

### Ejemplos de uso con curl

**Obtener todas las películas:**
```bash
curl http://localhost:8080/movies
```

**Crear una película:**
```bash
curl -X POST http://localhost:8080/movies \
  -H "Content-Type: application/json" \
  -d '{
    "title": "El Padrino",
    "year": 1972,
    "director": "Francis Ford Coppola",
    "main_cast": "Marlon Brando, Al Pacino",
    "filmaffinity_score": 9.1,
    "description": "La historia de la familia Corleone...",
    "img": "/images/films/elPadrino.jpg",
    "url": "",
    "trailer": "",
    "ranking": 1.0,
    "category": "Mafia"
  }'
```

**Actualizar una película:**
```bash
curl -X PUT http://localhost:8080/movies/1 \
  -H "Content-Type: application/json" \
  -d '{ "title": "El Padrino", "year": 1972, ... }'
```

**Eliminar una película:**
```bash
curl -X DELETE http://localhost:8080/movies/1
```

**Filtrar por categoría:**
```bash
curl http://localhost:8080/movies/category/Mafia
```

---

## Modelo de datos

### Entidad `Movie`

| Campo | Tipo Java | Columna BD | Descripción |
|---|---|---|---|
| `id` | `int` | `id` (PK, AUTO) | Identificador único autogenerado |
| `title` | `String` | `title` | Título de la película |
| `year` | `int` | `year` | Año de estreno |
| `director` | `String` | `director` | Director/a |
| `main_cast` | `String` | `main_cast` | Reparto principal |
| `filmaffinity_score` | `double` | `film_affinity_score` | Puntuación en FilmAffinity (0–10) |
| `description` | `String` | `description` | Sinopsis |
| `img` | `String` | `img` | Ruta a la imagen de portada |
| `url` | `String` | `url` | Enlace externo (FilmAffinity, etc.) |
| `trailer` | `String` | `trailer` | Ruta o URL del tráiler |
| `ranking` | `double` | `ranking` | Posición en el ranking del videoclub |
| `category` | `String` | `category` | Categoría temática |

### Ejemplo de JSON de respuesta

```json
{
  "id": 1,
  "title": "El Padrino",
  "year": 1972,
  "director": "Francis Ford Coppola",
  "main_cast": "Marlon Brando, Al Pacino, James Caan",
  "filmaffinity_score": 9.1,
  "description": "La historia de la familia Corleone...",
  "img": "/images/films/elPadrino.jpg",
  "url": "",
  "trailer": "",
  "ranking": 1.0,
  "category": "Mafia"
}
```

---

## Configuración de CORS

El controlador `MovieController` permite peticiones desde el frontend con la anotación:

```java
@CrossOrigin(origins = "http://localhost:5173")
```

Si despliegas el frontend en un dominio diferente, actualiza este valor en `MovieController.java`.

---

## Licencia

MIT License

Copyright (c) 2025 Heber Paris Caamaño

Se concede permiso, de forma gratuita, a cualquier persona que obtenga una copia de este software y de los archivos de documentación asociados (el "Software"), para tratar el Software sin restricciones, incluidos, sin limitación, los derechos de uso, copia, modificación, fusión, publicación, distribución, sublicencia y/o venta de copias del Software, y para permitir a las personas a quienes se les proporcione el Software que lo hagan, sujeto a las siguientes condiciones:

El aviso de copyright anterior y este aviso de permiso deberán incluirse en todas las copias o partes sustanciales del Software.

EL SOFTWARE SE PROPORCIONA "TAL CUAL", SIN GARANTÍA DE NINGÚN TIPO, EXPRESA O IMPLÍCITA, INCLUYENDO PERO NO LIMITADO A LAS GARANTÍAS DE COMERCIABILIDAD, IDONEIDAD PARA UN PROPÓSITO PARTICULAR Y NO INFRACCIÓN.

---

## Autor

**Heber Paris Caamaño**

Desarrollado como proyecto final del curso de Desarrollo Web Full Stack en colaboración con Inditex / ONCE.

> Repositorio: [github.com/webermuros1-oss/Proyecto-videoclub-acabado](https://github.com/webermuros1-oss/Proyecto-videoclub-acabado)
