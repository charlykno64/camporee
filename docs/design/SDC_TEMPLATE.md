# Camporee — Contrato de diseño de pantalla (SDC)

**Plantilla:** Screen Design Contract  
**Versión de plantilla:** 0.1.0  
**Estado:** Plantilla inicial para probar  
**Documento rector:** `docs/design/DESIGN_WORKFLOW.md`

> Instrucciones: duplicar esta plantilla para cada pantalla o estado compuesto que requiera definición propia. Completar lo aplicable, marcar explícitamente lo que no aplica y explicar por qué. No dejar decisiones críticas implícitas. Los contratos SDC complementan la especificación funcional; no crean reglas de negocio independientes.

---

## 0. Control del documento

| Campo | Valor |
|---|---|
| ID | SDC-XXX |
| Nombre | [Nombre de pantalla] |
| Área / Feature | [Ej. Área 01 / CAMP-01] |
| Versión | 0.1.0 |
| Estado | Borrador / En revisión / Aprobado / Implementado / Validado / Sustituido |
| Fecha | AAAA-MM-DD |
| Revisores | [Producto / UX / UI / seguridad, según aplique] |
| Figma | [URL del archivo y enlace exacto al frame/nodo] |
| Especificación funcional | [Ruta y sección / requisito] |
| Dependencias | [Otras pantallas, capacidades, servicios o decisiones] |

## 1. Propósito y contexto

**Objetivo para la persona usuaria:**  
[Qué necesita lograr.]

**Necesidad o problema que resuelve:**  
[Descripción.]

**Actor(es) y contexto de uso:**  
[Visitante, usuario autenticado, Conquistador, adulto responsable, director, etc. No asumir permisos por el tipo de pantalla.]

**Recorrido:**  
[Origen → pantalla → siguiente paso.]

**Condiciones de entrada:**  
[Sesión, estado de cuenta, membresía, permisos, datos mínimos.]

**Resultado esperado / condición de salida:**  
[Qué queda visible o qué transición se produce.]

## 2. Jerarquía de información y contenido

| Orden | Elemento | Contenido / fuente | Obligatorio | Acción o comportamiento |
|---|---|---|---|---|
| 1 | [Título] | [Texto aprobado] | Sí/No | [Ninguna / ...] |
| 2 | [Descripción] | [Texto / dato] | Sí/No | [...] |
| 3 | [Acción principal] | [...] | Sí/No | [...] |

**Contenido dinámico:** [Origen, formato, límites, fallback.]  
**Textos extensos / accesibilidad lingüística:** [Comportamiento.]  
**Contenido no disponible:** [No inventar; indicar fallback.]

## 3. Referencias visuales y layout

- Wireframe: [enlace].
- Diseño aprobado: [enlace exacto al frame].
- Prototipo: [enlace].
- Viewports/dispositivos de referencia: [modelos o dimensiones].
- Orientaciones soportadas: [portrait / landscape / no aplica].
- Componentes y variantes: [IDs/nombres].
- Tokens: [referencias].
- Assets: [referencias y derechos de uso confirmados].

**Jerarquía visual:** [Descripción.]  
**Layout y scroll:** [Comportamiento del contenido, encabezados, barras y áreas seguras.]  
**Responsive/adaptación:** [Qué se conserva, reorganiza, colapsa o desplaza.]

## 4. Interacciones y navegación

| ID | Elemento | Evento | Precondición | Respuesta inmediata | Resultado / destino | Fallo o cancelación |
|---|---|---|---|---|---|---|
| INT-01 | [Botón] | Tap | [Condición] | [Feedback] | [Acción/destino] | [Qué sucede] |

**Atrás / cancelar:** [Destino, confirmación y preservación de datos.]  
**Doble toque / envío repetido:** [Prevención.]  
**Teclado / formulario:** [Apertura, tipo, foco, submit, cierre.]  
**Gestos:** [Gesto, alternativa accesible.]  
**Enlaces externos:** [Destino, confirmación y retorno.]

## 5. Microinteracciones y movimiento

| Evento | Feedback visual/táctil/sonoro | Duración / curva | Condición de finalización | Reduce motion |
|---|---|---|---|---|
| [Tap / carga / éxito] | [...] | [Valor o token] | [...] | [...] |

No agregar movimiento decorativo que distraiga ni feedback que sugiera una operación confirmada antes de recibir confirmación real. Marcar N/A con justificación.

## 6. Matriz de estados

Marcar cada estado: **Diseñado**, **No aplica (justificación)** o **Pendiente**. Los pendientes críticos bloquean aprobación.

| Estado | ¿Aplica? | Diseño / representación | Comportamiento y mensaje | Recuperación / siguiente paso |
|---|---|---|---|---|
| Inicial / predeterminado | | | | |
| Cargando | | | | |
| Éxito / confirmado | | | | |
| Vacío / sin datos | | | | |
| Sin resultados | | | | |
| Error recuperable | | | | |
| Error no recuperable | | | | |
| Deshabilitado | | | | |
| Sin permisos / no autorizado | | | | |
| Sesión expirada | | | | |
| Sin conexión / timeout | | | | |
| Operación pendiente | | | | |
| Datos parciales / límite | | | | |

**Estados específicos del dominio:** [Ej. solicitud enviada, pendiente de aprobación, aprobada, rechazada, cancelada. No usar estados genéricos cuando la regla del negocio exige distinción.]

## 7. Accesibilidad

- Nombres, roles, estados y descripciones para tecnologías de asistencia: [...]
- Orden de lectura y foco: [...]
- Contraste y uso del color: [...]
- Escalado de texto y contenido dinámico: [...]
- Área táctil y separación: [...]
- Alternativas a gestos / señales visuales: [...]
- Teclado y foco visible, cuando aplique: [...]
- Movimiento reducido: [...]
- Otros requisitos: [...]

Ninguna acción esencial debe depender exclusivamente del color, una animación o un gesto complejo.

## 8. Privacidad, seguridad y autorización

- Datos mostrados: [categoría y finalidad].
- Datos que no se muestran: [...]
- Condiciones de autorización: [referencia a reglas de producto; no inventar aquí].
- Diferencias por actor/estado: [...]
- Riesgo de exposición en pantalla pública, notificaciones, selector de apps, capturas o resultados de búsqueda: [...]
- Protección de menores: [...]
- Datos médicos/emergencia: [...]
- Eventos auditables / trazabilidad: [...]

Validar el principio de mínimo acceso y no crear vías de descubrimiento o localización de menores. La UI no sustituye la autorización del backend.

## 9. Casos límite

| Caso | Resultado esperado | Mensaje / feedback | Recuperación |
|---|---|---|---|
| [Datos largos / cambio de red / repetición / concurrencia] | | | |

## 10. Criterios de aceptación

### Visuales
- [ ] La jerarquía y composición corresponden al frame aprobado.
- [ ] Se utilizan tokens y componentes aprobados.
- [ ] Se revisaron tamaños/orientaciones definidos.
- [ ] Los estados diseñados tienen referencia visual.

### Funcionales
- [ ] Cada interacción tiene resultado definido.
- [ ] Navegación atrás/cancelación preserva el contexto acordado.
- [ ] Validaciones y errores son comprensibles y recuperables cuando corresponde.
- [ ] No se muestra éxito antes de confirmación del sistema.
- [ ] No existen acciones duplicadas o sin feedback.

### Accesibilidad y seguridad
- [ ] Lectura, foco, contraste y escalado revisados.
- [ ] Alternativas accesibles verificadas.
- [ ] Datos y acciones respetan permisos.
- [ ] No se exponen datos de menores ni información sensible indebidamente.

### Evidencia
- [ ] Capturas de estados aplicables.
- [ ] Pruebas funcionales automatizadas/manuales.
- [ ] Revisión visual frente a Figma.
- [ ] Hallazgos y desviaciones registrados.

## 11. Dependencias, bloqueos y decisiones pendientes

| ID | Decisión / bloqueo | Impacto | Responsable de resolver | Estado |
|---|---|---|---|---|
| DEC-XX | [...] | [...] | [...] | Pendiente |

## 12. Registro de cambios y aprobación

| Versión | Fecha | Cambio | Autor | Aprobación |
|---|---|---|---|---|
| 0.1.0 | AAAA-MM-DD | Creación inicial | [...] | Pendiente |

**Aprobado por:** [...]  
**Fecha de aprobación:** [...]  
**Desviaciones aceptadas:** [...]  
