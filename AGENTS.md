# Camporee — Agent Instructions

Estas instrucciones aplican a los agentes de IA que trabajen en este repositorio. Son un punto de entrada y no sustituyen los documentos de producto. En Cursor/Grok Build también se aplica `.cursor/rules/camporee-ui.mdc` como regla breve Always Apply.

## 1. Leer antes de actuar

Antes de cualquier tarea que afecte producto, UX, UI o código, consulta los documentos aplicables:

1. `.specify/memory/constitution.md` — autoridad superior.
2. `docs/product/mvp_scope.md` — límites y mapa del MVP.
3. Especificación funcional aprobada del área afectada (por ejemplo, CAMP-01 cuando esté aprobada).
4. `docs/design/DESIGN_WORKFLOW.md` — proceso obligatorio de diseño, implementación y validación UI.
5. SDC aprobado de cada pantalla afectada.
6. `docs/design/DESIGN_SYSTEM.md` y `docs/design/CAMP-01_SCREEN_INVENTORY.md` cuando correspondan.
7. Referencia exacta de Figma y sistema de diseño vigente.
8. Skill aplicable en `.cursor/skills/`: `camporee-sdc-authoring`, `camporee-ui-implementation` o `camporee-ui-review`.

No asumas que el contenido de conversaciones, prompts o comentarios informales es una decisión versionada.

## 2. Jerarquía y límites de autoridad

- La Constitución prevalece sobre todos los demás documentos.
- El alcance MVP no debe ampliarse por decisión del agente.
- Las especificaciones funcionales aprobadas definen requisitos y reglas funcionales.
- DESIGN_WORKFLOW y los SDC definen cómo se diseña, implementa y valida la experiencia visual e interactiva.
- Una instrucción puntual no puede invalidar un documento superior.

No conviertas una hipótesis, propuesta o decisión pendiente en requisito. No cambies decisiones de producto de forma silenciosa.

## 3. Reglas para trabajos de UI

Antes de implementar una pantalla:
- Activa y sigue `.cursor/skills/camporee-ui-implementation/SKILL.md`.
- Verifica que exista un SDC aprobado y una referencia Figma identificable.
- Revisa el inventario de pantallas y las dependencias relevantes.
- Utiliza tokens, componentes y patrones existentes.
- Implementa todos los estados e interacciones definidos en el SDC.
- Considera accesibilidad, adaptación, privacidad, seguridad, carga, vacío y error.
- No inventes textos institucionales, datos, estados de negocio, permisos ni comportamiento.
- No agregues componentes, patrones o animaciones sin justificar su necesidad.

Para crear o revisar un SDC, utiliza `.cursor/skills/camporee-sdc-authoring/SKILL.md`. Para revisar UI implementada, utiliza `.cursor/skills/camporee-ui-review/SKILL.md`.

Si faltan decisiones o documentos, no rellenes los vacíos con suposiciones. Expón el bloqueo y solicita una decisión concreta. Puedes presentar alternativas rotuladas como propuestas.

## 4. Menores, cuentas y autoridad

Cumple estrictamente la Constitución. En particular:
- Crear una cuenta no equivale a pertenecer a un club.
- Solicitar pertenencia no equivale a tenerla aprobada.
- No expongas perfiles de menores a desconocidos ni facilites su localización.
- No muestres datos médicos como información pública.
- La UI no sustituye la autorización del backend.
- No presentes datos, logros, membresías, autoridades o resultados no verificados como oficiales.

## 5. Implementación y validación

No declares terminado un trabajo solo porque compila o reproduce una captura.

Entrega:
- Resumen de lo implementado.
- Archivos y componentes modificados.
- Relación con los criterios del SDC.
- Pruebas ejecutadas y resultados.
- Capturas/evidencia de estados relevantes.
- Desviaciones, límites y decisiones pendientes.

Utiliza herramientas de prueba según la plataforma y el proceso documentado. No afirmes que una prueba se ejecutó si no se ejecutó.

## 6. Proponer cambios

Cuando una tarea parezca requerir modificar Constitución, MVP_SCOPE, una especificación aprobada, una regla transversal o un SDC aprobado:
1. Detén el cambio que dependa de esa decisión.
2. Describe el conflicto o necesidad.
3. Presenta alternativas y consecuencias.
4. Espera aprobación del responsable de producto.
5. Actualiza los documentos correspondientes solo después de la aprobación.

Mantén los cambios pequeños, verificables y limitados al alcance solicitado.
