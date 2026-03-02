#  Sistema de Gestión de Recursos Humanos (Full Stack)

Aplicación Full Stack desarrollada para la administración eficiente de empleados. Este proyecto demuestra la integración completa entre un backend robusto en Java y una interfaz de usuario dinámica y reactiva.

##  Stack Tecnológico
**Backend (API REST):**
* Java 21 (LTS)
* Spring Boot (Spring Web, Spring Data JPA)
* MySQL (Base de datos relacional con auto-generación DDL)
* Lombok (Reducción de código repetitivo)

**Frontend (SPA):**
* React JS (Hooks: `useState`, `useEffect`)
* React Router Dom (Navegación sin recargas)
* Axios (Consumo de API REST)
* Bootstrap (Diseño responsivo e interfaz de usuario)

##  Arquitectura y Funcionalidades
El sistema sigue una arquitectura Cliente-Servidor separada:
1. **API RESTful (Backend):** Expone endpoints protegidos con control de CORS para gestionar las operaciones. Implementa manejo de excepciones personalizadas (`RecursoNoEncontradoExcepcion`).
2. **Interfaz Reactiva (Frontend):** Consume la API y maneja el estado global de la aplicación, permitiendo un flujo de trabajo ágil.

**Operaciones CRUD Implementadas:**
* **Listar:** Visualización en tiempo real de todos los empleados con formato de moneda dinámico.
* **Agregar:** Formulario controlado para registrar nuevos trabajadores.
* **Editar:** Carga automática de datos mediante parámetros de URL (`useParams`) para actualización.
* **Eliminar:** Borrado de registros con actualización de estado inmediata en el DOM.

##  Cómo ejecutar el proyecto localmente

### 1. Base de Datos
* Crear una base de datos en MySQL llamada `recursos_humanos_db`.
* Spring Boot generará las tablas automáticamente gracias a la propiedad `ddl-auto=update`.

### 2. Backend (Spring Boot)
* Configurar usuario y contraseña de MySQL en `application.properties`.
* Ejecutar la clase principal desde tu IDE (IntelliJ IDEA). El servidor iniciará en el puerto `8080`.

### 3. Frontend (React)
* Navegar a la carpeta del frontend por terminal.
* Ejecutar `npm install` para descargar las dependencias.
* Ejecutar `npm start` para iniciar la interfaz gráfica en el puerto `3000`.