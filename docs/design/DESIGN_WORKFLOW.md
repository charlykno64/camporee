# Camporee — Design Workflow

**Documento:** Proceso de diseño, especificación e implementación de interfaces  
**Ruta:** `docs/design/DESIGN_WORKFLOW.md`  
**Versión:** 0.1.0  
**Estado:** Propuesta aprobada para prueba; sujeta a evaluación durante el proyecto  
**Alcance:** Transversal a las seis áreas del MVP y a futuras versiones  
**Autoridad:** Subordinado a `.specify/memory/constitution.md` y coherente con `docs/product/mvp_scope.md`

---

## 1. Propósito

Establecer un proceso persistente, verificable y reutilizable para diseñar, documentar, implementar y validar las interfaces de Camporee.

El objetivo es evitar que la implementación dependa de interpretaciones improvisadas de un agente de IA, de instrucciones repetidas en cada tarea o de imágenes que no describen todos los comportamientos de una pantalla.

Camporee no considerará terminada una interfaz únicamente porque reproduzca una imagen de referencia. La experiencia incluye apariencia, contenido, estados, interacciones, navegación, accesibilidad, adaptación a dispositivos, privacidad y comportamiento ante errores.

Este proceso busca además utilizar herramientas y estándares que aporten experiencia transferible al desarrollo profesional: se priorizarán proyectos abiertos, estándares interoperables, comunidades activas y herramientas ampliamente utilizadas. La popularidad o el número de estrellas de GitHub serán señales de evaluación, no sustitutos de la revisión de mantenimiento, seguridad, licencia, compatibilidad y adecuación al proyecto.

## 2. Autoridad y relación documental

La jerarquía documental es:

1. `.specify/memory/constitution.md`: autoridad superior y principios obligatorios.
2. `docs/product/mvp_scope.md`: mapa y límites funcionales del MVP, subordinado a la Constitución.
3. Especificaciones funcionales aprobadas (por ejemplo, `CAMP-01`): requisitos, reglas de negocio y criterios de aceptación de cada capacidad.
4. Este documento: proceso transversal de diseño, documentación, implementación y validación de UI.
5. Contratos SDC, prototipos, bibliotecas y fichas de componentes: decisiones de diseño detalladas que deben ser coherentes con los niveles anteriores.
6. Instrucciones particulares de tareas y agentes: nunca pueden anular los documentos superiores.

Este documento no amplía por sí mismo el alcance del MVP ni autoriza funcionalidades nuevas. Si una propuesta de UI modifica la Constitución, el alcance del MVP, una decisión transversal o una especificación aprobada, debe presentarse para revisión en el gobierno central del proyecto. No se convierte en decisión aprobada por discutirse en un chat o por aparecer en un prototipo.

La documentación versionada en GitHub es la fuente de verdad. Conversaciones, prompts, comentarios informales y archivos de diseño no sustituyen el registro de las decisiones aprobadas.

## 3. Principios de diseño e implementación

Toda interfaz de Camporee debe:

- Servir al propósito del ministerio y mantener a Jesús en el centro; gamificación y elementos visuales nunca desplazan ese propósito.
- Priorizar la comprensión: explicar dónde está la persona, qué puede hacer, qué ha ocurrido y cuál es el siguiente paso.
- Priorizar la experiencia del Conquistador sin descuidar a familias, responsables y personas interesadas.
- Permitir descubrir el movimiento sin exigir membresía para consultar contenido introductorio.
- Proteger especialmente a menores y datos sensibles desde el diseño.
- Diferenciar visualmente los estados reales: cuenta, solicitud, membresía, autoridad, logro declarado, reconocido y verificado.
- No mostrar como oficial, aprobado, guardado o completado algo que el sistema no haya confirmado.
- Ser comprensible para adolescentes, jóvenes y adultos responsables, con lenguaje amigable, inclusivo y no excluyente.
- Reutilizar componentes y patrones para mantener consistencia y reducir defectos.
- Preferir soluciones simples y mantenibles antes que complejidad sin necesidad identificada.

### 3.1 Diseño no equivale a implementación

El equipo de producto/diseño decide la experiencia y aprueba su comportamiento. Los agentes implementadores traducen las decisiones aprobadas a código.

Un agente no debe inventar reglas de negocio, permisos, estados, contenido institucional, transiciones significativas ni patrones de interacción cuando la documentación no los define. Debe señalar la omisión y solicitar una decisión, o dejar explícito el bloqueo. Puede proponer alternativas, claramente etiquetadas como propuestas, pero no adoptarlas silenciosamente.

## 4. Flujo de trabajo por capacidad y pantalla

El trabajo sigue estas etapas:

1. **Comprender el recorrido:** objetivo, actor, contexto, punto de entrada, resultado esperado y relaciones con otras áreas.
2. **Definir UX e información:** estructura, jerarquía, navegación, contenido, acciones y estados necesarios.
3. **Wireframe:** distribución y prioridad de elementos, sin confundirlo con el diseño visual final.
4. **Diseño visual en Figma:** dirección visual, componentes, variantes, medidas y prototipo.
5. **Contrato SDC:** documentar los comportamientos y estados que la imagen no muestra.
6. **Revisión del prototipo:** recorrer casos normales, alternativos y excepcionales.
7. **Aprobación:** registrar versión, responsable/revisor, decisiones y cuestiones pendientes.
8. **Implementación:** el agente consume el contrato, los diseños y el sistema de diseño; no amplía el alcance.
9. **Validación:** pruebas funcionales, visuales, accesibilidad, responsive y privacidad aplicables.
10. **Aceptación:** comprobar criterios y registrar evidencia. Una pantalla no se acepta solo por compilar o por parecerse al mockup inicial.

Se diseña por recorridos y capacidades coherentes, no se crea una especificación funcional independiente por cada pantalla o componente. Los contratos SDC complementan las especificaciones funcionales; no las sustituyen.

## 5. Contrato de diseño de pantalla (SDC)

Cada pantalla o estado de pantalla relevante tendrá un **Screen Design Contract (SDC)**. El contrato es el acuerdo entre diseño/producto e implementación sobre qué debe mostrar y cómo debe comportarse esa parte de la experiencia.

La plantilla oficial inicial está en `docs/design/SDC_TEMPLATE.md`. El inventario inicial de Área 01 está en `docs/design/CAMP-01_SCREEN_INVENTORY.md`. Ambos son artefactos de trabajo provisionales y evolucionarán durante el diseño. Los fundamentos compartidos están en `docs/design/DESIGN_SYSTEM.md`; sus valores visuales definitivos se aprobarán en Figma. La evidencia y el estado de pilotos de herramientas se registran en `docs/design/TOOLING_EVALUATION.md`.

El contrato tendrá identificador estable, por ejemplo `SDC-001`, nombre, versión y estado: borrador, en revisión, aprobado, implementado, validado o sustituido.

### 5.1 Contenido mínimo del SDC

1. **Identidad y propósito**
   - Identificador, nombre y versión.
   - Área y especificación funcional relacionada.
   - Recorrido y actor(es).
   - Objetivo de usuario y resultado esperado.
   - Condiciones de entrada, salida y navegación.

2. **Estructura y contenido**
   - Jerarquía de información.
   - Textos, etiquetas, ayudas y llamadas a la acción aprobadas.
   - Contenido dinámico y fuentes de datos esperadas.
   - Reglas para textos largos, traducciones o contenido vacío.

3. **Diseño visual**
   - Enlace y nodo/frame de Figma, versión o referencia aprobada.
   - Wireframe y diseño de alta fidelidad.
   - Componentes, variantes y tokens usados.
   - Dimensiones, espaciado, tipografía, iconografía e imágenes.
   - Comportamiento en tamaños y orientaciones soportados.

4. **Interacciones**
   - Elementos accionables y resultado de cada acción.
   - Eventos de toque, foco, selección, envío, cancelación y confirmación cuando correspondan.
   - Validaciones y mensajes.
   - Navegación hacia delante, atrás y recuperación del contexto.
   - Prevención de doble envío y acciones repetidas.
   - Comportamiento de teclado, formularios y controles.

5. **Microinteracciones y movimiento**
   - Respuesta visual inmediata a acciones.
   - Indicadores de progreso y actividad.
   - Transiciones entre estados.
   - Confirmaciones, avisos y errores.
   - Duración, curva y dirección cuando sean relevantes para la comprensión.
   - Respeto a preferencias de movimiento reducido y evitar animaciones decorativas que distraigan.

6. **Estados**
   - Estado inicial y predeterminado.
   - Carga y operación en curso.
   - Éxito y confirmación.
   - Vacío y ausencia de resultados.
   - Error recuperable y no recuperable.
   - Deshabilitado y no disponible.
   - Sin conexión, tiempo de espera o fallo de servicio cuando corresponda.
   - Sin autorización o sesión expirada cuando corresponda.
   - Estado pendiente y estados de revisión/aprobación relevantes.
   - Casos límite y datos parciales.

7. **Accesibilidad y adaptación**
   - Nombres, roles y estados accesibles.
   - Orden de lectura y navegación.
   - Compatibilidad con lector de pantalla.
   - Contraste, tamaño y escalado de texto.
   - Áreas táctiles y alternativas a gestos.
   - No comunicar significado únicamente por color.
   - Teclado y foco cuando aplique.
   - Diseño adaptable a dispositivos Android soportados.

8. **Privacidad y seguridad**
   - Datos visibles y finalidad.
   - Datos que deben ocultarse o minimizarse.
   - Permisos y condiciones de autorización.
   - Diferencias de experiencia por estado de cuenta, relación, membresía o rol.
   - Protección de información de menores y datos médicos.
   - Prevención de exposición en notificaciones, capturas, vistas públicas o resultados de búsqueda cuando corresponda.

9. **Validación**
   - Criterios de aceptación visual.
   - Criterios de aceptación funcional.
   - Casos de prueba positivos, negativos y límite.
   - Evidencia requerida (capturas, video, resultados de pruebas).
   - Dependencias y bloqueos conocidos.

### 5.2 Matriz de estados

No todos los estados aplican a todas las pantallas. El SDC debe incluir una matriz explícita que marque cada estado como:

- **Diseñado:** tiene representación visual y comportamiento definido.
- **No aplica:** se explica brevemente por qué.
- **Pendiente:** requiere una decisión; bloquea la aprobación cuando afecta al comportamiento o a la seguridad.

No se permite dejar un estado importante sin identificar. La matriz evita que los agentes supongan cómo resolver vacíos de diseño.

### 5.3 Aprobación del SDC

Un SDC está aprobado cuando:

- Su propósito y recorrido están claros.
- El diseño visual de referencia está identificado.
- Las acciones y destinos están definidos.
- Los estados relevantes están diseñados o justificados como no aplicables.
- Accesibilidad, privacidad y adaptación han sido revisadas.
- No contiene conflictos con los documentos superiores.
- Tiene criterios verificables y no quedan decisiones críticas pendientes.

Cambios posteriores al contrato aprobado requieren revisión y una nueva versión o registro de cambio.

## 6. Sistema de diseño

Camporee mantendrá un sistema de diseño compartido que incluya:

- Tokens de color, tipografía, espaciado, radios, elevación, tamaños y movimiento.
- Componentes y variantes aprobados.
- Patrones de navegación, formularios, listas, tarjetas, estados, mensajes y confirmaciones.
- Reglas de uso y ejemplos.
- Requisitos de accesibilidad.
- Correspondencia entre componentes diseñados y componentes implementados.

Las pantallas deben reutilizar componentes existentes. Crear un componente nuevo requiere justificar por qué los existentes no sirven y documentar su comportamiento y variantes.

Los tokens y componentes deben tener nombres estables y coherentes entre diseño y código cuando sea viable. Las decisiones de marca, paleta y lenguaje visual deben ser aprobadas por diseño/producto; el agente no las inventa.

## 7. Herramientas de diseño y colaboración

### 7.1 Figma

Figma será la herramienta principal para wireframes, diseño visual, prototipos, variables, componentes y bibliotecas de diseño.

Los archivos deben organizarse por producto/área y mantener páginas o secciones para:
- Fundamentos y tokens.
- Componentes.
- Patrones.
- Recorridos y prototipos.
- Pantallas por especificación.
- Exploraciones no aprobadas, claramente separadas de las aprobadas.

Los diseños aprobados deben identificarse de forma inequívoca y enlazarse desde los SDC. Un frame exploratorio no es una decisión aprobada.

### 7.2 Figma MCP

Se utilizará el servidor MCP oficial de Figma para proporcionar a los agentes contexto estructurado de los diseños y facilitar la relación diseño-código. La opción preferida para Cursor es el servidor remoto oficial en `https://mcp.figma.com/mcp`, utilizando la integración/plugin oficial de Figma cuando esté disponible. No se requiere mantener abierta la aplicación de escritorio para el servidor remoto.

La conexión requiere autenticación y permisos de Figma. Las capacidades de escritura en el lienzo dependen del plan, del acceso de edición y del cliente MCP compatible. Antes de depender de esas capacidades, verificar la disponibilidad real en la cuenta y el proyecto.

Figma MCP puede leer estructura, componentes, variables y layout seleccionados y, en clientes/casos compatibles, crear o modificar contenido nativo de Figma. El MCP es un medio de consulta e integración, no una autoridad de producto ni una garantía de fidelidad. Los agentes deben contrastar su implementación con el SDC y el diseño aprobado. Cualquier modificación generada en Figma por un agente requiere revisión humana antes de considerarse aprobada.

Para mejorar los resultados:
- Usar componentes y variables en lugar de elementos duplicados y valores aislados.
- Nombrar capas, frames y componentes según su propósito.
- Usar Auto Layout y comprobar el comportamiento al cambiar el tamaño del frame.
- Añadir anotaciones para explicar comportamiento, límites y estados que no se entienden visualmente.
- Mantener enlaces al SDC y a la especificación funcional.
- Evaluar Code Connect cuando existan componentes implementados que deban vincularse con componentes Figma.

Figma ofrece Skills oficiales para acompañar su MCP. Se probarán junto con el flujo de Cursor antes de crear instrucciones duplicadas en habilidades propias.

### 7.3 Figma y Storybook

Figma representa la intención de diseño; Storybook, cuando se incorpore, permitirá explorar y probar componentes ejecutables. No son sustitutos.

Storybook se evaluará cuando exista una biblioteca real de componentes que justifique mantener un catálogo interactivo. Su adopción dependerá de compatibilidad probada con la tecnología y configuración de la aplicación, especialmente por el objetivo Android/React Native. No se impondrá como requisito hasta superar una prueba de viabilidad.

## 8. Instrucciones persistentes para agentes

El repositorio tendrá un `AGENTS.md` en la raíz como punto de entrada de instrucciones compartidas. Ya existe y enlaza las reglas generales con este proceso, el sistema de diseño y las Skills del proyecto.

Además, `.cursor/rules/camporee-ui.mdc` aplica guardrails cortos de UI y producto en cada sesión del agente (Always Apply). La regla es intencionalmente breve; los procedimientos paso a paso permanecen en Agent Skills. Debe indicar a los agentes que consulten, según la tarea:

- Constitución.
- `docs/product/mvp_scope.md`.
- Especificación funcional relacionada.
- Este `DESIGN_WORKFLOW.md`.
- SDC aprobado.
- Referencias Figma y sistema de diseño.
- Habilidades aplicables.

Las instrucciones del agente deben reiterar que no puede:
- Alterar el alcance ni las reglas de negocio por iniciativa propia.
- Inferir autorización o membresía a partir de la existencia de una cuenta.
- Inventar contenido, resultados oficiales, datos o estados.
- Crear una variante de UI sin justificarla.
- Omitir estados o interacciones definidos en el SDC.
- Marcar como terminado un trabajo sin pruebas y criterios de aceptación.
- Resolver contradicciones documentales en silencio.

Si faltan datos, debe formular una pregunta concreta, proponer opciones claramente identificadas o registrar un bloqueo. No debe convertir una hipótesis en requisito.

### 8.1 Agent Skills

Se utilizará el formato abierto Agent Skills (`SKILL.md`) para procedimientos especializados y reutilizables entre agentes compatibles. Las habilidades del repositorio se guardarán en `.cursor/skills/<skill-name>/SKILL.md`, estructura compartida por herramientas compatibles y reconocida por Cursor.

Las habilidades utilizan descubrimiento progresivo: el agente identifica nombre y descripción y carga el procedimiento completo cuando la tarea coincide. Por ello, `AGENTS.md` debe mantenerse como guía general breve, mientras que los flujos detallados viven en Skills.

Habilidades iniciales creadas en `.cursor/skills/`:
- `camporee-sdc-authoring`: crear y revisar un SDC a partir de decisiones aprobadas.
- `camporee-ui-implementation`: implementar un SDC aprobado sin inventar comportamiento.
- `camporee-ui-review`: revisar implementación frente a diseño, estados, accesibilidad, privacidad y evidencias.

Figma también ofrece Skills oficiales para sus propios flujos MCP. Se evaluarán antes de duplicar sus procedimientos. Las habilidades no sustituyen a los documentos de producto ni confieren autoridad para cambiar decisiones.

## 9. Implementación por agentes

Grok será el agente implementador preferido en el flujo actual, trabajando desde Cursor como entorno de desarrollo y coordinación. Esta preferencia es operativa y puede revisarse sin cambiar los principios del proceso.

Para cada pantalla, el agente recibe:
- La tarea y su alcance.
- Constitución y documentos aplicables.
- Especificación funcional relacionada.
- SDC aprobado.
- Referencia exacta de Figma.
- Componentes y tokens disponibles.
- Criterios de aceptación y pruebas aplicables.

El agente debe implementar únicamente el alcance aprobado. Si descubre una necesidad no especificada, una contradicción o un estado ausente, debe informar antes de tomar una decisión de producto.

El resultado de implementación debe incluir:
- Resumen de lo construido.
- Archivos y componentes modificados.
- Correspondencia con criterios del SDC.
- Pruebas ejecutadas y resultados.
- Capturas o evidencia de los estados relevantes.
- Limitaciones, desviaciones y decisiones pendientes.

## 10. Validación y herramientas de prueba

Las pruebas se seleccionarán según la plataforma real, el tipo de interfaz y la utilidad profesional de la herramienta.

### 10.1 Playwright

Playwright será la opción preferida para pruebas de navegador y cualquier superficie web de Camporee que lo justifique. No se asumirá que automatiza directamente la interfaz nativa de Android.

### 10.2 Maestro

Maestro se probará como candidato para recorridos end-to-end de la aplicación móvil Android/React Native. Su adopción se decidirá tras un piloto sobre la aplicación real, valorando estabilidad, selectores accesibles, facilidad de mantenimiento, depuración, integración continua y utilidad profesional.

Playwright y Maestro pueden coexistir: cubren superficies diferentes. La elección final depende de la arquitectura de interfaz aprobada.

### 10.3 Storybook

Se probará cuando exista una biblioteca de componentes real. Storybook dispone de dos vías para React Native:
- **On-device:** se ejecuta dentro de la aplicación React Native o en simulador/dispositivo; ofrece mayor fidelidad nativa, aunque su conjunto de funciones es más limitado.
- **React Native Web:** presenta los componentes en un navegador usando React Native Web; ofrece una experiencia web más completa, pero puede diferir de la plataforma nativa y no todos los módulos nativos se comportan igual.

El piloto debe determinar qué opción (o combinación) sirve a los componentes reales de Camporee. Se evaluará el catálogo, variantes, estados, interacción, pruebas y colaboración con Figma. Storybook no sustituye Figma: muestra y permite probar componentes ejecutables, mientras Figma documenta la intención visual y el prototipo.

### 10.4 Revisión visual y accesibilidad

La validación debe combinar:
- Revisión humana frente al diseño aprobado.
- Capturas de estados relevantes y comparación visual cuando sea viable.
- Pruebas de interacción y recorridos automatizados.
- Comprobaciones de accesibilidad.
- Pruebas en dispositivos y tamaños de pantalla soportados.
- Validación de errores, carga, vacío, permisos y pérdida de contexto.

Una prueba automatizada no reemplaza la revisión humana de la experiencia ni la revisión de privacidad y seguridad.

## 11. Criterios generales de aceptación de UI

Una pantalla puede aceptarse cuando:

1. Cumple el propósito y los requisitos de la especificación funcional.
2. Coincide con el diseño aprobado en sus aspectos visuales relevantes.
3. Implementa las acciones y transiciones definidas.
4. Cubre la matriz de estados aplicable.
5. Respeta el sistema de diseño y reutiliza componentes.
6. Es usable en las dimensiones y condiciones definidas.
7. Cumple los requisitos de accesibilidad aplicables.
8. Respeta privacidad, permisos y protección de menores.
9. Pasa las pruebas acordadas.
10. Presenta evidencia suficiente y no tiene desviaciones críticas abiertas.

La pantalla no se considera aceptada si hay una desviación que cambie el significado de un estado, permita una acción no autorizada, exponga datos protegidos o contradiga el diseño aprobado.

## 12. Gestión de cambios y aprendizaje

El proceso se probará de manera incremental. Las herramientas y prácticas pueden cambiar con evidencia, pero las decisiones aprobadas no se alteran silenciosamente.

Toda propuesta de cambio relevante debe explicar:
- Problema observado.
- Evidencia o experiencia que lo motiva.
- Herramienta o regla afectada.
- Impacto en diseño, especificaciones, arquitectura y mantenimiento.
- Beneficio y coste.
- Si requiere revisión del chat central o modificación de documentos superiores.

El número de estrellas, descargas o menciones de una herramienta puede ser una señal de adopción, pero la evaluación también debe considerar actividad reciente, licencia, seguridad, comunidad, compatibilidad, documentación, coste de operación y posibilidad de migración.

## 13. Registro inicial de decisiones

| Tema | Decisión | Estado |
|---|---|---|
| Herramienta principal de diseño | Figma | Acordado |
| Conexión diseño-agente | Figma MCP | Acordado para probar |
| Contrato por pantalla | Screen Design Contract (SDC) | Acordado |
| Nivel de detalle | Cubrir estados, interacciones, microinteracciones, accesibilidad, responsive, privacidad y validación; justificar no aplicables | Acordado |
| Instrucciones persistentes | AGENTS.md en raíz + .cursor/rules/camporee-ui.mdc (Always Apply) | Creados |
| Habilidades | Agent Skills en formato abierto, en .agents/skills | Creado: SDC authoring, UI implementation y UI review |
| Contrato y plantillas | SDC_TEMPLATE.md e inventario inicial de CAMP-01 | Creados |
| Sistema de diseño | DESIGN_SYSTEM.md | Fundamentos creados; identidad visual y tokens pendientes |
| Implementación | Grok desde Cursor, revisable durante el proyecto | Acordado como flujo actual |
| Pruebas web | Playwright | Preferido |
| Pruebas móviles | Evaluar Maestro mediante piloto | Pendiente de prueba |
| Catálogo ejecutable | Evaluar Storybook al existir componentes reales y comprobar compatibilidad | Pendiente de prueba |
| Comparación visual | Capturas y revisión frente a Figma; automatizar donde sea viable | Acordado como práctica |
| Sistema de diseño | DESIGN_SYSTEM.md | Fundamentos y reglas registrados; identidad visual/tokens pendientes |
| Evaluación de herramientas | TOOLING_EVALUATION.md | Creada; pilotos Figma MCP, Maestro y Storybook pendientes |
| Plantilla SDC | SDC_TEMPLATE.md | Creada |
| Inventario de pantallas | CAMP-01_SCREEN_INVENTORY.md | Inicial y provisional |
| Autoridad de diseño | Producto/diseño aprueba; agente implementa sin inventar decisiones | Acordado |

## 14. Exclusiones y límites

Este documento no:
- Define la identidad visual definitiva, paleta o tipografía de Camporee.
- Selecciona la arquitectura técnica detallada.
- Añade capacidades al MVP.
- Sustituye las especificaciones funcionales.
- Obliga a adoptar una herramienta sin piloto de compatibilidad.
- Autoriza a un agente a aprobar su propio trabajo sin revisión.
- Garantiza que una integración MCP produzca código correcto por sí misma.

---

**Versión:** 0.1.0  
**Estado:** Propuesta aprobada para prueba y evolución  
**Fecha:** 2026-12-26  
**Documentos superiores:** Constitución 1.0.0 y MVP Scope 0.1.0  
