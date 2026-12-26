# Camporee — Inventario de pantallas

**Área inicial:** Área 01 — Primera experiencia, cuenta y descubrimiento  
**Especificación:** CAMP-01 (en diseño)  
**Estado:** Inventario inicial; no constituye una lista de pantallas aprobadas.

Este inventario se completará después de acordar los recorridos y la arquitectura de información. No presupone que cada fila será una pantalla independiente: algunas pueden ser estados de una misma pantalla, modales, hojas o destinos externos.

| ID | Nombre provisional | Recorrido | Objetivo | Estado UX/UI | SDC |
|---|---|---|---|---|---|
| SCR-01 | Primera apertura / bienvenida | A y B | Presentar Camporee y orientar | Pendiente | Pendiente |
| SCR-02 | Identificación de situación inicial | A y B | Personalizar el punto de entrada | Pendiente | Pendiente |
| SCR-03 | Registro / autenticación | A y B | Crear o recuperar acceso | Pendiente | Pendiente |
| SCR-04 | Introducción al movimiento | B | Explicar qué son los Conquistadores | Pendiente | Pendiente |
| SCR-05 | Exploración de oportunidades | B | Permitir descubrir sin membresía | Pendiente | Pendiente |
| SCR-06 | Búsqueda de clubes | A y B | Encontrar un club sin localizar menores | Pendiente | Pendiente |
| SCR-07 | Información del club | A y B | Evaluar el club y conocer cómo participar | Pendiente | Pendiente |
| SCR-08 | Identificación de club propio | A | Asociar el usuario con su club | Pendiente | Pendiente |
| SCR-09 | Relación / solicitud de membresía | A y B | Mostrar o iniciar vinculación | Pendiente | Pendiente |
| SCR-10 | Estado de solicitud | A y B | Explicar pendiente, aprobado u otros resultados | Pendiente | Pendiente |
| SCR-11 | Espacio personal inicial | A | Dar continuidad a la experiencia autenticada | Pendiente | Pendiente |
| SCR-12 | Recuperación de cuenta | A y B | Recuperar acceso | Pendiente | Pendiente |

## Reglas del inventario

- Los IDs son provisionales y podrán consolidarse o dividirse durante el diseño.
- Antes de aprobar cada pantalla se debe crear su SDC desde `SDC_TEMPLATE.md`.
- Los estados no deben fragmentarse en pantallas separadas si un único componente/pantalla puede representarlos de forma clara y consistente.
- La cobertura de menores, cuentas, membresía y permisos debe seguir la Constitución y `MVP_SCOPE.md`.
- No iniciar implementación ni ejecutar el comando de especificación funcional con base únicamente en este inventario.
