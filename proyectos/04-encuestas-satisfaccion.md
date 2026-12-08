# Encuestas de satisfacción multi-empresa (Encuestas BT)

> App Flutter (Android + web) · Grupo BT Travel · 2026 · desarrollo individual

## El problema
Las encuestas de satisfacción de hoteles y excursiones se hacían en papel, sin reportes consolidados por empresa. Además, cada vez que cambiaban las preguntas había que modificar la app.

## Qué construí
- **Formularios dinámicos**: las encuestas se generan a partir de plantillas guardadas en Firestore. Cambiar una pregunta no requiere publicar una nueva versión de la app.
- **4 tipos de pregunta**: calificación 1–5, sí/no, opción múltiple y texto corto.
- **Preguntas condicionales**: una pregunta solo aparece si se respondió de cierta forma una anterior.
- **Dashboard de reportes**:
  - Promedios por pregunta.
  - Gráficos de torta con fl_chart.
  - Filtros por hotel, excursión y plantilla.
  - Comentarios y exportación CSV.
- **Panel de administración**: empresas, usuarios, plantillas, preguntas y catálogos de hoteles y excursiones. Las etiquetas se configuran por empresa.
- **Multi-empresa** con 3 roles (admin, supervisor, encuestador), además de tema claro y oscuro.

## Arquitectura
```mermaid
flowchart LR
  E[Encuestador] --> APP[Flutter · Riverpod · go_router]
  S[Supervisor/Admin] --> APP
  APP --> FS[(Cloud Firestore)]
  FS --> T[plantillas y preguntas]
  FS --> R[respuestas por empresa]
```
- **Organización del código**: por features (`features/<módulo>/presentation`) más un `core` con modelos, router, tema y providers.
- **Tamaño**: 11 rutas, 7 colecciones y unas 6.100 líneas de Dart.

## Calidad (QA)
- Pruebas unitarias de los modelos: migración de datos sin empresa, asignación de roles y parseo de opciones.

## Stack
Flutter · Dart · Riverpod · go_router · Cloud Firestore · fl_chart · Firebase Hosting
