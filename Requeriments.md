# 📄 Requerimientos Funcionales – Mini Aplicación Legacy para Evaluación QA Automation

**Propósito:** Documento funcional para entregar al candidato como parte del examen técnico.  
**Ámbito:** Simula un módulo simple de una aplicación corporativa legacy basada en HTML5 + jQuery  
(la empresa real utiliza .NET Framework 4.8, C#, MSSQL, Jira).

---

# 1. Introducción

Este documento describe los **requerimientos funcionales** de una mini aplicación web **estática**.

Incluye cuatro pantallas simuladas:

1. Login  
2. Búsqueda de clientes  
3. Edición de cliente  
4. Reporte y exportación

El candidato deberá diseñar un framework de automatización (en C#) basado en estos flujos.

---

# 2. Alcance de la Aplicación

La aplicación simula un sistema interno de **Gestión de Clientes**.  
No existe backend real; toda la lógica ocurre en el **frontend** mediante JavaScript.

El objetivo es replicar patrones típicos de sistemas legacy:

- Formularios con IDs explícitos  
- Tablas HTML tradicionales  
- Validaciones básicas en cliente  
- Navegación simple entre pantallas  
- Estilos y estructuras no modernas  

Esta simplicidad es intencional para que el QA pueda centrarse en:

- Diseño del framework  
- Estrategia de pruebas  
- Calidad del código de automatización  

---

# 3. Usuarios y Roles

La aplicación simula un rol único:

| Rol              | Descripción |
|------------------|-------------|
| **Administrador** | Usuario genérico con acceso a las 4 pantallas. |

Credenciales válidas:

```
Usuario: admin
Contraseña: admin123
```

Cualquier otra combinación debe ser rechazada.

---

# 4. Descripción de Pantallas y Requerimientos

---

## 4.1 Pantalla: Login

### Objetivo
Permitir que el usuario ingrese sus credenciales para acceder al sistema.

### Reglas funcionales
1. Ambos campos (**usuario**, **contraseña**) son obligatorios.  
2. Si las credenciales son:
   - Usuario: `admin`
   - Contraseña: `admin123`
   se debe redirigir a **search.html**.  
3. Credenciales incorrectas → mensaje: **"Credenciales inválidas"**.  
4. El mensaje debe mostrarse dentro de la pantalla, sin pop-ups.

### Elementos UI esperados
- Input usuario (`txtUserName`)
- Input contraseña (`txtPassword`)
- Botón login (`btnLogin`)
- Mensaje de error (`lblError`)

---

## 4.2 Pantalla: Búsqueda de Clientes

### Objetivo
Permitir buscar clientes por criterios básicos.

### Criterios de búsqueda
- Nombre  
- Email  
- Estado (Activo / Inactivo)

### Reglas funcionales
1. La tabla debe cargar **todos** los clientes al abrir la pantalla.  
2. Presionar **Buscar** filtra los resultados.  
3. La búsqueda es en memoria (JS).  
4. Cada fila debe incluir un botón **Editar**, que lleve a: **edit.html?id={ClientID}**.
5. Mostrar usuario autenticado: 
    - “Usuario: admin”

### Datos simulados
| ID | Nombre       | Email              | Estado   |
|----|--------------|--------------------|----------|
| 1  | Juan Pérez   | juan@example.com   | Activo   |
| 2  | Ana Gómez    | ana@example.com    | Inactivo |
| 3  | Carlos Ruiz  | carlos@example.com | Activo   |

### Elementos UI esperados
- Inputs: `txtName`, `txtEmail`, `ddlStatus`
- Botón buscar: `btnSearch`
- Tabla resultados: `tblResults`
- Botón editar por fila: `btnEdit_<id>`

---

## 4.3 Pantalla: Edición de Cliente

### Objetivo
Editar los datos de un cliente seleccionado.

### Reglas funcionales
1. Leer el parámetro `id` desde la query string.  
2. Cargar datos simulados según el ID.  
3. Campos editables:
    - Nombre
    - Email
    - Teléfono
    - Estado

4. Validaciones:
    - Ningún campo vacío  
    - Email con formato válido  

5. Presionar **Guardar**:
    - Validaciones fallidas → mensaje de error  
    - Validaciones correctas → mensaje: **“Cliente guardado correctamente”**

6. No se guarda nada realmente (no hay backend).  
7. Botón **Volver** retorna a search.html.

### Elementos UI esperados
- Inputs: `txtName`, `txtEmail`, `txtPhone`
- Dropdown estado: `ddlStatus`
- Botón guardar: `btnSave`
- Botón volver: `btnBack`
- Mensajes: `lblError`, `lblSuccess`

---

## 4.4 Pantalla: Reporte / Exportación

### Objetivo
Permitir generar y exportar un reporte de clientes.

### Filtros
  - Fecha desde  
  - Fecha hasta  
  - Estado (Activo / Inactivo)

### Reglas funcionales
1. **Generar Reporte**:
    - Validar que al menos un filtro esté completo  
    - Mostrar tabla con datos simulados

2. **Exportar a CSV**:
    - Descargar archivo CSV con el contenido del reporte

3. Debe mostrarse:  
    - **“Reporte generado correctamente”**

### Elementos UI esperados
- Inputs: `txtFromDate`, `txtToDate`
- Dropdown estado: `ddlStatusReport`
- Botones: `btnGenerate`, `btnExport`
- Tabla: `tblReport`
- Mensaje: `lblReportMsg`

---

# 5. Reglas Generales

1. Cada pantalla es un archivo HTML independiente.  
2. Lógica implementada con **JavaScript + jQuery**.  
3. IDs deben ser:
    - Claros  
    - Estables  
    - Predecibles  
4. Prohibido usar frameworks modernos (React, Angular, Vue).  
5. Diseño básico, estilo legacy.

---

# 6. Navegación entre Pantallas

```
login → search → edit → search
search → report
```

Flujos principales:

1. Login correcto → Búsqueda  
2. Búsqueda → Edición  
3. Edición → Guardar  
4. Edición → Volver  
5. Búsqueda → Reporte  

---

# 7. Escenarios para automatizar

### Login
- Credenciales correctas  
- Credenciales incorrectas  
- Campos vacíos  

### Búsqueda
- Búsqueda por nombre  
- Búsqueda por email  
- Filtro por estado  
- Validación de tabla filtrada  
- Acceso a edición  

### Edición
- Carga por ID  
- Campos vacíos  
- Email inválido  
- Guardado exitoso  

### Reporte
- Generación con filtros  
- Validación de mensaje de éxito  
- Exportación CSV  

---

# 8. Limitaciones (intencionales)

- No hay backend  
- No se guardan cambios  
- Datos hardcodeados  
- Sin seguridad real  
- Sin frameworks modernos

---

# 9. Objetivo del Examen para el Candidato

El candidato deberá:

- Diseñar un framework de automatización escalable en C#  
- Usar buenas prácticas (POM, esperas, reporting)  
- Automatizar flujos seleccionados  
- Explicar decisiones técnicas  
- Proponer una estrategia de automatización  
- Diseñar un plan de trabajo para QA juniors  
- Presentar roadmap y arquitectura  

---
