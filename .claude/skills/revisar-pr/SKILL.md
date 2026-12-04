---
name: revisar-pr
description: Revisa los cambios de la rama actual antes de abrir un PR en RunFitPlatform, delegando en los revisores y juntando sus resultados.
---
1. Mirá `git diff master...HEAD --stat` para saber qué tocó la rama.
2. En paralelo:
   - `test-runner` con las suites afectadas.
   - `security-reviewer` si hay endpoints, consultas, autenticación o datos de salud.
   - `migration-reviewer` si hay archivos en `Persistence/Migrations/`.
3. Si algo de `docs/` quedó desactualizado, llamá a `docs-keeper`.
4. Juntá los bloques de cada agente en una tabla: agente, resultado, hallazgos bloqueantes.
5. Si no hay bloqueantes, prepará la descripción del PR según "Calidad, Git y PR" de CLAUDE.md.
