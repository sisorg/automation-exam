# Mini Aplicación de Gestión de Clientes - Legacy

Aplicación web estática diseñada para pruebas de automatización (Selenium/Playwright en C#).

## Descripción

Esta es una aplicación corporativa legacy simulada que representa un módulo de gestión de clientes con tecnologías .NET Framework 4.8 legacy: HTML5, jQuery y CSS básico.

## Cómo ejecutar

1. Abrir `src/login.html` en un navegador web.
2. Navegar por las diferentes pantallas usando los botones y enlaces.

**Credenciales de prueba:**
- Usuario: `admin`
- Contraseña: `admin123`

## Flujos funcionales simulados

### 1. Login
- Validación de campos vacíos
- Validación de credenciales (admin/admin123)
- Redirección a pantalla de búsqueda tras login exitoso

### 2. Búsqueda de Clientes
- Filtrado por nombre, email y estado
- Visualización de resultados en tabla
- Navegación a edición de cliente

### 3. Edición de Cliente
- Carga de datos del cliente según ID
- Validación de campos
- Guardado simulado de cambios

### 4. Reporte y Exportación
- Generación de reporte con filtros de fecha y estado
- Exportación de datos a CSV

## Estructura de archivos

```
/src
  ├── login.html
  ├── search.html
  ├── edit.html
  ├── report.html
  └── /assets
      ├── /css
      │   └── styles.css
      └── /js
          ├── app.js
          ├── login.js
          ├── search.js
          ├── edit.js
          └── report.js
```

## Notas técnicas

- Aplicación estática (sin backend real)
- Todos los datos son simulados en el cliente
- IDs estables para facilitar automatización

