# 🎓 API REST de Aprendices SENA

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python">   \<img src="[https://img.shields.io/badge/FastAPI-REST_API-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-REST_API-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" alt="FastAPI">   \<img src="[https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge\&logo=mongodb\&logoColor=white)" alt="MongoDB">   \<img src="[https://img.shields.io/badge/Status-Active-success?style=for-the-badge](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)" alt="Estado"> \</p>

\<p align="center">   \<strong>API REST para la gestión y administración de aprendices del Servicio Nacional de Aprendizaje (SENA).\</strong> \</p>

\<p align="center">   Desarrollada con Python, FastAPI y MongoDB, incorpora operaciones CRUD, validación de datos, monitoreo de conexión a base de datos y un cliente interactivo de consola. \</p>

---

## 👨‍💻 Información del proyecto

| Información            | Detalle                                                          |
| ---------------------- | ---------------------------------------------------------------- |
| **Desarrollador**      | Carlos Narváez                                                   |
| **Institución**        | Servicio Nacional de Aprendizaje (SENA)                          |
| **Tipo de proyecto**   | Proyecto académico                                               |
| **Lenguaje principal** | Python                                                           |
| **Framework**          | FastAPI                                                          |
| **Base de datos**      | MongoDB                                                          |
| **Arquitectura**       | Arquitectura modular por capas                                   |
| **Repositorio**        | [Fast_API - GitHub](https://github.com/22CarlosNarvaez/Fast_API) |

## 📌 Descripción

Este proyecto consiste en el desarrollo de una API REST orientada a la gestión de información de aprendices del SENA.

La aplicación permite realizar operaciones de creación, consulta, actualización y eliminación de registros, utilizando MongoDB como sistema de almacenamiento y FastAPI como framework para la construcción de los servicios web.

Adicionalmente, incorpora un cliente interactivo de consola desarrollado en Python, que consume los endpoints de la API mediante la librería `requests`.

El proyecto aplica conceptos fundamentales del desarrollo backend:

- Diseño y consumo de servicios REST.
- Operaciones CRUD sobre bases de datos NoSQL.
- Validación y estructuración de datos.
- Separación de responsabilidades mediante módulos.
- Manejo de excepciones y respuestas HTTP.
- Configuración mediante variables de entorno.
- Pruebas automatizadas.
- Arquitectura modular y organización del código.

## ✨ Funcionalidades principales

| Funcionalidad            | Descripción                                         |
| ------------------------ | --------------------------------------------------- |
| Registrar aprendices     | Crea registros con validación de información.       |
| Consultar aprendices     | Obtiene todos los registros almacenados.            |
| Buscar por identificador | Recupera un aprendiz específico mediante su ID.     |
| Actualizar información   | Modifica uno o varios campos de un registro.        |
| Eliminar aprendices      | Elimina registros de la base de datos.              |
| Estado de conexión       | Comprueba la disponibilidad de MongoDB.             |
| Cliente de consola       | Permite consumir la API desde un menú interactivo.  |
| Documentación automática | Expone los endpoints mediante Swagger UI y OpenAPI. |

## 🛠️ Tecnologías utilizadas

| Tecnología                                                  | Aplicación                                       |
| ----------------------------------------------------------- | ------------------------------------------------ |
| [Python](https://www.python.org/)                           | Lenguaje de programación.                        |
| [FastAPI](https://fastapi.tiangolo.com/)                    | Construcción de la API REST.                     |
| [MongoDB](https://www.mongodb.com/)                         | Base de datos NoSQL.                             |
| [PyMongo](https://pymongo.readthedocs.io/)                  | Conexión y operaciones con MongoDB.              |
| [Pydantic](https://docs.pydantic.dev/)                      | Validación y estructuración de datos.            |
| [EmailStr](https://docs.pydantic.dev/)                      | Validación de direcciones de correo electrónico. |
| [Requests](https://requests.readthedocs.io/)                | Consumo de endpoints HTTP desde la consola.      |
| [Uvicorn](https://www.uvicorn.org/)                         | Servidor ASGI.                                   |
| [Certifi](https://certifiio.readthedocs.io/)                | Certificados CA para conexiones TLS.             |
| [Unittest](https://docs.python.org/3/library/unittest.html) | Pruebas automatizadas.                           |

Las dependencias del proyecto se encuentran centralizadas en `requirements.txt`.

---

# 🏗️ Arquitectura del sistema

El proyecto implementa una arquitectura modular organizada por capas, con separación de responsabilidades entre la interfaz de usuario, los servicios REST, la lógica de negocio y la persistencia de datos.

Esta organización facilita el mantenimiento, la comprensión del código y la evolución de la aplicación.

## Diagrama de arquitectura

```mermaid
flowchart TB

    subgraph PRESENTACION["01. CAPA DE PRESENTACIÓN"]
        CLI["Cliente de consola<br/>views.py<br/>Python + Requests"]
    end

    subgraph SERVICIOS["02. CAPA DE SERVICIOS"]
        API["FastAPI<br/>main.py"]
        HEALTH["Health Check<br/>health.py"]
    end

    subgraph NEGOCIO["03. CAPA DE LÓGICA DE NEGOCIO"]
        CTRL["Controladores<br/>controllers.py<br/>Operaciones CRUD"]
        MODEL["Modelos y validaciones<br/>model.py<br/>Pydantic"]
    end

    subgraph PERSISTENCIA["04. CAPA DE PERSISTENCIA"]
        DB["Conexión a MongoDB<br/>database.py<br/>PyMongo"]
        MONGO[("MongoDB<br/>Base de datos NoSQL")]
    end

    subgraph PRUEBAS["05. CAPA DE PRUEBAS"]
        TESTS["test_main.py<br/>Unittest + TestClient"]
    end

    CLI <-->|"HTTP / JSON"| API

    API --> CTRL
    API --> HEALTH

    CTRL --> MODEL
    CTRL --> DB
    HEALTH --> DB

    DB <-->|"Consultas y persistencia"| MONGO

    TESTS -.->|"Pruebas automatizadas"| API

    classDef presentation fill:#1D4ED8,color:#FFFFFF,stroke:#60A5FA,stroke-width:2px
    classDef services fill:#047857,color:#FFFFFF,stroke:#34D399,stroke-width:2px
    classDef business fill:#475569,color:#FFFFFF,stroke:#94A3B8,stroke-width:2px
    classDef database fill:#92400E,color:#FFFFFF,stroke:#FBBF24,stroke-width:2px
    classDef testing fill:#6D28D9,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px

    class CLI presentation
    class API,HEALTH services
    class CTRL,MODEL business
    class DB,MONGO database
    class TESTS testing
```

## Descripción de las capas

| Capa              | Componente            | Responsabilidad                                                |
| ----------------- | --------------------- | -------------------------------------------------------------- |
| Presentación      | Cliente CLI           | Interacción con el usuario y consumo HTTP mediante Requests.   |
| Servicios         | FastAPI               | Gestión de rutas, solicitudes y respuestas REST.               |
| Lógica de negocio | Controladores         | Ejecución de operaciones CRUD y manejo de errores.             |
| Validación        | Pydantic              | Definición y validación de los datos de entrada.               |
| Persistencia      | MongoDB y PyMongo     | Conexión, consultas y almacenamiento de registros.             |
| Pruebas           | Unittest y TestClient | Verificación automatizada del comportamiento de la aplicación. |

## Flujo de funcionamiento

1. El usuario interactúa con el cliente de consola.
2. El cliente envía solicitudes HTTP a la API mediante `requests`.
3. FastAPI recibe las solicitudes y las dirige a los componentes correspondientes.
4. Los modelos Pydantic permiten validar la información.
5. Los controladores ejecutan las operaciones solicitadas.
6. PyMongo establece la comunicación con MongoDB.
7. La API devuelve una respuesta HTTP en formato JSON al cliente.

---

## 📁 Estructura del proyecto

La aplicación está organizada por módulos para facilitar el mantenimiento, la comprensión y la escalabilidad del código.

```text
Fast_API/
│
├── README.md
├── requirements.txt
│
├── src/
│   ├── __init__.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── database.py
│   │   └── model.py
│   │
│   ├── templates/
│   │   └── controllers.py
│   │
│   └── views/
│       ├── __init__.py
│       ├── health.py
│       ├── main.py
│       └── views.py
│
└── test/
    └── test_main.py
```

### Responsabilidad de los módulos

- **models/database.py:** configuración y conexión con MongoDB.
- **models/model.py:** definición de modelos y validaciones mediante Pydantic.
- **templates/controllers.py:** implementación de operaciones CRUD y manejo de errores HTTP.
- **views/health.py:** endpoint para verificar el estado de la conexión con MongoDB.
- **views/main.py:** inicialización de FastAPI y definición de los endpoints REST.
- **views/views.py:** cliente de consola para consumir la API mediante `requests`.
- **test/test_main.py:** pruebas automatizadas del funcionamiento de la aplicación.

---

## ⚙️ Requisitos previos

Antes de ejecutar el proyecto, asegúrate de contar con:

- Python 3.10 o superior.
- MongoDB local o una instancia en MongoDB Atlas.
- Git instalado.
- Conexión a Internet para instalar dependencias y consumir los servicios.

## 🚀 Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone https://github.com/22CarlosNarvaez/Fast_API.git
```

Ingresar al directorio:

```bash
cd Fast_API
```

### 2. Crear un entorno virtual

**Windows:**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar dependencias

```bash
python -m pip install -r requirements.txt
```

### 4. Configurar las variables de entorno

La aplicación utiliza variables de entorno para gestionar la conexión a MongoDB y la dirección del servidor consumido por el cliente de consola.

| Variable                | Valor predeterminado                 | Descripción                                  |
| ----------------------- | ------------------------------------ | -------------------------------------------- |
| `MONGO_URL`             | Sin valor                            | URI de conexión a MongoDB.                   |
| `MONGO_DB_NAME`         | `amb703`                             | Nombre de la base de datos.                  |
| `MONGO_COLLECTION_NAME` | `trainee`                            | Nombre de la colección.                      |
| `API_BASE_URL`          | `https://fast-api-97xd.onrender.com` | URL base de la API consumida por la consola. |

**Windows PowerShell:**

```powershell
$env:MONGO_URL = "mongodb+srv://usuario:contraseña@cluster.mongodb.net/"
```

**Linux / macOS:**

```bash
export MONGO_URL="mongodb+srv://usuario:contraseña@cluster.mongodb.net/"
```

Para ejecutar el cliente de consola contra el servidor local, configura también:

**Windows PowerShell:**

```powershell
$env:API_BASE_URL = "http://127.0.0.1:8000"
```

**Linux / macOS:**

```bash
export API_BASE_URL="http://127.0.0.1:8000"
```

> **Importante:** No publiques las credenciales de MongoDB ni incluyas la URI de conexión directamente en el código fuente.

### 5. Configurar MongoDB Atlas

Si utilizas MongoDB Atlas:

1. Crea un clúster en MongoDB Atlas.
2. Genera un usuario con permisos sobre la base de datos.
3. Configura el acceso de red desde **Network Access**.
4. Obtén la URI de conexión.
5. Configura la variable de entorno `MONGO_URL`.

Si la contraseña contiene caracteres especiales, utiliza codificación URL para incorporarla correctamente en la URI.

---

## ▶️ Ejecución del proyecto

### Iniciar el servidor API

Desde la raíz del proyecto ejecuta:

```bash
uvicorn src.views.main:app --reload
```

El servidor estará disponible en:

```text
http://127.0.0.1:8000
```

### Iniciar el cliente de consola

Abre una segunda terminal, activa el entorno virtual y ejecuta:

```bash
python -m src.views.views
```

El cliente utiliza Render como servidor predeterminado. Para conectarlo al servidor local, configura previamente `API_BASE_URL`.

### Documentación interactiva

FastAPI genera automáticamente documentación para explorar y probar los endpoints.

| Recurso          | Dirección                                                                |
| ---------------- | ------------------------------------------------------------------------ |
| Swagger UI       | [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)                 |
| OpenAPI JSON     | [http://127.0.0.1:8000/openapi.json](http://127.0.0.1:8000/openapi.json) |
| Inicio de la API | [http://127.0.0.1:8000/](http://127.0.0.1:8000/)                         |

---

## 🖥️ Cliente interactivo de consola

El proyecto incorpora una interfaz de consola que permite realizar las operaciones principales sin necesidad de utilizar directamente las solicitudes HTTP.

Al ejecutar el cliente se presenta el siguiente menú:

```text
========================================
       SISTEMA DE GESTIÓN DE APRENDICES
========================================

1. Inicio de la API
2. Crear aprendiz
3. Listar aprendices
4. Buscar por ID
5. Actualizar aprendiz
6. Eliminar aprendiz

0. Salir

========================================
Seleccione una opción:
```

### Características del cliente

- Consumo de endpoints mediante `requests`.
- Registro de aprendices con validación de campos.
- Consulta de registros almacenados.
- Búsqueda individual mediante identificador.
- Actualización de información existente.
- Confirmación antes de eliminar registros.
- Manejo de errores HTTP y problemas de conexión.

---

## 🔌 Endpoints de la API

La API dispone de los siguientes endpoints:

| Método HTTP | Endpoint                 | Descripción                           |
| ----------- | ------------------------ | ------------------------------------- |
| `GET`       | `/`                      | Mensaje de bienvenida.                |
| `GET`       | `/health/db`             | Verifica la conexión con MongoDB.     |
| `POST`      | `/trainees`              | Registra un nuevo aprendiz.           |
| `GET`       | `/trainees`              | Obtiene todos los aprendices.         |
| `GET`       | `/trainees/{trainee_id}` | Consulta un aprendiz por su ID.       |
| `PUT`       | `/trainees/{trainee_id}` | Actualiza información de un aprendiz. |
| `DELETE`    | `/trainees/{trainee_id}` | Elimina un aprendiz.                  |

### Ejemplo: registrar un aprendiz

**Solicitud:**

```http
POST /trainees
Content-Type: application/json
```

**Cuerpo JSON:**

```json
{
    "document": "123456789",
    "firstname": "Ana",
    "lastname": "Pérez",
    "email": "ana.perez@example.com",
    "age": 20,
    "program": "Análisis y Desarrollo de Software",
    "record_number": "1234567"
}
```

### Ejemplo: actualizar un aprendiz

**Solicitud:**

```http
PUT /trainees/{trainee_id}
Content-Type: application/json
```

**Cuerpo JSON:**

```json
{
    "program": "Desarrollo de Software",
    "age": 21
}
```

La actualización permite enviar únicamente los campos que se desean modificar.

El identificador utilizado en las rutas individuales corresponde al campo `id` que devuelve la API, generado a partir del `ObjectId` de MongoDB.

---

## 📋 Modelo de datos

Cada aprendiz se representa mediante los siguientes atributos:

| Campo           | Tipo     | Obligatorio | Descripción                |
| --------------- | -------- | ----------- | -------------------------- |
| `document`      | String   | Sí          | Número de documento.       |
| `firstname`     | String   | Sí          | Nombre del aprendiz.       |
| `lastname`      | String   | Sí          | Apellido del aprendiz.     |
| `email`         | EmailStr | Sí          | Correo electrónico válido. |
| `age`           | Integer  | Sí          | Edad del aprendiz.         |
| `program`       | String   | Sí          | Programa de formación.     |
| `record_number` | String   | Sí          | Número de ficha.           |

Las respuestas de consulta incluyen adicionalmente el campo `id`, que representa el identificador del documento almacenado en MongoDB.

---

## ⚠️ Respuestas HTTP y manejo de errores

La API utiliza códigos de estado HTTP para comunicar el resultado de las operaciones.

| Código | Estado               | Descripción                                                    |
| ------ | -------------------- | -------------------------------------------------------------- |
| `200`  | OK                   | Operación completada correctamente.                            |
| `400`  | Bad Request          | Solicitud de actualización sin campos para modificar.          |
| `404`  | Not Found            | Identificador inválido o aprendiz inexistente.                 |
| `422`  | Unprocessable Entity | Datos de entrada inválidos o incompletos.                      |
| `503`  | Service Unavailable  | MongoDB no está configurado o no puede completar la operación. |

Los detalles de los errores se devuelven en formato JSON mediante la propiedad `detail`.

### Comprobación de la base de datos

El endpoint:

```http
GET /health/db
```

Permite comprobar la disponibilidad de MongoDB.

Una respuesta exitosa tiene la siguiente estructura:

```json
{
    "status": "ok",
    "database": "connected"
}
```

Si `MONGO_URL` no está configurada, el servidor puede iniciar, pero las operaciones que requieren MongoDB responderán con HTTP 503.

---

## 🧪 Pruebas automatizadas

El proyecto incorpora pruebas utilizando `unittest` y `FastAPI TestClient`.

Para ejecutar las pruebas desde la raíz del repositorio:

```bash
python -m unittest discover -s test -v
```

Las pruebas verifican las solicitudes HTTP generadas por el cliente de consola, el menú de operaciones CRUD y diferentes estados de la API.

No requieren una conexión real a MongoDB.

---

## 🔧 Solución de problemas

### 1. La consola no puede conectarse a la API

- Verifica que el servidor esté ejecutándose.
- Comprueba el valor de `API_BASE_URL`.
- Si utilizas el servidor local, confirma que la dirección sea `http://127.0.0.1:8000`.

### 2. La API responde HTTP 503

- Comprueba que `MONGO_URL` esté configurada.
- Verifica las credenciales de MongoDB.
- Revisa los permisos del usuario de base de datos.
- Comprueba las reglas de acceso de red en MongoDB Atlas.

### 3. Error al instalar dependencias

Utiliza un entorno virtual y ejecuta:

```bash
python -m pip install -r requirements.txt
```

### 4. Error de validación en FastAPI

Consulta la propiedad `detail` de la respuesta HTTP o utiliza Swagger UI en `/docs` para revisar los campos y tipos de datos esperados.

---

## 🔐 Seguridad

Para proteger la aplicación y la información almacenada, se recomienda:

- Mantener las credenciales de MongoDB en variables de entorno.
- No publicar archivos que contengan información sensible.
- No subir archivos `.env` al repositorio.
- Configurar correctamente los permisos de acceso a MongoDB.
- Utilizar conexiones HTTPS en entornos públicos.
- Implementar autenticación y autorización antes de utilizar la API en escenarios productivos.
- Cambiar inmediatamente cualquier credencial que haya sido expuesta.

---

## 🌐 Despliegue

La aplicación cuenta con una dirección de despliegue en Render:

**API publicada:**

[https://fast-api-97xd.onrender.com](https://fast-api-97xd.onrender.com)

**Documentación interactiva:**

[https://fast-api-97xd.onrender.com/docs](https://fast-api-97xd.onrender.com/docs)

El funcionamiento de los endpoints que requieren persistencia depende de la correcta configuración de MongoDB en el entorno de despliegue.

---

## 🎯 Objetivo académico

Este proyecto fue desarrollado como parte del proceso de formación de **Carlos Narváez**, aprendiz del Servicio Nacional de Aprendizaje (SENA).

Su propósito es fortalecer conocimientos y habilidades en programación backend, desarrollo de servicios web, bases de datos NoSQL, arquitectura de software y consumo de APIs REST.

Además, representa una aplicación práctica de los conocimientos adquiridos durante el proceso de formación en desarrollo de software.

---

\<p align="center">   \<strong>Desarrollado por Carlos Narváez\</strong>   \<br>   Aprendiz del Servicio Nacional de Aprendizaje - SENA   \<br>\<br>   \<a href="[https://github.com/22CarlosNarvaez](https://github.com/22CarlosNarvaez)">GitHub\</a> ·   \<a href="[https://github.com/22CarlosNarvaez/Fast_API](https://github.com/22CarlosNarvaez/Fast_API)">Repositorio del proyecto\</a> \</p>

\<p align="center">   \<em>Proyecto académico desarrollado con Python, FastAPI y MongoDB.\</em> \</p>
