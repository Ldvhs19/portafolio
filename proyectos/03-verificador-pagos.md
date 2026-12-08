# Verificador de pagos multi-agencia (BTPagos)

> Sistema en producción · Grupo BT Travel · Abr – Sep 2026 · desarrollo individual

## El problema
Los clientes reportan pagos (Pago Móvil, transferencias, Zelle, Binance) enviando capturas. El personal de cobranza tenía que revisarlos a mano y el mismo comprobante podía usarse **dos veces** en agencias distintas.

## Qué construí
- **Verificación en tiempo real** de Pago Móvil (C2P/P2P) y transferencias contra la API de Banco Mercantil.
- **Detección de duplicados**: antes de consultar al banco revisa si esa referencia ya se verificó y responde *"ya verificado por {usuario} en {agencia}"*.
- **Bot de WhatsApp con IA** construido con n8n y un agente OpenAI. El cliente envía su comprobante (imagen o documento), la IA extrae los datos y el sistema lo valida contra el banco mediante un webhook protegido.
- **Pagos Zelle/Binance**: n8n los extrae de los correos de notificación y los registra en un módulo de conciliación con búsqueda enmascarada para usuarios que no son administradores.
- **Panel web**: dashboard con KPIs, historial, auditoría de consultas con exportación CSV, y gestión de agencias y personal.
- **Multi-agencia**: credenciales bancarias separadas por agencia y datos aislados. Tres roles: super admin, admin de agencia y usuario.

## Arquitectura
```mermaid
flowchart LR
  WA[Cliente por WhatsApp] --> N[n8n + agente OpenAI]
  EM[Correos Zelle/Binance] --> N
  N -->|webhook con API key| B[API Express]
  P[Personal de cobranza] --> F[React 19]
  F --> B
  B -->|verificación| M[(API Banco Mercantil)]
  B --> DB[(MySQL)]
```
- **API**: 22 endpoints REST. **Base de datos**: 5 tablas principales.
- **Seguridad**: JWT, bcrypt, Helmet y rate limit específico para el login. La API key se acepta solo por cabecera, para que no quede registrada en los logs del proxy.

## Lo que aprendí
- Integrar la API real de un banco obliga a manejar sus formatos exactos (fechas, estados) y casos borde, como pagos reportados sin teléfono.
- **Siguiente paso de QA**: agregar pruebas automatizadas para la detección de duplicados, que hoy se valida manualmente.

## Stack
Node.js · Express · MySQL · React 19 · Vite · n8n · OpenAI · JWT
