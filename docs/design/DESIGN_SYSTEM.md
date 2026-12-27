# Camporee — Sistema de diseño

**Documento:** Design System  
**Versión:** 0.4.0  
**Estado:** Dirección visual conceptual aprobada; composición inicial en exploración; paleta, tipografía y tokens concretos pendientes  
**Ámbito:** Todas las áreas de Camporee  
**Proceso rector:** `docs/design/DESIGN_WORKFLOW.md`

---

## 1. Propósito

**Archivo de trabajo en Figma:** [Camporee — Dirección visual y sistema de diseño](https://www.figma.com/design/Y8zOW13Hl42Nmdv30W3IHL)  
El archivo se creó como espacio de trabajo inicial; todavía no contiene los diseños finales.

Este documento establece los fundamentos visuales y los componentes reutilizables de Camporee. Es la fuente de referencia para mantener una interfaz coherente entre áreas, pantallas y agentes implementadores.

La versión actual fija una dirección visual conceptual. No establece todavía códigos de color, tipografía, iconografía ni tokens definitivos; esos detalles se explorarán y validarán en Figma.

## 2. Principios del sistema

1. Claridad antes que decoración: la jerarquía debe ayudar a comprender el contenido y la acción.
2. Identidad propia: Camporee no debe parecer una plantilla genérica ni una copia de otro producto.
3. Consistencia: patrones equivalentes deben verse y comportarse de forma equivalente.
4. Reutilización: preferir componentes y tokens compartidos frente a valores aislados.
5. Inclusión y legibilidad: el sistema debe servir a adolescentes, jóvenes y adultos responsables.
6. Accesibilidad desde el principio: contraste, escalado de texto, lector de pantalla, foco y áreas táctiles son criterios del componente.
7. Seguridad: los estilos y patrones de UI no deben comunicar permisos o estados que el sistema no haya confirmado.
8. Movimiento intencional: animaciones solo cuando informen, orienten o ayuden a comprender una transición.

## 3. Dirección visual aprobada

### 3.1 Concepto rector

**Comunidad que inspira a crecer.**

Camporee debe sentirse como un espacio al que los Conquistadores quieran entrar y en el que padres, tutores y directores puedan confiar. La identidad debe unir atractivo emocional y madurez visual, sin crear dos lenguajes distintos para jóvenes y adultos.

La composición de personalidad aprobada es:

- **Comunidad y pertenencia (C):** dimensión humana y social dominante. Amistad, acompañamiento, identidad compartida y vínculos.
- **Crecimiento y propósito (B):** dimensión emocional y aspiracional. Esperanza, progreso, propósito y horizonte.
- **Exploración (A):** acento visual secundario. Rutas, mapas, descubrimiento y aventura, utilizados con moderación.

### 3.2 Criterio de doble percepción

La misma identidad debe responder a dos expectativas:

- **Conquistador de 12 años:** debe percibir Camporee como emocionante, cercana, atractiva y un lugar donde descubrir cosas, ver su progreso y sentirse parte de una comunidad.
- **Director de 45 años:** debe percibir una herramienta seria, confiable, clara, segura y bien construida.

No se deben resolver estas expectativas mediante dos identidades visuales separadas. La emoción debe venir de la narrativa visual, la fotografía, los acentos y la composición; la confianza, de la consistencia, la legibilidad, la jerarquía y la calidad de interacción.

### 3.3 Dirección cromática

**Azul vivo como color principal de identidad y energía/acción; azul profundo como color complementario para aportar profundidad, contraste y estabilidad según las necesidades de cada pantalla.**

La elección responde tanto a criterios de producto como a su conexión simbólica con la identidad visual del Ministerio Juvenil Adventista: el azul aparece en elementos representativos de Conquistadores, Aventureros y Guías Mayores, incluida la espada del emblema de Conquistadores y elementos de sus banderas.

Criterios para desarrollar la paleta:

- El azul vivo será el ancla cromática protagonista y comunicará energía, acción, descubrimiento y progreso.
- El azul profundo complementará al azul vivo cuando la composición necesite profundidad, contraste, estabilidad o una presencia más sobria.
- La proporción y el uso de ambos tonos podrán variar según el propósito de la pantalla; no se asignará el azul profundo exclusivamente a fondos ni el azul vivo exclusivamente a botones.
- Explorar tonos cálidos —por ejemplo, ámbar o dorado suave— como acentos de esperanza, energía y crecimiento.
- Utilizar fondos claros y neutros cálidos cuando ayuden a aportar cercanía y legibilidad.
- Los tonos complementarios deben evitar que la interfaz se vuelva fría, corporativa o excesivamente institucional.
- La paleta debe ser inclusiva y no apoyarse en códigos de género estereotipados.

La elección de azul es una **dirección cromática aprobada**, no una paleta final. Los tonos, proporciones, roles semánticos, contraste y estados deberán probarse antes de convertirse en tokens.

### 3.4 Recursos visuales y límites

Recursos que vale la pena explorar:
- Fotografía humana, natural y auténtica que represente comunidad y acompañamiento.
- Luz, amaneceres y horizontes como metáforas discretas de esperanza y crecimiento.
- Líneas topográficas, rutas y referencias de exploración como acentos gráficos.
- Composiciones dinámicas y optimistas, equilibradas con una estructura de interfaz clara.

Evitar:
- Estética militar, camuflaje o códigos visuales que hagan parecer Camporee una aplicación militar.
- Una apariencia excesivamente infantil o caricaturesca.
- Una estética estereotípicamente femenina o masculina.
- Exceso de medallas, puntos, trofeos o recompensas como recurso central.
- Una interfaz fría, burocrática o excesivamente institucional.
- Recursos religiosos genéricos que no construyan una identidad propia.

### 3.5 Registro de exploración inicial de composición

Se revisaron varias exploraciones de interfaz y se aprobaron estas decisiones de dirección:

- **Alternativa A — bienvenida:** será la referencia conceptual para la pantalla de bienvenida, antes del acceso. Sus rasgos preferidos son la composición limpia, fotografía de un grupo de Conquistadores, mensaje principal claro, llamada a la acción y superficies claras.
- **Alternativa B — inicio autenticado:** será la referencia conceptual para la pantalla de inicio después del acceso. Debe ofrecer más accesos y contenido útil, manteniendo superficies claras y un uso equilibrado de los dos azules.
- La luz cálida del amanecer gustó como recurso atmosférico para la bienvenida, pero no es un requisito de identidad ni debe imponerse en todas las pantallas.
- Una composición con una superficie azul demasiado dominante se percibió como excesiva. Mantener áreas claras y reservar el azul para crear jerarquía, energía y énfasis.
- La imagen generada para presentar la comparación A/B tuvo un problema de presentación y no constituye una referencia visual válida. No utilizarla como base de diseño ni como evidencia de aprobación.

**Estado al cierre de la sesión:** se aprobó la asignación conceptual A para bienvenida y B para inicio autenticado. Esto no equivale a aprobar las pantallas finales, su contenido funcional, navegación o estados. No se ha aprobado ningún SDC ni se han añadido funcionalidades al MVP.

**Continuación pendiente:** diseñar y revisar por separado las pantallas A y B, contrastando sus contenidos y recorridos con `docs/product/mvp_scope.md` antes de crear los SDC correspondientes.

## 4. Fundamentos visuales pendientes

Los siguientes elementos se definirán mediante exploración y aprobación en Figma. Ningún agente debe inventarlos ni fijarlos por conveniencia.

| Fundamento | Qué debemos decidir | Estado |
|---|---|---|
| Identidad visual | Personalidad, referencias y principios visuales | Dirección conceptual aprobada |
| Color | Paleta semántica, tonos, proporciones y modos si aplican | Azul vivo protagonista y azul profundo complementario aprobados; tonos y paleta pendientes |
| Tipografía | Familias, escala, pesos y alturas de línea | Pendiente |
| Espaciado | Escala y reglas de composición | Pendiente |
| Forma | Radios, bordes, elevación y superficies | Pendiente |
| Iconografía | Familia, tamaños y reglas de uso | Pendiente |
| Ilustración y fotografía | Estilo, procedencia, licencias y tratamiento | Pendiente |
| Movimiento | Principios, duraciones y curvas | Pendiente |
| Componentes | Catálogo, variantes, estados y composición | Pendiente |

## 5. Tokens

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

## 6. Componentes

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

## 7. Estados de componentes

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

## 8. Accesibilidad y contenido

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

## 9. Figma y código

Figma será la fuente de referencia para la intención visual: variables, componentes, variantes, auto layout, prototipos y anotaciones.

Figma MCP transmite contexto estructurado al agente; no convierte por sí solo un diseño en código terminado ni elimina la necesidad de revisión. Para mejorar la transferencia:
- Nombrar capas y componentes de forma descriptiva.
- Usar Auto Layout en estructuras que deban adaptarse.
- Preferir variables y componentes reutilizables.
- Añadir anotaciones para comportamientos que no se entienden visualmente.
- Mantener enlaces a la especificación y SDC desde el diseño cuando sea posible.
- Evaluar Code Connect para relacionar componentes Figma con componentes implementados.

La biblioteca Figma representa la intención de diseño. Storybook, si se adopta, representa los componentes ejecutables y sus estados. La correspondencia entre ambos se debe mantener explícita.

## 10. Storybook

Storybook se evaluará en un piloto cuando exista un conjunto inicial de componentes reutilizables.

La evaluación considerará dos alternativas para React Native:
- **On-device:** mayor fidelidad al entorno nativo y a módulos del dispositivo, con un conjunto de funciones más limitado.
- **React Native Web:** exploración desde navegador con un ecosistema de Storybook más completo, pero sujeto a las diferencias de React Native Web.

No se asumirá que una opción reproduce fielmente a la otra. Se seleccionará según los componentes reales, compatibilidad y necesidades del equipo. La adopción no es requisito para aprobar el primer diseño.

## 11. Gobernanza

- El equipo de producto/diseño aprueba identidad, tokens, componentes y patrones.
- Los agentes pueden proponer mejoras, pero no convertirlas en estándar sin revisión.
- Cambios a tokens o componentes compartidos deben revisar su impacto en todas las áreas consumidoras.
- Una desviación local debe justificarse y registrarse.
- La implementación debe actualizar el catálogo y las referencias cuando cambia un componente.
- Los componentes no deben crearse únicamente para que un mockup parezca completo; deben responder a una necesidad reutilizable.

---

**Próxima fase:** exploración de tonos y proporciones de la paleta azul, seguida de tipografía y lenguaje gráfico en Figma.  
**No definido todavía:** códigos de color, roles semánticos finales, tipografía, estilo gráfico definitivo, tokens concretos y biblioteca de componentes aprobada.
