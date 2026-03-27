# EIMS — Equipment Issue Management System

## 📌 Descripción

EIMS (Equipment Issue Management System) es una aplicación web diseñada para gestionar equipos tecnológicos y registrar, monitorear y dar seguimiento a incidencias asociadas a dichos equipos dentro de una organización.

El sistema permite mantener trazabilidad del estado de los equipos, optimizar el mantenimiento y mejorar la gestión operativa.

---

## 🎯 Objetivo del proyecto

Este proyecto fue desarrollado como parte de un proceso de aprendizaje y crecimiento profesional, con el objetivo de:

* Aplicar arquitectura backend con Spring Boot
* Diseñar APIs REST escalables
* Modelar bases de datos relacionales correctamente
* Implementar buenas prácticas de desarrollo
* Construir un proyecto sólido para portafolio

---

## 🧠 Problema que resuelve

En muchas organizaciones, la gestión de incidencias de equipos se realiza de forma:

* Desorganizada (Excel, notas, WhatsApp)
* Sin historial de cambios
* Sin control de estados
* Sin trazabilidad

Esto genera:

* Pérdida de información
* Mala gestión del mantenimiento
* Falta de control operativo

EIMS centraliza esta gestión en una plataforma estructurada.

---

## 🛠️ Tecnologías utilizadas

### Backend

* Java
* Spring Boot
* Spring Data JPA
* Spring Validation
* Flyway (migrations)

### Frontend

* React
* TypeScript
* Vite

### Base de datos

* MySQL

### Herramientas

* MySQL Workbench
* Postman
* Git & GitHub

### Futuro

* Docker
* Docker Compose

---

## ⚙️ Funcionalidades principales (MVP)

### Gestión de equipos

* Crear equipos
* Listar equipos
* Ver detalle de equipo
* Actualizar información de equipos

### Gestión de incidencias

* Crear incidencias
* Listar incidencias
* Ver detalle de incidencia
* Cambiar estado
* Cambiar prioridad
* Asignar responsable

### Historial

* Registro de cambios automáticos
* Comentarios sobre incidencias
* Trazabilidad completa

### Dashboard

* Métricas básicas del sistema

---

## 🧱 Arquitectura del proyecto

El proyecto sigue una arquitectura por capas en el backend:

* Controller → Exposición de endpoints
* Service → Lógica de negocio
* Repository → Acceso a datos
* DTO → Contratos de entrada/salida
* Entity → Modelo de base de datos

El frontend está organizado por módulos (feature-based structure).

---

## 📂 Estructura del proyecto

```text
backend/
 └── src/main/java/com/benjamin/eims
      ├── config
      ├── controller
      ├── dto
      ├── entity
      ├── enums
      ├── exception
      ├── mapper
      ├── repository
      ├── service

frontend/
 └── src/
      ├── api
      ├── components
      ├── features
      ├── pages
      ├── routes
```

---

## 🗄️ Modelo de datos

### Entidades principales

* Equipment (equipos)
* Issue (incidencias)
* IssueHistory (historial)
* User (usuarios)

### Relaciones

* Un equipo puede tener múltiples incidencias
* Una incidencia pertenece a un equipo
* Una incidencia tiene historial de cambios
* Usuarios pueden crear y gestionar incidencias

---

## 🔗 Endpoints principales

### Equipment

* POST /api/equipment
* GET /api/equipment
* GET /api/equipment/{id}
* PUT /api/equipment/{id}

### Issue

* POST /api/issues
* GET /api/issues
* GET /api/issues/{id}
* PUT /api/issues/{id}
* PATCH /api/issues/{id}/status
* PATCH /api/issues/{id}/priority
* PATCH /api/issues/{id}/assign

### History

* GET /api/issues/{id}/history
* POST /api/issues/{id}/comments

### Dashboard

* GET /api/dashboard/summary

---

## 🚀 Cómo ejecutar el proyecto

### Backend

1. Clonar repositorio
2. Crear base de datos MySQL
3. Configurar `application.properties`
4. Ejecutar proyecto Spring Boot

### Frontend

1. Navegar a carpeta frontend
2. Instalar dependencias
3. Ejecutar proyecto

---

## 🧩 Roadmap

* [x] Diseño funcional del sistema
* [x] Modelo de base de datos
* [x] Diseño de API
* [x] Implementación módulo Equipment
* [ ] Implementación módulo Issue
* [ ] Implementación historial
* [ ] Dashboard
* [ ] Integración frontend-backend
* [ ] Dockerización
* [ ] Mejoras de rendimiento
* [ ] Autenticación con JWT

---

## 📈 Aprendizajes

Este proyecto permite reforzar conocimientos en:

* Diseño de APIs REST
* Arquitectura backend
* Modelado de datos relacional
* Manejo de estados de negocio
* Buenas prácticas en desarrollo

---

## 👨‍💻 Autor

**Felix Benjamin Ogando Peguero**

* GitHub: https://github.com/BenjaZzzz
* LinkedIn: https://www.linkedin.com/in/felix-benjamin-ogando-peguero-b807a5267/

---

## 📌 Estado del proyecto

🚧 En desarrollo
