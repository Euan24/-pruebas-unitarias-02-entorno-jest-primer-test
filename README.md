# 02 Entorno, Jest y primer test

Sigue las instrucciones delineadas en el [documento de la lección](https://hub.hybridge.education/doc/2-entorno-jest-y-primer-test-unitario-Vq9XIyWdew). Deberás crear los archivos necesarios y escribir la prueba unitaria que pruebe el endpoint `/tareas`.

Al terminar, toma una captura de pantalla de tu terminal con el resultado de la ejecución. Finalmente, sube tus cambios a tu repositorio de Github.


## Implementación académica — Emilio Flores Euan

### Objetivo

Desarrollar una API REST para la gestión de tareas e implementar
pruebas automatizadas para validar su funcionamiento.

### Tecnologías utilizadas

- Node.js
- Express.js
- TypeScript
- Jest
- Supertest
- Git y GitHub

### Funcionalidades implementadas

- Consulta de tareas mediante GET /tareas.
- Creación de tareas mediante POST /tareas.
- Validación de título y descripción.
- Arquitectura basada en rutas, controladores y servicios.
- Pruebas de escenarios exitosos y de error.
- Medición de cobertura de código.

### Instalación

    npm install

### Ejecución de pruebas

    npm test

### Reporte de cobertura

    npm test -- --coverage

### Resultados obtenidos

| Métrica | Cobertura |
|---|---:|
| Sentencias | 100% |
| Ramas | 100% |
| Funciones | 100% |
| Líneas | 100% |

Resultados obtenidos durante la ejecución académica de Jest
sobre los archivos incluidos en el reporte de cobertura.

### Contexto académico

Proyecto desarrollado como parte de la formación en Ingeniería
en Desarrollo de Inteligencia Artificial en Hybridge Education,
a partir de un repositorio base proporcionado por la institución.
