# DDR-001: Independencia de medio y límites materiales del aula

- **Estado:** Aceptado
- **Fecha:** 2026-12-07
- **Ámbito:** Diseño operativo e infraestructura educativa (`servus-lan-kit`)
- **Base teórica:** Manuscrito *«hdl»* (E2, sección 8: *Límites materiales y moralización del trabajo docente*) y principio de independencia de soporte (`03_CORE`).

## Contexto
La adopción tecnológica en educación suele asumir conectividad estable, dispositivos homogéneos y disposición para crear cuentas en plataformas de terceros. En la realidad operativa de la universidad pública, esos supuestos fallan constantemente y trasladan la carga de soporte técnico al docente.

## Decisión
1. **Principio de independencia de medio:** La validez pedagógica de una actividad (como T1–T7) jamás debe depender de tener internet comercial o una plataforma SaaS específica.
2. **Operar dentro de los límites materiales reales:** La infraestructura debe funcionar en red local (LAN) sin internet externo, en navegadores móviles heterogéneos y sin barreras de registro/login.
3. **Ética de datos desde el diseño:** La recolección de entregas para docencia e investigación debe separar identidad operativa de datos analíticos desde el momento de la captura.

## Consecuencias
- **Positivas:** Reduce drásticamente fallos en clase; elimina dependencia de terceros y costos recurrentes; permite pruebas reproducibles en aula real (protocolo de 3+ dispositivos offline).
- **Trade-offs aceptados:** Requiere configuración inicial de hardware local (laptop/mini-PC + router LAN) y sincronización/exportación manual al finalizar la sesión.
