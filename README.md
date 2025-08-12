# API de Generación de Códigos QR - Versión Lightweight

Esta es una API RESTful construida con Spring Boot que permite generar códigos QR a partir de un texto proporcionado. Esta versión está simplificada, sin base de datos, seguridad ni caching, para facilitar el desarrollo y despliegue rápido.

## ✨ Características

* **Generación de Códigos QR**: Endpoint para generar una imagen PNG de un código QR a partir de un texto.
* **Containerización**: Configuración básica para ejecutar con Docker.

## 🛠️ Tecnologías Utilizadas

* Java 21, Spring Boot 3
* ZXing para generación de códigos QR
* Maven
* Docker

## 🚀 Puesta en Marcha (Getting Started)

### Prerrequisitos

* JDK 21 o superior
* Docker (opcional si usas Docker)
* Maven (opcional para correr localmente)

### Opción 1: Ejecutar con Docker (Recomendado)

1. Clona el repositorio:

   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd <NOMBRE_DEL_DIRECTORIO>
   ```

2. Construye la imagen y ejecuta el contenedor:

   ```bash
   docker build -t qr-service .
   docker run -p 8080:8080 qr-service
   ```

3. Accede a la API en `http://localhost:8080`.

### Opción 2: Ejecutar Localmente

1. Compila y ejecuta la app sin perfiles ni dependencias externas:

   ```bash
   mvn spring-boot:run
   ```

2. La API estará disponible en `http://localhost:8080`.

## ⚙️ Uso de la API (Endpoints)

### Generación de QR

#### 1. Generar un código QR

* **Endpoint**: `GET /api/qr`
* **Descripción**: Genera una imagen PNG de un código QR con el texto proporcionado.
* **Parámetros (Query Param)**:

    * `text` (string, requerido): El texto que se codificará en el QR.
* **Ejemplo de Petición**:

  ```
  GET http://localhost:8080/api/qr?text=HolaMundo
  ```
* **Respuesta**: Imagen PNG (`image/png`) del código QR.

#### 2. Generar un código QR (con medición)

* **Endpoint**: `GET /api/qr/measure`
* **Descripción**: Genera una imagen PNG de un código QR y muestra el tiempo que tardó en generarse en logs.
* **Parámetros (Query Param)**:

    * `text` (string, requerido): El texto para codificar.
* **Ejemplo de Petición**:

  ```
  GET http://localhost:8080/api/qr/measure?text=TextoParaMedir
  ```
* **Respuesta**: Imagen PNG (`image/png`) del código QR.
