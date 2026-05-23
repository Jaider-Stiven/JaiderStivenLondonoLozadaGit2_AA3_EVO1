# SalesTrack — Sistema de Registro y Consulta de Clientes/Ventas

## Evidencia: GA7-220501096-AA3-EV01
**Codificación de módulos del software stand-alone, web y móvil**

---

## 🔗 Repositorio

> **Enlace del repositorio GitHub:**
> `https://github.com/NOMBRE_USUARIO/salestrack-GA7-AA3-EV01`
>
> *(Reemplaza NOMBRE_USUARIO con tu usuario de GitHub antes de entregar)*

---

## 📋 Descripción del Proyecto

**SalesTrack** es una aplicación web desarrollada con tecnologías base del frontend:
**HTML5, CSS3 y JavaScript Vanilla (ES6+)**. Permite el registro y consulta de
clientes y sus ventas asociadas, sin dependencia de servidores externos.
Los datos persisten en el navegador mediante **localStorage**.

---

## 🧩 Módulos codificados

| Archivo | Descripción |
|---|---|
| `index.html` | Página de inicio con estadísticas en tiempo real |
| `registro.html` | Formulario de registro de cliente + venta |
| `consulta.html` | Listado, búsqueda y eliminación de registros |
| `css/styles.css` | Hoja de estilos global con variables CSS |
| `js/app.js` | Funciones compartidas: localStorage, formato moneda/fecha |
| `js/registro.js` | Lógica de validación y guardado del formulario |
| `js/consulta.js` | Renderizado de tabla, filtros, exportar CSV |
| `js/dashboard.js` | Actualización de estadísticas en el inicio |

---

## 🗂️ Estructura del proyecto

```
salestrack/
├── index.html          ← Página principal / Dashboard
├── registro.html       ← Módulo de registro
├── consulta.html       ← Módulo de consulta
├── css/
│   └── styles.css      ← Estilos globales (variables CSS, responsivo)
├── js/
│   ├── app.js          ← Capa de datos compartida
│   ├── registro.js     ← Lógica del formulario
│   ├── consulta.js     ← Lógica del listado
│   └── dashboard.js    ← Estadísticas del inicio
└── README.md           ← Este archivo
```

---

## ⚙️ Tecnologías utilizadas

- **HTML5** — Estructura semántica (header, main, section, article, fieldset)
- **CSS3** — Variables CSS, Flexbox, Grid, Media Queries, animaciones
- **JavaScript ES6+** — Módulos por responsabilidad, `localStorage`, `Intl`, validación
- **Google Fonts** — Tipografías Syne + DM Sans

---

## 📐 Estándares de codificación aplicados

- `'use strict'` en todos los archivos JS
- Variables y funciones en **camelCase**
- Constantes en **UPPER_SNAKE_CASE**
- Comentarios **JSDoc** en todas las funciones
- Separación de responsabilidades (un archivo por módulo)
- HTML semántico con atributos `aria` y etiquetas correctas
- CSS con variables (`--color-bg`, `--font-display`, etc.)
- Sin librerías externas (vanilla puro)

---

## 🚀 Cómo ejecutar

1. Clonar o descomprimir el proyecto
2. Abrir el archivo `index.html` en cualquier navegador moderno
3. No requiere servidor ni instalación adicional

---

## 🔧 Funcionalidades

### Módulo de Registro
- Validación en tiempo real campo por campo
- Cálculo automático del total de venta (cantidad × precio)
- Contador de caracteres en observaciones
- Guardado en `localStorage`
- Modal de confirmación al guardar
- Limpiar formulario con un clic

### Módulo de Consulta
- Listado completo de todos los registros
- Búsqueda por nombre, apellido, documento o producto
- Vista detallada de cada registro
- Eliminación individual o masiva
- Exportación a CSV con fecha en el nombre del archivo
- Estadísticas en tiempo real: clientes únicos, ventas, ingresos

---

## 📄 Artefactos del ciclo de software relacionados

Este módulo se desarrolló con base en:
- Diagrama de clases del sistema
- Casos de uso: Registrar Cliente, Consultar Clientes, Eliminar Registro
- Historias de usuario (HU-01, HU-02, HU-03)
- Prototipo de interfaces diseñado previamente
- Informe técnico del plan de trabajo

---

## 👤 Información del aprendiz

- **Programa:** Análisis y Desarrollo de Software
- **Evidencia:** GA7-220501096-AA3-EV01
- **Centro de formación:** SENA
- **Año:** 2024
