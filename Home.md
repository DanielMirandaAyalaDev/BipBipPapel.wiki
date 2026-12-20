Welcome to the BipBipPapel wiki!
# 📦 Bip Bip Papel | Guía del backend

> De clonar el repositorio a consultar el catálogo desde tu compu.

**Java 17 · Spring Boot · MySQL · Gradle Wrapper**

## 1. Descarga el backend

Necesitas **Git**, **JDK 17** y **MySQL** para ejecutarlo en local. No necesitas instalar Gradle por separado: el proyecto incluye su propio *wrapper*.

```bash
git clone https://github.com/DanielMirandaAyalaDev/BipBipPapel_Backend.git
cd BipBipPapel_Backend
java -version
./gradlew --version
```

En Windows, usa `.\gradlew.bat` en lugar de `./gradlew`. En macOS o Linux, si aparece *Permission denied*, ejecuta `chmod +x gradlew`.

## 2. Conecta tu base de datos local

Inicia MySQL y usa una **base de pruebas**, no la base compartida. El proyecto tiene Hibernate en modo `update`, que puede modificar la estructura de la base al arrancar.

Configura estas tres variables en tu terminal o en la configuración de ejecución de IntelliJ:

| Variable | Qué va ahí |
| --- | --- |
| `DB_URL` | La URL JDBC, por ejemplo `jdbc:mysql://localhost:3306/bipbippapel` |
| `DB_USERNAME` | Tu usuario local de MySQL |
| `DB_PASSWORD` | La contraseña de ese usuario |

Si el equipo te compartió un esquema o datos de prueba, impórtalos en tu base local. No subas credenciales a GitHub.

## 3. Elige cómo arrancar

**Para desarrollar**, ejecuta el backend directamente desde el código:

```bash
./gradlew bootRun
```

**Para entregar un ejecutable**, genera el JAR:

```bash
./gradlew clean bootJar
```

El resultado aparece en `build/libs/`. Para abrirlo, sustituye el nombre por el del archivo generado:

```bash
java -jar build/libs/NOMBRE_DEL_ARCHIVO.jar
```

Usa las mismas variables de base de datos al ejecutar el JAR. Si ya está corriendo `bootRun`, detenlo antes de abrir el JAR: ambos usan el puerto `8080`.

## 4. Comprueba que responde

Con el servidor arriba, manda este **GET** en Postman o abre la URL en tu navegador:

```text
http://localhost:8080/bipbippapel/v1/findAllProductos
```

La comprobación es **200 OK** y un arreglo JSON. Si no cargaste productos, puede devolver `[]`. Si esperabas ver el catálogo, revisa que estés conectado a la base de pruebas correcta.

## 🧩 ¿Y el frontend?

Clonar el backend **no trae automáticamente la web**. Si necesitas entregar todo en un solo JAR, descarga también el [frontend de Bip Bip Papel](https://github.com/DanielMirandaAyalaDev/BipBipPapel), coloca los archivos web en `src/main/resources/static/` conservando sus rutas y vuelve a ejecutar `bootJar`. Antes de compartirlo, prueba dos cosas: que abra una página HTML y que el catálogo responda.

> **Para el equipo:** un ZIP de GitHub trae código fuente. El JAR ya viene compilado, pero sigue necesitando Java y su conexión a MySQL.

[Referencia de Spring Boot: empaquetado con Gradle](https://docs.spring.io/spring-boot/gradle-plugin/packaging.html)