# ADR-001: Identidad sin autenticación (Zero-Auth) con UUID y huella SHA-256

- **Estado:** Aceptado
- **Fecha:** 2026-12-07 (absorbido y consolidado desde `huhugerman-backend`)
- **Ámbito:** Capa de identidad, sanitización y privacidad (`scripts/`)

## Contexto
En actividades de aula con dispositivos móviles de estudiantes:
- Exigir registro/login propio añade complejidad técnica y superficie de fallo sin aportar valor pedagógico.
- Depender de la recolección automática de correo de cuentas externas (ej. Google) provoca desajustes silenciosos cuando el estudiante usa sesiones múltiples o compartidas en el celular.
- Guardar llaves compuestas en texto plano (`email + matrícula + nombre`) expone PII innecesariamente.

## Decisión
**Principio rector:** *Optimizar para la realidad operativa, no para la corrección teórica.*

1. **Sin sistema de autenticación tradicional (Zero-Auth):** Se rechaza login/contraseña para el flujo de entregas en aula.
2. **Sanitización determinista en servidor:**
   - Normalización de nombres compatible con español y alemán (`áéíóúñÑÄäÖöÜüß`).
   - Corrección heurística de typos frecuentes en dominios de correo (ej. `uam.mx` → `azc.uam.mx`).
   - Validación de matrícula (5–10 dígitos o `EXTERNO`), marcando anomalías con banderas explícitas para revisión humana.
3. **UUID inmutable + huella `SHA-256`:**
   - El servidor genera un `UUID` inmutable por registro.
   - La deduplicación y correlación longitudinal se realizan mediante un digest `SHA-256` de `[email, matricula, fullName]` normalizados, evitando exponer PII en tablas de análisis.

## Consecuencias
- **Positivas:** Cero fricción de acceso en salón; trazabilidad longitudinal anónima para investigación; sanitización auditable.
- **Trade-offs aceptados:** No provee control de acceso criptográfico individual (aceptable para evaluación formativa no punitiva en aula presencial/LAN).
