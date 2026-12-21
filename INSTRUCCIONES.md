# Reporte de inventario con filtro de categoría

**Estudiante:** Luis Quintero

## Ejecución

Requiere .NET 10, MySQL 8.0.16 o posterior y la base Northwind del curso (ver `base-datos/README.md`).

Desde la carpeta `NorthwindReportes`:

```powershell
dotnet restore
dotnet user-secrets set "ConnectionStrings:Northwind" "Server=localhost;Port=3306;Database=northwind;User ID=TU_USUARIO;Password=TU_CLAVE;"
dotnet run --launch-profile http
```

Abrir http://localhost:5183/reporte, elegir límite y categoría y generar. Para el PDF: Ctrl+P y "Guardar como PDF".
