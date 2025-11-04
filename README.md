# 🚀 Consultor de la API de Star Wars (SWAPI)

Este proyecto es una aplicación de consola en Java que se conecta a la **SWAPI (Star Wars API)** para consultar información sobre una película específica de Star Wars, seleccionada por el usuario. La información obtenida se guarda en un archivo `.json` local.

## ✨ Características Principales

* **Consulta por Consola:** El usuario ingresa el número de la película que desea consultar.
* **Cliente HTTP Moderno:** Utiliza el `HttpClient` (introducido en Java 11) para realizar solicitudes `GET` a la API (`https://swapi.py4e.com/`).
* **Mapeo de JSON a Objeto:** Usa la biblioteca **Gson** de Google para deserializar la respuesta JSON de la API en un objeto Java (`record Pelicula`).
* **Generador de Archivos:** Serializa el objeto `Pelicula` de vuelta a una cadena JSON con formato "pretty print" (indentado) y la guarda en un archivo.
* **Nomenclatura Dinámica:** El archivo JSON generado se nombra automáticamente usando el título de la película (ej. `A New Hope.json`).

## 🛠️ Tecnologías Utilizadas

* **Java 17+** (implícito por el uso de `record` y `var`)
* **`java.net.http.HttpClient`**: Para realizar las peticiones a la API.
* **`com.google.gson` (Gson)**: Para la serialización y deserialización de datos JSON.

## 📂 Estructura del Proyecto

El proyecto está organizado en cuatro clases principales:

* **`Principal.java`**:
    * Es el punto de entrada de la aplicación (`main`).
    * Maneja la entrada del usuario (`Scanner`) para obtener el número de la película.
    * Orquesta la llamada a `ConsultaPelicula` y `GeneradorDeArchivo`.
    * Maneja las excepciones (`IOException`, `RuntimeException`, etc.).

* **`ConsultaPelicula.java`**:
    * Contiene el método `buscaPelicula(int numeroDePelicula)`.
    * Construye la URI de la API.
    * Realiza la solicitud HTTP `GET` de forma síncrona.
    * Usa `Gson().fromJson()` para convertir la respuesta JSON en una instancia de `Pelicula`.

* **`Pelicula.java`**:
    * Es un `record` de Java que actúa como DTO (Data Transfer Object).
    * Modela la estructura de datos de una película con los campos: `title`, `episode_id`, `opening_crawl`, `director`, `producer` y `release_date`.

* **`GeneradorDeArchivo.java`**:
    * Contiene el método `guardarJson(Pelicula pelicula)`.
    * Configura una instancia de `Gson` con `setPrettyPrinting()` para un formato legible.
    * Utiliza `FileWriter` para escribir la cadena JSON en un archivo local (ej. `The Empire Strikes Back.json`).

## 🚀 Cómo Ejecutar

1.  **Clonar el repositorio:**
    ```bash
    git clone [URL-DE-TU-REPOSITORIO]
    ```

2.  **Asegurar dependencias:**
    * Este proyecto requiere la biblioteca **Gson**. Si usas un gestor de dependencias como Maven o Gradle, añádela.
    * Si no, asegúrate de que el archivo `.jar` de Gson esté en tu `classpath` (en IntelliJ, en `File > Project Structure > Libraries`).

3.  **Ejecutar:**
    * Corre el método `main` en la clase `Principal.java`.
    * Escribe el número de la película que deseas buscar (ej. 1, 2, 3...).

4.  **Verificar el resultado:**
    * Después de una ejecución exitosa, aparecerá un nuevo archivo `.json` en la carpeta raíz de tu proyecto.

### Ejemplo de Salida (Archivo `A New Hope.json`)

```json
{
  "title": "A New Hope",
  "episode_id": 4,
  "opening_crawl": "It is a period of civil war.\r\nRebel spaceships, striking\r\nfrom a hidden base, have won...",
  "director": "George Lucas",
  "producer": "Gary Kurtz, Rick McCallum",
  "release_date": "1977-05-25"
}