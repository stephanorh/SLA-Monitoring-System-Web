<div align="center">

# 📊 SLA Monitoring System - Web

### Sistema de Control y Seguimiento de Indicadores SLA

**Plataforma web empresarial** para la gestión integral, monitoreo en tiempo real y análisis de **Service Level Agreements (SLA)**. Sistema diseñado para el seguimiento de indicadores de servicio, gestión de solicitudes, alertas automáticas y generación de reportes analíticos.

![.NET](https://img.shields.io/badge/.NET_9.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js_3.4-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![Quasar](https://img.shields.io/badge/Quasar_2.16-1976D2?style=for-the-badge&logo=quasar&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15+-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

### 🎓 Proyecto Académico-Empresarial

**Alianza:** [Tata Consultancy Services](https://www.tcs.com/) & [Universidad ESAN](https://www.ue.edu.pe/pregrado/)  
**Programa:** Desarrollo de Aplicaciones Web | Ciclo 7 - 2025  
**Propuesta:** Proyecto Final presentado por TCS para validación de competencias en arquitectura moderna, APIs REST, seguridad (OWASP) y desarrollo full-stack.

</div>

---

## 📱 Versiones del Sistema

| Plataforma | Repositorio | Estado |
|------------|-------------|--------|
| **🌐 Web** (Este repo) | [SLA-Monitoring-System-Web](https://github.com/stephanorh/SLA-Monitoring-System-Web) | ✅ Completado |
| **📱 Móvil** | [SLA-Monitoring-System-Mobile](https://github.com/stephanorh/SLA-Monitoring-System-Mobile) | ✅ Completado |

---

## 🔗 Arquitectura del Proyecto Web

| Componente | Repositorio | Tecnología |
|------------|-------------|------------|
| **Backend API** | [API.backend.singula](https://github.com/stephanorh/API.backend.singula.git) | .NET 9 + PostgreSQL + EF Core |
| **Frontend Web** | [Singula.Frontend](https://github.com/stephanorh/Singula.Frontend.git) | Vue 3 + Quasar Framework + Pinia |

---

## 📋 Tabla de Contenidos

- [🎯 Características Principales](#-características-principales)
- [📸 Capturas del Sistema](#-capturas-del-sistema)
- [🛠️ Stack Tecnológico](#️-stack-tecnológico)
- [📐 Arquitectura](#-arquitectura)
- [🚀 Instalación](#-instalación-y-configuración)
- [📚 Documentación](#-documentación-adicional)
- [👥 Equipo](#-equipo-de-desarrollo)

---

## 🎯 Características Principales

<table>
<tr>
<td width="50%">

### 🔐 Autenticación y Seguridad
- Autenticación JWT con tokens Bearer
- Encriptación BCrypt para contraseñas
- Control de acceso basado en roles
- Validación de credenciales
- Gestión de sesión de usuario

### 📊 Dashboard de Indicadores
- KPIs de cumplimiento de SLAs
- Gráficos interactivos por área y prioridad
- Filtros por fecha, área y tipo de SLA
- Visualización de estados en tiempo real
- Análisis de tendencias históricas

### 📁 Gestión de Solicitudes
- Carga masiva desde archivos Excel
- Registro manual mediante formularios
- Validación de datos obligatorios
- Asignación de áreas y prioridades
- Seguimiento de solicitudes

### 🔮 Análisis Predictivo
- Proyección de tendencias de cumplimiento
- Análisis de factores de influencia
- Predicciones basadas en datos históricos
- Simulador de escenarios
- Visualización de predicciones

</td>
<td width="50%">

### 📄 Reportes PDF
- Generación de reportes ejecutivos
- Filtros por tipo de SLA y fechas
- Estadísticas de cumplimiento
- Indicadores visuales de semáforo
- Análisis por bloques tecnológicos

### 🔔 Sistema de Notificaciones
- Centro de notificaciones en tiempo real
- Configuración de alertas por email
- Notificaciones de incumplimientos
- Alertas de SLAs próximos a vencer
- Historial de notificaciones enviadas

### ⚙️ Configuración del Sistema
- Gestión de áreas funcionales
- Configuración de niveles de prioridad
- Definición de tipos de SLA personalizados
- Configuración de tiempos límite
- Multiplicadores de prioridad

### 👤 Gestión de Perfil
- Actualización de datos personales
- Cambio de contraseña seguro
- Validación de formatos de datos
- Información de contacto
- Configuración de usuario

</td>
</tr>
</table>

---

## 🛠️ Stack Tecnológico

### Backend (.NET 9)

```mermaid
graph LR
    A[ASP.NET Core 9] --> B[PostgreSQL 15]
    A --> C[Entity Framework Core]
    A --> D[JWT + BCrypt]
    A --> E[Swagger/OpenAPI]
    A --> F[Resend Email API]
```

| Categoría | Tecnologías | Versión |
|-----------|-------------|---------|
| **Framework** | ASP.NET Core | 9.0 |
| **Base de Datos** | PostgreSQL | 15+ |
| **ORM** | Entity Framework Core (Npgsql) | 9.0.4 |
| **Autenticación** | JWT Bearer + BCrypt.Net | 9.0.11 / 4.0.3 |
| **Documentación** | Swagger/OpenAPI (Swashbuckle) | 6.6.2 |
| **Email Service** | Resend API | 0.2.1 |
| **Tokens** | System.IdentityModel.Tokens.Jwt | 8.15.0 |
| **Arquitectura** | Clean Architecture + Repository Pattern | - |
| **Containerización** | Docker + Docker Compose | Latest |

### Frontend (Vue 3 + Quasar)

```mermaid
graph LR
    A[Vue 3] --> B[Quasar Framework]
    B --> C[Pinia Store]
    B --> D[Vue Router]
    B --> E[Axios]
    B --> F[Chart.js]
    B --> G[ExcelJS + jsPDF]
```

| Categoría | Tecnologías | Versión |
|-----------|-------------|---------|
| **Framework** | Vue.js (Composition API) | 3.4.18 |
| **UI Framework** | Quasar Framework | 2.16.0 |
| **Gestión de Estado** | Pinia | 3.0.1 |
| **Router** | Vue Router | 4.0 |
| **HTTP Client** | Axios | 1.2.1 |
| **Gráficos** | Chart.js + Vue-ChartJS | 4.5.1 / 5.3.3 |
| **Exportación** | ExcelJS + jsPDF + jsPDF-AutoTable | 4.4.0 / 3.0.3 / 5.0.2 |
| **Build Tool** | Vite (Quasar CLI) | 2.1.0 |
| **Lenguaje** | JavaScript | - |

**✨ Características UI:**
- ✅ Diseño Material Design responsivo
- ✅ Componentes reutilizables y modulares
- ✅ Interfaz intuitiva y consistente
- ✅ Formularios con validación en tiempo real

---

## 📐 Arquitectura

### 🔄 Flujo de Comunicación

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Frontend (Vue)
    participant A as API (.NET)
    participant D as PostgreSQL
    
    U->>F: Interacción
    F->>F: Validación (Pinia Store)
    F->>A: HTTP Request (JWT)
    A->>A: Validación JWT
    A->>A: Lógica de Negocio (Services)
    A->>D: Query (EF Core)
    D-->>A: Datos
    A-->>F: JSON Response
    F-->>U: Vista Actualizada
```

### 🏗️ Estructura Backend

```
API.backend.singula/
├── API.backend.singula/          # Capa de Presentación (API)
│   ├── Controllers/              # 22 Controladores REST
│   │   ├── UsuariosController    # Autenticación y perfil
│   │   ├── DashboardController   # Métricas y KPIs
│   │   ├── SolicitudController   # Gestión de solicitudes
│   │   ├── ReporteController     # Generación de reportes PDF
│   │   ├── ConfigSlaController   # Configuración de SLAs
│   │   ├── NotificacionEmailController # Notificaciones email
│   │   └── ...                   # Catálogos (Áreas, Prioridades, etc.)
│   ├── Program.cs                # Configuración e inyección
│   └── appsettings.json          # Configuraciones
│
├── Singula.Core/                 # Capa de Dominio y Lógica
│   ├── Core/
│   │   └── Entities/             # Entidades del dominio
│   ├── Services/                 # Lógica de negocio
│   │   └── Dto/                  # Data Transfer Objects
│   ├── Repositories/             # Acceso a datos
│   ├── Infrastructure/
│   │   └── Data/                 # DbContext y configuración
│   ├── Mapping/                  # Perfiles AutoMapper
│   └── Migrations/               # Migraciones EF Core
│
├── docs/                         # Documentación técnica
├── postman/                      # Colecciones para testing
└── docker-compose.yml            # Orquestación de servicios
```

### Estructura Frontend

```
Singula.Frontend/
├── src/
│   ├── pages/                    # Páginas/Vistas principales
│   │   ├── LoginPage.vue         # Autenticación
│   │   ├── DashboardPage.vue     # Dashboard ejecutivo
│   │   ├── AdministrarPage.vue   # Gestión de solicitudes
│   │   ├── ReportsPage.vue       # Reportes PDF
│   │   ├── ConfigPage.vue        # Configuración del sistema
│   │   ├── NotificationsPage.vue # Centro de notificaciones
│   │   ├── NotificacionEmailPage.vue # Config Email
│   │   ├── PredictivePage.vue    # Análisis predictivo
│   │   └── ProfilePage.vue       # Perfil de usuario
│   │
│   ├── components/               # Componentes reutilizables
│   │   ├── FileUpload.vue        # Carga de archivos
│   │   ├── ManualEntryForm.vue   # Formularios
│   │   └── ...                   # Charts, Tables, Dialogs
│   │
│   ├── stores/                   # Gestión de estado (Pinia)
│   │   ├── authStore.js          # Autenticación
│   │   ├── slaStore.js           # Datos de SLA
│   │   ├── configStore.js        # Configuraciones
│   │   └── notificationStore.js  # Notificaciones
│   │
│   ├── services/                 # Servicios API
│   │   ├── api.js                # Instancia Axios
│   │   ├── authService.js        # Auth endpoints
│   │   ├── slaService.js         # SLA endpoints
│   │   └── reportService.js      # Reportes endpoints
│   │
│   ├── router/                   # Configuración de rutas
│   │   ├── index.js              # Router instance + guards
│   │   └── routes.js             # Definición de rutas
│   │
│   ├── layouts/                  # Layouts principales
│   │   └── MainLayout.vue        # Layout con sidebar/header
│   │
│   ├── boot/                     # Plugins y configuraciones
│   └── assets/                   # Recursos estáticos
│
├── public/                       # Archivos públicos
├── docs/                         # Documentación del proyecto
└── quasar.config.js              # Configuración de Quasar
```

### 🔐 Arquitectura de Seguridad

```mermaid
graph TD
    A[Usuario] -->|Credenciales| B[UsuariosController]
    B -->|Valida| C[UsuarioService]
    C -->|BCrypt| D[Password Hash]
    D -->|OK| E[Genera JWT Token]
    E -->|Token| F[Cliente]
    F -->|Requests + Token| G[JWT Middleware]
    G -->|Valida Token| H[Autorización]
    H -->|Acceso| I[Controller Actions]
```

### 📊 Patrones de Diseño Implementados

| Patrón | Descripción | Implementación |
|--------|-------------|----------------|
| **🏛️ Clean Architecture** | Separación de responsabilidades en capas | Backend estructurado en capas (Presentación, Dominio, Infraestructura) |
| **🔄 Repository Pattern** | Abstracción del acceso a datos | `IRepository<T>`, `EfRepository<T>` |
| **💉 Dependency Injection** | Inyección de dependencias | Contenedor IoC nativo de .NET Core |
| **🎭 DTO Pattern** | Transferencia de datos optimizada | DTOs para comunicación API-Cliente |
| **🛡️ Middleware Pattern** | Cross-cutting concerns | JWT Authentication, CORS, Exception Handling |
| **📦 Service Layer** | Lógica de negocio centralizada | Services con inyección de repositorios |

---

## 📸 Capturas del Sistema

### 🔐 Inicio de Sesión

Pantalla de autenticación con validación de credenciales y diseño minimalista.

<img width="1918" height="910" alt="login" src="https://github.com/user-attachments/assets/3cc097a2-a77f-429f-8faa-ef1269cdc195" />

---

### 📊 Dashboard de Indicadores

Vista principal del sistema que muestra KPIs de cumplimiento de SLAs, gráficos interactivos por área y prioridad, con filtros dinámicos por fecha, área, tipo de SLA y estado de cumplimiento para análisis en tiempo real.

<img width="1920" height="1184" alt="dashboard" src="https://github.com/user-attachments/assets/36cb136a-3651-4ebe-aa69-a0b9972be2a5" />

---

### 📁 Administrar - Registro de Solicitudes

Módulo con dos opciones de registro: **Carga Masiva desde Excel** para importar múltiples solicitudes con validación de formato y campos obligatorios, y **Registro Manual** mediante formulario interactivo. Ambas opciones permiten asignar áreas, prioridades y tipos de SLA configurados en el sistema.

<img width="1920" height="999" alt="registro_solicitudes" src="https://github.com/user-attachments/assets/9dd9fa60-a8a5-4301-8895-c793b9f7ff6a" />
<br><br>
<img width="1920" height="1222" alt="registro_solicitudes2" src="https://github.com/user-attachments/assets/5b6b2ee7-4b6b-4cf2-a46f-549131e8c220" />

---

### 🔮 Análisis Predictivo

Módulo de predicciones basadas en Machine Learning que proyecta tendencias de cumplimiento, analiza factores de influencia (volumen, complejidad, prioridad, estacionalidad) y ofrece un simulador de escenarios para planificación proactiva.

<img width="1920" height="1376" alt="prediccion" src="https://github.com/user-attachments/assets/313b784e-a84f-4b9e-901f-2f911d45cc90" />

---

### 🔔 Centro de Notificaciones

Panel centralizado de notificaciones con resumen de incumplimientos y alertas de riesgo en tiempo real. Incluye acciones rápidas para acceder a Dashboard, Análisis Predictivo e Informes. Desde este módulo se accede a la **Configuración de Notificaciones por Email** que permite activar alertas automáticas para incumplimientos, alertas próximas a vencer y resúmenes periódicos, con historial de envíos.

<img width="1920" height="912" alt="notificaciones" src="https://github.com/user-attachments/assets/a9a22e06-c8f9-484b-ba17-0871470dc604" />
<br><br>
<img width="1920" height="912" alt="notificaciones2" src="https://github.com/user-attachments/assets/b9aaf6a7-0b44-4a8b-ab77-bf9a432fa18c" />

---

### 📄 Reportes PDF

Generación de reportes ejecutivos en formato PDF con filtros configurables por tipo de SLA, rango de fechas y bloques tecnológicos. Presenta estadísticas de cumplimiento, total de incidencias, tiempos promedio y análisis detallado con indicadores visuales de semáforo.

<img width="1920" height="1627" alt="reportes" src="https://github.com/user-attachments/assets/7c7bff0f-cc9d-4ca8-9d50-69d6676d2164" />

---

### ⚙️ Configuración del Sistema

Panel de configuración centralizado con tres secciones: **Áreas** para organizar bloques funcionales, **Niveles de Prioridad** (Crítica, Alta, Media, Baja) con multiplicadores de tiempo, y **Tipos de SLA** con tiempos límite personalizables.

<img width="1920" height="963" alt="configuracion" src="https://github.com/user-attachments/assets/74067d64-80c9-455b-966e-1ce7586e54e7" />

---

### 👤 Perfil de Usuario

Gestión de información personal del usuario (nombre, apellidos, correo corporativo, documento de identidad) y cambio de contraseña con validaciones de seguridad (mayúsculas, minúsculas, números y caracteres especiales).

<img width="1920" height="1093" alt="configuracion_perfil" src="https://github.com/user-attachments/assets/3777b4db-debe-49a2-b83b-4f5b3e9aa38a" />

---

## 🚀 Instalación y Configuración

### Requisitos Previos

**Backend:**
- .NET 9 SDK
- PostgreSQL 15+
- Docker (opcional)

**Frontend:**
- Node.js 18+ (recomendado 20+)
- npm o yarn

### Instalación del Backend

```bash
# Clonar el repositorio
git clone https://github.com/stephanorh/API.backend.singula.git
cd API.backend.singula

# Restaurar dependencias
dotnet restore

# Configurar cadena de conexión en appsettings.json
# ConnectionStrings:DefaultConnection: "Host=localhost;Database=TCBD;Username=postgres;Password=tu_password"

# Aplicar migraciones
dotnet ef database update --project Singula.Core

# Ejecutar el proyecto
cd API.backend.singula
dotnet run
```

**Con Docker:**
```bash
# Iniciar servicios (API + PostgreSQL)
docker-compose up -d
```

La API estará disponible en: `https://localhost:7002` o `http://localhost:5000`

### Instalación del Frontend

```bash
# Clonar el repositorio
git clone https://github.com/stephanorh/Singula.Frontend.git
cd Singula.Frontend

# Instalar dependencias
npm install

# Configurar URL del backend en src/services/api.js
# baseURL: 'https://localhost:7002'

# Iniciar en modo desarrollo
npm run dev
# o
quasar dev
```

La aplicación estará disponible en: `http://localhost:9000`

### Construcción para Producción

**Backend:**
```bash
dotnet publish -c Release -o ./publish
```

**Frontend:**
```bash
npm run build
# o
quasar build
```

---

## 📚 Documentación Adicional

| Documento | Descripción |
|-----------|-------------|
| [Manual Técnico](https://github.com/stephanorh/API.backend.singula/blob/master/docs/TECHNICAL_MANUAL.md) | Arquitectura del sistema y guía de desarrollo |
| [Manual de Usuario](https://github.com/stephanorh/API.backend.singula/blob/master/docs/USER_MANUAL.md) | Guía completa de uso del sistema |
| [Sistema de Autenticación](https://github.com/stephanorh/Singula.Frontend/blob/master/AUTHENTICATION_SYSTEM.md) | Documentación de seguridad y JWT |
| [Arquitectura Frontend](https://github.com/stephanorh/Singula.Frontend/blob/master/ARCHITECTURE.md) | Flujos de datos y componentes |
| [Guía de Despliegue](https://github.com/stephanorh/Singula.Frontend/blob/master/DEPLOYMENT_GUIDE.md) | Instrucciones de producción |
| [Colecciones Postman](https://github.com/stephanorh/API.backend.singula/tree/master/postman) | Testing de endpoints API |

---

## 👥 Equipo de Desarrollo

<div align="center">

### 🎓 Universidad ESAN - Alianza TCS

**Proyecto Final:** Desarrollo de Aplicaciones Web  
**Ciclo:** 7 - 2025  
**Alianza:** Tata Consultancy Services & Universidad ESAN

#### Entregas del Proyecto
✅ **Versión Web** (Este repositorio) - Completado  
✅ **Versión Móvil** - [Ver repositorio](https://github.com/stephanorh/SLA-Monitoring-System-Mobile)

</div>

---

## 🤝 Contribuciones

Este proyecto fue desarrollado como parte de un proyecto académico. Para reportes de bugs o sugerencias:

- **Issues Backend:** [API.backend.singula/issues](https://github.com/stephanorh/API.backend.singula/issues)
- **Issues Frontend:** [Singula.Frontend/issues](https://github.com/stephanorh/Singula.Frontend/issues)

---

## 📄 Licencia

Este proyecto fue desarrollado como parte del programa académico de la **Universidad ESAN** en colaboración con **Tata Consultancy Services (TCS)** para el curso de Desarrollo de Aplicaciones Web - 2025.

---

<div align="center">

**SLA Monitoring System - Web Platform**  
*Control y Seguimiento de Indicadores de Nivel de Servicio*

[⬆ Volver arriba](#-sla-monitoring-system---web)

</div>

