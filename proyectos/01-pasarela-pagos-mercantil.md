# Pasarela de pagos con Banco Mercantil (InstantPay)

> Sistema en producción · Grupo BT Travel · May – Nov 2026 · 111 commits · desarrollo individual

## El problema
La agencia necesitaba cobrar en línea con el **Botón de Pagos Web** y **C2P (Pago Móvil)** de Banco Mercantil sin depender de un intermediario. Para eso hacía falta cifrar los datos como exige el banco, recibir sus notificaciones cifradas y garantizar que un pago **nunca se cobre ni se registre dos veces**.

## Qué construí
- **Órdenes de pago** con una máquina de estados: `CREATED → REDIRECTED → PENDING → APPROVED / REJECTED / FAILED / CANCELLED`, además de reintentos.
- **Links de pago públicos** (`/pay/[id]`) con el logo del comercio, cancelación y tope de monto configurable.
- **Checkout e-commerce** con carrito y un SDK tipo popup para web y móvil.
- **Webhooks de entrada** del banco: cifrados, con ACK inmediato, procesamiento en cola y bitácora.
- **Webhooks de salida** hacia los comercios, firmados con HMAC-SHA256 y entregados mediante outbox con reintentos.
- **Conciliación**: discrepancias, incidentes, reportes y exportación CSV.
- **Multi-comercio**: cada comercio tiene sus propias claves y datos aislados. Roles agente / admin / super admin, rotación de API keys y auditoría en español.

## Arquitectura
```mermaid
flowchart LR
  C[Cliente] -->|checkout / link| W[Next.js 15]
  W --> A[API Express + TypeScript]
  A -->|transactionData cifrado| M[(Botón Web Mercantil)]
  M -->|webhook cifrado| A
  A --> Q[Cola + Outbox]
  Q --> DB[(MySQL 8 · Prisma)]
  Q -->|webhook firmado HMAC| CM[Sistema del comercio]
```
- **Monorepo** con `apps/api`, organizado en módulos con capas domain / application / infrastructure / interfaces, y `apps/web` en Next.js App Router con Tailwind.
- **Base de datos**: 15 modelos Prisma y 16 migraciones. Unos 46 endpoints documentados con OpenAPI/Swagger.

## Decisiones técnicas clave
| Riesgo | Solución |
|---|---|
| Cobro doble por reintento del cliente | Encabezado `Idempotency-Key` guardado como hash; si se reutiliza con otro contenido, devuelve conflicto |
| El banco reenvía el mismo webhook | Deduplicación con dos huellas: hash del payload cifrado y clave semántica (comercio + orden + monto + referencia) |
| El banco espera respuesta rápida | ACK HTTP 200 inmediato y procesamiento asíncrono en cola |
| Fuga de claves | Claves por comercio guardadas solo en el backend; el arranque en producción se bloquea si hay secretos por defecto; logs con datos ocultos |
| Ataques web | Helmet, CORS restringido, CSRF double-submit con nonce HMAC, rate limits separados (login, webhooks, global) |

El cifrado sigue la especificación pública del banco: AES-128-ECB con una clave derivada de los primeros 16 bytes del SHA-256 del secreto del comercio, codificado en Base64.

## Calidad (QA)
- **~150 casos de prueba**: Vitest para pruebas unitarias e integración contra MySQL real, Playwright para pruebas end-to-end.
- **CI en GitHub Actions** con gates de calidad y seguridad: escaneo de secretos, type-check, tests, build e integración con MySQL 8.4.
- **Despliegue** con aprobación manual, backup previo de la base de datos, health check (`/ready`) y **rollback automático** si falla.
- **Remediación documentada en 7 fases**: integridad financiera, motor transaccional, interoperabilidad con el banco, observabilidad y UX. Incluye 55 escenarios trazables.

## Stack
Node.js · TypeScript · Express · Prisma · MySQL · Next.js 15 · React 19 · Tailwind · Zod · Vitest · Playwright · Docker · Nginx · PM2 · GitHub Actions
