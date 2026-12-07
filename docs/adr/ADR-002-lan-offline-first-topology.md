# ADR-002: Topología LAN Offline-First (`ServusLAN`)

- **Estado:** Aceptado
- **Fecha:** 2026-12-07
- **Ámbito:** Infraestructura local (`infra/`)

## Contexto
Para validar herramientas de mediación docente en aulas sin conectividad confiable, se necesita una topología local reproducible que sirva activos estáticos, medios audiovisuales y endpoints de recolección dentro de una red local aislada.

## Decisión
1. **Stack base ligero:** Ubuntu Server (o contenedor Docker equivalente) + Nginx como reverse proxy / servidor de archivos estáticos y medios locales + SSH para administración.
2. **Compatibilidad PWA / Offline-First:** Los clientes web servidos sobre la LAN deben tolerar desconexiones breves mediante caché local y reintentos resilientes.
3. **Criterio de validación operativa (Hito 1):** Prueba offline documentada con al menos **3 dispositivos simultáneos** conectados a la LAN, enviando y persistiendo registros sanitizados sin acceso a internet externo.

## Consecuencias
- **Positivas:** Latencia casi nula para entrega de audio/video en salón; cero consumo de datos móviles del estudiante; infraestructura auditable y portable.
- **Trade-offs aceptados:** El docente/administrador debe operar el encendido local y el respaldo periódico de las exportaciones.
