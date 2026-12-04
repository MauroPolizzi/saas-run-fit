---
name: nueva-migracion
description: Agrega una migración de EF Core a RunFitPlatform de forma segura y compatible hacia atrás. Usalo cuando un cambio de modelo necesite migración.
context: fork
---
1. Confirmá que el cambio de entidades y configuraciones de EF ya está hecho en el módulo.
2. Generá: `dotnet ef migrations add <Nombre> --project src/RunFitPlatform.Api --output-dir Persistence/Migrations`.
3. Leé la migración generada: sin borrados de columnas o tablas con datos, NOT NULL con default o backfill, claves compuestas con `coach_id` donde corresponde.
4. Si hace falta un cambio no compatible, partilo en dos migraciones (expandir y después contraer) y explicalo.
5. Corré los tests de integración afectados (aplican migraciones desde cero).
6. Devolvé el bloque RESULTADO / ARCHIVOS / EJECUTADO / HALLAZGOS / PENDIENTE.
