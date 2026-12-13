# Pochocleras Pelis · Catálogo de películas con Java

Sitio de películas con estrenos, tendencias y buscador, más un panel de administración que lee y guarda películas en MySQL a través de una API hecha en Java con Servlets.

## Funcionalidades

- Portada con estrenos y películas en tendencia, tomadas de la API pública de [TMDb](https://www.themoviedb.org/)
- Buscador de películas con resultados paginados
- Formularios de inicio de sesión y registro con validación en JavaScript
- Panel de administración que lista las películas guardadas en la base de datos
- API propia en Java (`/movies`) para consultar y dar de alta películas

## Tecnologías

| Capa | Herramientas |
|---|---|
| Backend | Java 17, Jakarta Servlets, Maven |
| Datos | MySQL, JDBC con pool de conexiones (Commons DBCP2), patrón DAO |
| JSON | Jackson |
| Frontend | HTML, CSS, JavaScript, Bootstrap, DataTables |
| API externa | TMDb |

## Arquitectura

```
src/main/java/edu/ar/
  controller/   MovieServletController (API /movies) y filtro CORS
  data/         Conexion (pool JDBC) y PeliculaDAO (consultas SQL)
  model/        Pelicula, Persona, Actor, Director (herencia y polimorfismo)
src/main/webapp/
  index.html    Portada
  pages/        Estrenos, tendencias, resultados, login, registro y admin
  js/           Llamadas a TMDb y a la API propia
peliculas-db.sql  Base de datos con 15 películas de ejemplo
```

### Endpoints de la API

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/pelis24115/movies?action=getAll` | Devuelve todas las películas en JSON |
| POST | `/pelis24115/movies` | Da de alta una película con los datos del formulario |

## Cómo ejecutarlo

Necesitás Java 17, Maven, MySQL y [Apache Tomcat 10](https://tomcat.apache.org/).

1. Creá la base de datos:
   ```bash
   mysql -u root -p < peliculas-db.sql
   ```
2. Si tu usuario de MySQL tiene contraseña, cambiala en `src/main/java/edu/ar/data/Conexion.java`.
3. Generá el archivo `.war`:
   ```bash
   mvn package
   ```
4. Copiá `target/pelis24115.war` a la carpeta `webapps` de Tomcat e iniciá Tomcat.
5. Abrí `http://localhost:8080/pelis24115` en el navegador.

## Autor

**Leonel Farias** · Analista de Sistemas
[LinkedIn](https://www.linkedin.com/in/leonel-farias) · [GitHub](https://github.com/Leonelfarias)

Proyecto realizado en el curso de Java Full Stack de Codo a Codo.
