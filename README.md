# servus-lan-kit

> Kit de infraestructura *local-first* (LAN / offline-first) con pseudonimización sin login para mediación educativa en aulas sin conectividad confiable.

*Este repositorio está redactado en **dos voces** deliberadamente separadas: una para ingeniería/operaciones y otra para docentes de lenguas/humanidades.*

---

## 1. Para ingeniería e industria tecnológica

### Qué ES (In-Scope)
- **Local-First Classroom Edge:** Stack reproducible y ligero (Ubuntu Server / Nginx / Docker / almacenamiento local) desplegable en una laptop o mini-PC como servidor LAN dentro del salón de clases.
- **Zero-Auth Identity Middleware:** Sanitización determinista de entradas (nombres ES/DE, heurística de dominios institucionales, validación de matrícula) y correlación de identidad mediante `UUID` generado en servidor + huella `SHA-256` sin exponer PII en llaves compuestas.
- **Medium-Independent Transport:** Capa de red local y PWA *offline-first* capaz de servir `bruchstelle-engine` o formularios locales a múltiples dispositivos simultáneos sin depender de internet externo ni cuentas SaaS de terceros.

### Qué NO ES (Non-Goals / Out-of-Scope)
- **No es un servidor en la nube multi-tenant** ni una plataforma SaaS comercial.
- **No implementa OAuth, SSO ni gestión de contraseñas** (descartados explícitamente por fricción operativa en dispositivos móviles de estudiantes).
- **No almacena PII sin sanitizar** para flujos de investigación o exportación analítica.

### Estructura objetivo
```text
servus-lan-kit/
├── docs/
│   ├── ddr/            # Decisiones de diseño situadas en límites materiales del aula
│   └── adr/            # Decisiones de arquitectura (Zero-Auth SHA-256, topología LAN)
├── infra/
│   └── nginx/          # Configuración reproducible de servidor LAN local
└── scripts/            # Middleware de sanitización, hashing SHA-256 y exportación limpia
```

### Decisiones documentadas
- **DDR (Didactic / Design Decision Record):**
  - [`docs/ddr/DDR-001-independencia-de-medio-y-limites-materiales.md`](docs/ddr/DDR-001-independencia-de-medio-y-limites-materiales.md)
- **ADR (Architecture Decision Records):**
  - [`docs/adr/ADR-001-zero-auth-sha256-identity.md`](docs/adr/ADR-001-zero-auth-sha256-identity.md)
  - [`docs/adr/ADR-002-lan-offline-first-topology.md`](docs/adr/ADR-002-lan-offline-first-topology.md)

---

## 2. Para docentes y humanidades (Sin jerga técnica)

### ¿Qué problema real del salón resuelve?
En muchas aulas universitarias públicas el Wi-Fi se cae, los estudiantes olvidan sus contraseñas o las plataformas comerciales exigen cuentas personales y recopilan datos privados. Cuando eso pasa, la clase se detiene por problemas técnicos en lugar de enfocarse en la lengua.

### ¿Cómo funciona en clase?
1. **Sin internet externo:** El docente enciende una red local dentro del salón (usando una computadora portátil o servidor pequeño).
2. **Sin cuentas ni contraseñas:** Los estudiantes se conectan desde su celular, abren la actividad y envían su trabajo sin crear cuentas ni instalar aplicaciones pesadas.
3. **Privacidad protegida desde el inicio:** El sistema limpia errores de escritura comunes en correos o matrículas y reemplaza los datos personales por un código anónimo automático para que el docente pueda revisar y estudiar el proceso del grupo de manera ética y segura.

---

## Linaje y consolidación
Este repositorio consolida la línea **P1 (`ServusLAN`)** junto con las decisiones verificadas de `huhugerman-backend` (`identity-normalization.gs`, `ARCHITECTURAL_DECISIONS.md`) y la capa *offline-first* / PWA de `resilient-api-integration-demo`.
