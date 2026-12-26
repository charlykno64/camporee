# Camporee — Sistema de diseño

**Documento:** Design System  
**Versión:** 0.1.0  
**Estado:** Fundamentos y reglas aprobados; identidad visual y tokens pendientes de definición  
**Ámbito:** Todas las áreas de Camporee  
**Proceso rector:** `docs/design/DESIGN_WORKFLOW.md`

---

## 1. Propósito

**Archivo de trabajo en Figma:** [Camporee — Dirección visual y sistema de diseño](https://www.figma.com/design/Y8zOW13Hl42Nmdv30W3IHL)  
El archivo se creó como espacio de trabajo inicial; todavía no contiene una dirección visual aprobada.

Este documento establecerá los fundamentos visuales y los componentes reutilizables de Camporee. Es la fuente de referencia para mantener una interfaz coherente entre áreas, pantallas y agentes implementadores.

La versión inicial fija la estructura de trabajo y las reglas de consistencia. **No establece todavía una paleta, tipografía, iconografía ni estilo visual definitivos.** Esas decisiones se diseñarán y aprobarán en Figma durante la fase de dirección visual.

## 2. Principios del sistema

1. Claridad antes que decoración: la jerarquía debe ayudar a comprender el contenido y la acción.
2. Identidad propia: Camporee no debe parecer una plantilla genérica ni una copia de otro producto.
3. Consistencia: patrones equivalentes deben verse y comportarse de forma equivalente.
4. Reutilización: preferir componentes y tokens compartidos frente a valores aislados.
5. Inclusión y legibilidad: el sistema debe servir a adolescentes, jóvenes y adultos responsables.
6. Accesibilidad desde el principio: contraste, escalado de texto, lector de pantalla, foco y áreas táctiles son criterios del componente.
7. Seguridad: los estilos y patrones de UI no deben comunicar permisos o estados que el sistema no haya confirmado.
8. Movimiento intencional: animaciones solo cuando informen, orienten o ayuden a comprender una transición.

## 3. Fundamentos visuales pendientes

Los siguientes elementos se definirán mediante exploración y aprobación en Figma. Ningún agente debe inventarlos ni fijarlos por conveniencia.

| Fundamento | Qué debemos decidir | Estado |
|---|---|---|
| Identidad visual | Personalidad, referencias y principios visuales | Pendiente |
| Color | Paleta semántica y modos de color si aplican | Pendiente |
| Tipografía | Familias, escala, pesos y alturas de línea | Pendiente |
| Espaciado | Escala y reglas de composición | Pendiente |
| Forma | Radios, bordes, elevación y superficies | Pendiente |
| Iconografía | Familia, tamaños y reglas de uso | Pendiente |
| Ilustración y fotografía | Estilo, procedencia, licencias y tratamiento | Pendiente |
| Movimiento | Principios, duraciones y curvas | Pendiente |
| Componentes | Catálogo, variantes, estados y composición | Pendiente |

## 4. Tokens

Los valores visuales deberán definirse como variables/tokens en Figma y reflejarse en el código mediante una correspondencia estable.

Categorías iniciales:

- Color primitivo y color semántico.
- Tipografía: familia, tamaño, peso, altura de línea y espaciado.
- Espaciado y tamaño.
- Radio y borde.
- Elevación/sombra.
- Opacidad.
- Movimiento: duración y curva.
- Dimensiones de controles y áreas táctiles.

Reglas:
- Los componentes deben consumir tokens semánticos cuando estén definidos.
- Evitar valores literales duplicados.
- No crear aliases o escalas paralelas sin justificación.
- Nombrar tokens por función y significado, no solo por su valor visual.
- Documentar modos y temas solo cuando exista una necesidad aprobada.

## 5. Componentes

El catálogo crecerá desde necesidades reales de los recorridos, no por anticipación especulativa.

Inventario inicial a evaluar (no significa que todos deban crearse inmediatamente):

- Botones y acciones.
- Campos, selectores y controles de formulario.
- Búsqueda y filtros.
- Tarjetas y elementos de lista.
- Navegación y encabezados.
- Etiquetas e indicadores de estado.
- Alertas, banners, toasts y diálogos.
- Indicadores de carga y esqueletos.
- Estados vacíos y de error.
- Componentes de progreso cuando el alcance lo requiera.

Cada componente deberá documentar:
- Propósito y cuándo usarlo.
- Variantes y propiedades.
- Estados visuales y funcionales.
- Comportamiento en tamaños distintos.
- Nombre/rol/estado accesible.
- Reglas de contenido.
- Ejemplos y usos no recomendados.
- Correspondencia Figma ↔ código una vez implementado.

## 6. Estados de componentes

Los estados habituales a contemplar, cuando correspondan:

- Default.
- Hover (solo superficies compatibles).
- Pressed.
- Focused / focus-visible.
- Selected.
- Disabled.
- Loading.
- Error / invalid.
- Success.
- Read-only.

Los estados de negocio (por ejemplo, una solicitud pendiente o una membresía aprobada) no se deben confundir con estados de interacción del componente. Deben modelarse y comunicarse por separado.

## 7. Accesibilidad y contenido

- El color nunca será el único medio para transmitir información.
- Todos los elementos interactivos requieren nombre accesible y rol apropiado.
- Mantener orden de lectura y foco lógico.
- El texto debe soportar escalado sin truncar información esencial.
- Los controles deben tener áreas táctiles adecuadas para uso móvil.
- Proveer alternativas a gestos complejos.
- Respetar preferencias de movimiento reducido.
- Los mensajes deben explicar qué ocurrió y cómo continuar.
- Evitar lenguaje culpabilizador, ambiguo o excluyente.
- No representar una acción como exitosa hasta confirmación.

## 8. Figma y código

Figma será la fuente de referencia para la intención visual: variables, componentes, variantes, auto layout, prototipos y anotaciones.

Figma MCP transmite contexto estructurado al agente; no convierte por sí solo un diseño en código terminado ni elimina la necesidad de revisión. Para mejorar la transferencia:
- Nombrar capas y componentes de forma descriptiva.
- Usar Auto Layout en estructuras que deban adaptarse.
- Preferir variables y componentes reutilizables.
- Añadir anotaciones para comportamientos que no se entienden visualmente.
- Mantener enlaces a la especificación y SDC desde el diseño cuando sea posible.
- Evaluar Code Connect para relacionar componentes Figma con componentes implementados.

La biblioteca Figma representa la intención de diseño. Storybook, si se adopta, representa los componentes ejecutables y sus estados. La correspondencia entre ambos se debe mantener explícita.

## 9. Storybook

Storybook se evaluará en un piloto cuando exista un conjunto inicial de componentes reutilizables.

La evaluación considerará dos alternativas para React Native:
- **On-device:** mayor fidelidad al entorno nativo y a módulos del dispositivo, con un conjunto de funciones más limitado.
- **React Native Web:** exploración desde navegador con un ecosistema de Storybook más completo, pero sujeto a las diferencias de React Native Web.

No se asumirá que una opción reproduce fielmente a la otra. Se seleccionará según los componentes reales, compatibilidad y necesidades del equipo. La adopción no es requisito para aprobar el primer diseño.

## 10. Gobernanza

- El equipo de producto/diseño aprueba identidad, tokens, componentes y patrones.
- Los agentes pueden proponer mejoras, pero no convertirlas en estándar sin revisión.
- Cambios a tokens o componentes compartidos deben revisar su impacto en todas las áreas consumidoras.
- Una desviación local debe justificarse y registrarse.
- La implementación debe actualizar el catálogo y las referencias cuando cambia un componente.
- Los componentes no deben crearse únicamente para que un mockup parezca completo; deben responder a una necesidad reutilizable.

---

**Próxima fase:** dirección visual inicial y definición de fundamentos visuales en Figma.  
**No definido todavía:** paleta, tipografía, estilo gráfico, tokens concretos y biblioteca de componentes aprobada.
