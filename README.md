# Camporee

<p align="center">
  <strong>Crecer, servir y avanzar juntos.</strong><br />
  Una plataforma digital para acompañar al Conquistador durante todo el año.
</p>

---

Camporee nace para fortalecer la experiencia de los **Clubes de Conquistadores** más allá de un evento. Busca conectar a cada Conquistador con su club, acompañar su crecimiento personal y espiritual, y abrir una puerta para que nuevas personas conozcan el movimiento y encuentren cómo participar.

El producto se orienta inicialmente a los clubes de Conquistadores de la **Iglesia Adventista del Séptimo Día**, con una experiencia centrada en el Conquistador y herramientas que ayuden a los clubes a organizarse y acompañar a sus integrantes.

> **Primero claridad, después oportunidades.**  
> La experiencia debe ayudar a cada persona a comprender dónde está, qué ha conseguido, qué le falta y cuál puede ser su siguiente paso.

## Estado del proyecto

<details>
  <summary><strong>Etapa actual: definición de producto y diseño</strong></summary>

  Camporee se encuentra en la etapa de definición funcional, diseño de experiencia y preparación del proceso de implementación.

  - [x] Constitución del producto ratificada.
  - [x] Mapa y alcance funcional del MVP documentados.
  - [x] Proceso de diseño e implementación de interfaces documentado.
  - [x] Plantilla de Screen Design Contract (SDC) creada.
  - [x] Reglas e instrucciones persistentes para agentes creadas.
  - [x] Agent Skills iniciales creadas.
  - [ ] Dirección visual y sistema de diseño inicial.
  - [ ] Diseño y especificación funcional de CAMP-01.
  - [ ] Arquitectura técnica detallada.
  - [ ] Implementación de la aplicación.

</details>

**La aplicación todavía no cuenta con una implementación funcional.** El directorio `src/` está reservado para el código que se construirá una vez que las decisiones de producto, diseño y arquitectura estén suficientemente definidas.

## Visión del producto

Camporee no pretende ser solamente una aplicación para digitalizar cuadernillos, registrar puntuaciones o administrar eventos. Su propósito es acompañar al Conquistador durante todo el año y ayudar a transformar los contenidos, objetivos y actividades del ministerio en experiencias comprensibles, accesibles y significativas.

La plataforma debe servir tanto a quienes ya pertenecen a un club como a quienes todavía no conocen el movimiento.

### Principios que guían el producto

1. **Jesús es el centro.** La tecnología, la gamificación y las recompensas deben servir al propósito del ministerio.
2. **Primero claridad, después oportunidades.** La persona debe entender su situación antes de recibir más opciones.
3. **El Conquistador es el usuario prioritario.** Las herramientas administrativas deben mejorar la experiencia de los miembros.
4. **Abierto al descubrimiento.** Se debe poder conocer el movimiento y explorar oportunidades sin exigir una membresía previa.
5. **Seguridad y privacidad desde el diseño.** La protección de menores y de sus datos es una condición fundamental.
6. **Autoridad verificable.** Una cuenta no equivale a una membresía; una solicitud no equivale a una aprobación.
7. **El progreso importa más que los puntos.** Los logros deben representar aprendizaje, esfuerzo, servicio y crecimiento.
8. **Información confiable.** Los logros declarados, reconocidos y verificados deben distinguirse claramente.
9. **Sostenibilidad.** Las decisiones deben considerar mantenimiento, seguridad y costes a largo plazo.

La [Constitución de Camporee](.specify/memory/constitution.md) contiene los principios completos y ratificados.

## Alcance del MVP

El MVP busca demostrar el valor de una plataforma que ayude al Conquistador a descubrir el movimiento, integrarse con su club y comprender su progreso.

Se organiza inicialmente en seis áreas funcionales:

| Área | Propósito |
|---|---|
| **01. Primera experiencia, cuenta y descubrimiento** | Dar la bienvenida, permitir el registro, descubrir el movimiento y encontrar clubes. |
| **02. Clubes, membresías y organización** | Representar clubes, unidades, membresías, responsables y permisos. |
| **03. Perfil y progreso del Conquistador** | Consultar el perfil, historial, clases, especialidades y logros. |
| **04. Recursos espirituales y educativos** | Facilitar el acceso a contenidos que apoyen el crecimiento espiritual y educativo. |
| **05. Cuidado, seguridad y protección** | Proteger a los usuarios, gestionar incidentes y restringir la información de emergencia. |
| **06. Privacidad y gestión de datos personales** | Permitir solicitudes de eliminación y una gestión responsable de los datos. |

Las áreas son dominios funcionales; no necesariamente se convertirán en módulos técnicos o secciones independientes de la interfaz.

### Límites importantes del MVP

- No incluye una red social ni mensajería privada.
- No incluye actividades individuales o de unidad asignadas por consejeros.
- No incluye gamificación avanzada ni puntuación avanzada de Camporees.
- No incluye funcionamiento offline completo, aunque las decisiones deben evitar bloquear su incorporación futura.
- La verificación inicial de directores y pastores será manual.
- La autorización parental se gestiona mediante el procedimiento manual de inscripción del club, bajo responsabilidad del director autorizado; el MVP no incorpora un flujo independiente de autorización parental dentro de Camporee.

Consulta [MVP_SCOPE.md](docs/product/mvp_scope.md) para conocer el alcance, dependencias, límites y decisiones pendientes.

## Plataforma y tecnología

| Elemento | Decisión |
|---|---|
| Plataforma inicial | Android |
| Tecnología objetivo | React Native |
| Diseño de producto e interfaz | Figma |
| Contexto de diseño para agentes | Figma MCP |
| Pruebas de navegador | Playwright, cuando exista una superficie web |
| Pruebas end-to-end móviles | Maestro, sujeto a piloto |
| Catálogo de componentes | Storybook, sujeto a piloto con React Native |

La arquitectura técnica detallada todavía está pendiente. Las decisiones de infraestructura, persistencia, backend, navegación y librerías se documentarán por separado y deberán respetar la Constitución.

## Diseño y calidad de interfaces

Camporee utiliza un proceso explícito para que una pantalla no se implemente únicamente a partir de una captura o una descripción informal.

Cada pantalla relevante tendrá un **Screen Design Contract (SDC)** que documenta:

- Propósito, actores y recorrido.
- Jerarquía de información y contenido.
- Referencia visual exacta de Figma.
- Interacciones y navegación.
- Estados normales, vacíos, de carga y error.
- Microinteracciones y movimiento.
- Accesibilidad y adaptación.
- Privacidad, permisos y protección de menores.
- Criterios de aceptación y evidencia de validación.

Figma documenta la intención visual y los prototipos. Storybook, si supera el piloto de compatibilidad, permitirá explorar y probar componentes ejecutables. Son herramientas complementarias.

Consulta [DESIGN_WORKFLOW.md](docs/design/DESIGN_WORKFLOW.md) y [DESIGN_SYSTEM.md](docs/design/DESIGN_SYSTEM.md). El [archivo de trabajo de dirección visual en Figma](https://www.figma.com/design/Y8zOW13Hl42Nmdv30W3IHL) ya está creado; su identidad visual aún está por definir.

## Documentación del repositorio

| Documento | Descripción |
|---|---|
| [Constitución](.specify/memory/constitution.md) | Principios y reglas ratificadas; autoridad superior del proyecto. |
| [MVP Scope](docs/product/mvp_scope.md) | Mapa de las seis áreas, alcance, límites y dependencias. |
| [Design Workflow](docs/design/DESIGN_WORKFLOW.md) | Proceso transversal de diseño, especificación, implementación y validación de UI. |
| [Design System](docs/design/DESIGN_SYSTEM.md) | Fundamentos y reglas del sistema visual; identidad y tokens pendientes de definición. |
| [SDC Template](docs/design/SDC_TEMPLATE.md) | Plantilla para documentar cada pantalla. |
| [CAMP-01 Screen Inventory](docs/design/CAMP-01_SCREEN_INVENTORY.md) | Inventario inicial y provisional de pantallas del Área 01. |
| [Tooling Evaluation](docs/design/TOOLING_EVALUATION.md) | Herramientas seleccionadas, criterios y pilotos pendientes. |
| [Agent Instructions](AGENTS.md) | Punto de entrada para agentes de IA que trabajen en el repositorio. |

La documentación versionada en GitHub es la fuente de verdad. Las propuestas, hipótesis y decisiones pendientes deben mantenerse identificadas como tales.

## Trabajo con agentes de IA

El repositorio incorpora instrucciones compartidas y habilidades especializadas para mantener consistencia entre agentes y tareas.

- `AGENTS.md`: jerarquía documental, límites de autoridad y reglas generales.
- `.cursor/rules/camporee-ui.mdc`: guardrails breves aplicados en cada sesión de Cursor.
- `.cursor/skills/camporee-sdc-authoring/`: creación y revisión de contratos SDC.
- `.cursor/skills/camporee-ui-implementation/`: implementación desde un SDC aprobado.
- `.cursor/skills/camporee-ui-review/`: revisión de fidelidad visual, estados, accesibilidad y privacidad.

Los agentes pueden proponer alternativas, pero no deben inventar reglas de negocio, ampliar el MVP ni convertir decisiones pendientes en requisitos.

## Cómo contribuir

Antes de proponer o implementar cambios:

1. Lee la [Constitución](.specify/memory/constitution.md) y el [alcance del MVP](docs/product/mvp_scope.md).
2. Identifica la especificación funcional y los documentos de diseño aplicables.
3. Respeta las decisiones aprobadas y señala cualquier contradicción.
4. Mantén los cambios pequeños, verificables y limitados al alcance.
5. Acompaña los cambios de UI con su SDC, pruebas y evidencia.
6. No marques como terminado un trabajo que no haya sido validado.

Todavía no hay instrucciones de instalación o comandos de desarrollo porque el esqueleto de la aplicación aún no se ha creado. Se documentarán cuando el entorno técnico esté definido.

## Filosofía de avance

El proyecto avanzará mediante incrementos pequeños, verificables y funcionales. La prioridad es construir algo útil, seguro, mantenible y coherente con el propósito del ministerio, antes que acumular funcionalidades.

---

<p align="center">
  <sub>Camporee · Una plataforma para acompañar el crecimiento del Conquistador.</sub>
</p>
