# Plataforma de Inteligencia Comercial con asistente de IA (Commercial AI)

> Sistema en producción · Grupo BT Travel · Sep 2026 – presente · 296 commits · desarrollo individual

## El problema
El área comercial armaba a mano los reportes de ventas a partir de exportaciones del ERP. No tenía una vista única de cada agencia cliente ni alertas cuando una agencia dejaba de comprar.

## Qué construí
- **CRM de captación**: prospectos en vista kanban, actividades, agenda y contactos.
- **Analítica de ventas**:
  - Dashboard ejecutivo y rankings.
  - Ventas por producto (aéreo, hotel, traslados).
  - Cobertura por zona.
  - Alertas de inactividad y recuperación de clientes.
- **Perfil 360 de cada agencia**: ventas, cartera, contactos e historial en una sola pantalla.
- **Importaciones masivas** desde el ERP con progreso en tiempo real y conciliación con boletos aéreos.
- **Control de acceso** con 5 roles (admin, dirección, comercial, ejecutivo, gerente de productos):
  - Modo "ver como otro usuario".
  - Costos y márgenes visibles solo para admin.
  - Log de auditoría.
- **Asistente de IA** integrado como chat dentro de la app.

## Arquitectura
```mermaid
flowchart LR
  U[Usuario] --> F[React 19 + Vite]
  F --> B[API Express · capas routes/controllers/services/repositories]
  B --> DB[(MySQL 8 · Prisma · 47 modelos)]
  F -->|chat| N[n8n]
  N --> O[Agente OpenAI · 22 herramientas]
  O -->|API de solo lectura · hereda permisos del usuario| B
```
- **Tamaño**: ~180 endpoints REST en 25 archivos de rutas, ~57 servicios y 17 módulos de página.
- **Design system propio** en CSS, con componentes reutilizables: tablas, filtros y combobox con búsqueda.
- **Decisiones documentadas como ADRs**, por ejemplo: la llave del ERP como identificador externo, e importaciones por lotes que guardan también la data cruda.

## El asistente de IA
- El agente responde preguntas como *"¿qué agencias dejaron de comprar este mes?"* usando 22 herramientas HTTP: perfil 360, ventas, alertas, briefing, inteligencia de producto, etc.
- **Seguridad**: las herramientas llaman a una API de solo lectura con autenticación por API key y token de identidad. El asistente **solo ve lo que el usuario tiene permiso de ver**.
- **Evaluación**:
  - Armé un set de preguntas cuyas respuestas verifiqué con SQL directo.
  - Comparé tres modelos y corregí el flujo de n8n.
  - El modelo elegido pasó de 10/13 a **13/13 aciertos**, con mediana de ~6 s.

## Rendimiento
| Problema | Solución | Resultado |
|---|---|---|
| Analítica de rutas aéreas lenta | Una sola pasada SQL + caché | **41 s → < 300 ms** |
| Consultas de ventas pesadas | Índices de cobertura (119 índices revisados) | Consultas guiadas por índice |
| Importación monolítica bloqueaba la BD | Commits por lotes de 1000 filas + locks de importación | Sin bloqueos, con progreso en vivo |
| Recargas innecesarias | Caché por alcance (según permisos) con precalentamiento | Respuestas instantáneas en dashboard |

## Calidad (QA)
- **~93 scripts de prueba en el backend**:
  - Mocks de Prisma en memoria para pruebas deterministas.
  - Suite de integración contra MySQL real.
  - Pruebas de regresión de permisos y privacidad financiera.
- **Certificaciones de release candidate** y pruebas del frontend con `node:test` y lint con oxlint.
- **CI/CD en GitHub Actions**: build, lint y tests en cada push; deploy manual con imágenes Docker y scripts de backup, rollback y healthcheck.

## Stack
React 19 · Vite · React Router · Recharts · Node.js · Express · Prisma · MySQL 8 · n8n · OpenAI · Docker · Nginx · GitHub Actions
