---
name: nuevo-endpoint
description: Crea un endpoint nuevo de la API de RunFitPlatform con su autorización, su test de integración y su contrato OpenAPI. Usalo cuando se pida agregar un caso de uso o endpoint.
context: fork
---
Pasos para un endpoint nuevo:

1. Ubicá el módulo y el área. Creá `Modules/<Módulo>/Features/<Área>/<CasoDeUso>.cs` con Request, Response, Handler y Map en un archivo.
2. Registrá el endpoint en `<Módulo>Module.cs` con su política de autorización.
3. Agregá la fila del endpoint a la matriz de autorización (el test de arquitectura falla si falta).
4. Validá la entrada; devolvé errores como ProblemDetails.
5. Escribí el test de integración: caso feliz, otro entrenador (debe dar 404), alumno sin relación activa y usuario anónimo.
6. Si cambia el modelo, generá la migración y anotala para `migration-reviewer`.
7. Corré `dotnet build` y verificá que `openapi/v1.json` se regeneró.
8. Devolvé el bloque RESULTADO / ARCHIVOS / EJECUTADO / HALLAZGOS / PENDIENTE.
