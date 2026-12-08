# Órbita Mobile: bandeja omnicanal para agentes

> App Flutter · Grupo BT Travel · Mar – Jun 2026 · desarrollo individual (cliente móvil)

## El problema
Los agentes de ventas y atención respondían clientes de WhatsApp e Instagram de varias unidades de negocio (hoteles, ventas, rent-a-car) y necesitaban atenderlos **desde el teléfono** sin perder mensajes.

## Qué construí
- **Bandeja unificada**: búsqueda y filtros por unidad de negocio, canal y estado. Se actualiza sola cada 10 segundos.
- **Detalle de chat**:
  - Búsqueda dentro de la conversación.
  - Respuesta de texto y envío de archivos.
  - Visor de imágenes.
  - Marcar como leído y asignar nombre al contacto.
- **Flujo de estados de atención**: En proceso → Espera de pago → Llamado agente → Solicitud de asistencia → Completado.
- **Notificaciones push con Firebase Cloud Messaging** en los tres estados de la app (abierta, en segundo plano y cerrada):
  - Agrupadas por conversación, al estilo de las apps de mensajería.
  - Al tocar una notificación se abre directamente ese chat.
- **Acceso por unidad de negocio**: cada agente ve solo las unidades que tiene asignadas.

## Arquitectura
```mermaid
flowchart LR
  WA[WhatsApp / Instagram] --> P[Plataforma Órbita · backend de otro equipo]
  P -->|REST + Bearer token| APP[App Flutter]
  P -->|FCM push| APP
  APP -->|registro del dispositivo| P
```
- **Cliente REST**: 9 operaciones (conversaciones, mensajes, respuesta, archivos, estados, contacto, contraseña y registro del dispositivo).
- **Migración** del cliente a nuevos endpoints móviles, con normalización del modelo de datos del chat.

## Mi rol en la plataforma web Órbita
El backend y el frontend web de Órbita los desarrolló otro equipo. Mi participación fue:
- **Auditoría funcional y de UX** de la plataforma, con propuestas de mejora.
- **Integración de los tenants de Órbita** que se administran desde el CRM [Commercial AI](02-inteligencia-comercial-ia.md).

## Stack
Flutter · Dart · Firebase Cloud Messaging · flutter_local_notifications · REST
