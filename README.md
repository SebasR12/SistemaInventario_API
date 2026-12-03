<div align="center">

# ⚙️ SistemaInventario_API

**API REST para la gestión de inventarios, stock y movimientos de almacén**

![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=for-the-badge&logo=json&logoColor=white)

[![Frontend](https://img.shields.io/badge/Frontend-Frontend__Inventario-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SebasR12/Frontend_Inventario)
[![Autor](https://img.shields.io/badge/Autor-SebasR12-0A66C2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SebasR12)

</div>

---

> [!NOTE]
> **SistemaInventario_API** es el backend del sistema de inventario. Expone endpoints REST desarrollados con **.NET 8** y **C#**, con persistencia en **SQL Server**, y es consumido por el cliente Blazor [Frontend_Inventario](https://github.com/SebasR12/Frontend_Inventario).

## 📑 Tabla de contenido

- [Características](#-características)
- [Stack tecnológico](#️-stack-tecnológico)
- [Requisitos previos](#-requisitos-previos)
- [Instalación y ejecución](#-instalación-y-ejecución)
- [Endpoints](#-endpoints)
- [Estructura del proyecto](#️-estructura-del-proyecto)
- [Repositorio relacionado](#-repositorio-relacionado)
- [Autor](#-autor)

## 🚀 Características

- 📦 CRUD de productos
- 📥 Registro de entradas y salidas de stock
- 🗄️ Modelo relacional en SQL Server
- 🔗 Comunicación mediante JSON con el frontend Blazor
<!-- TODO: agrega aquí lo que realmente tenga tu API: autenticación JWT, validaciones, Swagger, categorías, proveedores, reportes, etc. -->

## 🛠️ Stack tecnológico

| Capa | Tecnología |
| :--- | :--- |
| **Framework** | ASP.NET Core Web API (.NET 8) |
| **Lenguaje** | C# |
| **Base de datos** | SQL Server |
| **Acceso a datos** | <!-- TODO: Entity Framework Core / Dapper / ADO.NET --> |
| **Documentación** | <!-- TODO: Swagger / OpenAPI, si lo usas --> |

## ✅ Requisitos previos

- [.NET SDK 8.0](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/sql-server) (local, Express o remoto) y [SSMS](https://learn.microsoft.com/sql/ssms/) opcional
- [Git](https://git-scm.com/)

## ⚙️ Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/SebasR12/SistemaInventario_API.git
cd SistemaInventario_API
```

### 2. Crear la base de datos

<!-- TODO: elige lo que aplique a tu proyecto -->
- Si usas migraciones de EF Core: `dotnet ef database update`
- Si usas script SQL: ejecuta `Database/script.sql` en SSMS

### 3. Configurar la cadena de conexión

En `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=SistemaInventarioDB;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

Ajusta el servidor y la autenticación según tu instancia de SQL Server.

### 4. Ejecutar la API

```bash
dotnet restore
dotnet run
```

> [!IMPORTANT]
> Para que el frontend Blazor WebAssembly pueda consumir la API desde el navegador, habilita **CORS** en `Program.cs` con el origen donde corre el frontend.

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
        policy.WithOrigins("https://localhost:5001") // URL de tu frontend
              .AllowAnyHeader()
              .AllowAnyMethod());
});

// ...
app.UseCors("AllowFrontend");
```

## 📡 Endpoints

<!-- TODO: reemplaza esta tabla con tus rutas reales -->

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/productos` | Lista los productos |
| `GET` | `/api/productos/{id}` | Obtiene un producto por ID |
| `POST` | `/api/productos` | Crea un producto |
| `PUT` | `/api/productos/{id}` | Actualiza un producto |
| `DELETE` | `/api/productos/{id}` | Elimina un producto |
| `GET` | `/api/movimientos` | Lista los movimientos de stock |
| `POST` | `/api/movimientos` | Registra una entrada o salida |

## 🏗️ Estructura del proyecto

<!-- TODO: ajusta a tus carpetas reales -->

```text
SistemaInventario_API/
├── Controllers/   # Endpoints de la API
├── Models/        # Entidades y DTOs
├── Data/          # Contexto y acceso a la base de datos
├── Services/      # Lógica de negocio
└── Program.cs     # Punto de entrada y configuración
```

## 🔗 Repositorio relacionado

Esta API es consumida por **[Frontend_Inventario](https://github.com/SebasR12/Frontend_Inventario)**, una SPA desarrollada con Blazor WebAssembly.

## 👤 Autor

**Sebastián Rodríguez Valverde** · [@SebasR12](https://github.com/SebasR12)

Ingeniero Informático | Fullstack Developer (.NET, Blazor, Angular)

---

<div align="center">

⭐ Si te resultó útil este proyecto, considera darle una estrella al repositorio.

</div>
