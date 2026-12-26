# Camporee — Evaluación de herramientas de diseño y validación

**Documento:** Tooling Evaluation  
**Versión:** 0.1.0  
**Fecha de corte de la revisión:** 2026-12-26  
**Estado:** Selección inicial y pilotos pendientes  
**Documento rector:** `docs/design/DESIGN_WORKFLOW.md`

> Las estrellas y forks son una captura orientativa de popularidad en GitHub en la fecha de revisión. Cambian con el tiempo y no prueban por sí solos calidad, seguridad, mantenimiento o adecuación.

## 1. Criterios de selección

Priorizamos:
- Uso profesional transferible y adopción reconocible.
- Licencia abierta cuando el tipo de herramienta lo permita.
- Comunidad y mantenimiento visibles.
- Documentación, estabilidad y calidad de integración.
- Compatibilidad con Android y React Native cuando aplique.
- Capacidad de integrarse al flujo de agentes sin depender de instrucciones manuales repetidas.
- Coste operativo y facilidad de sustituir una herramienta si deja de convenir.

No elegiremos una herramienta únicamente por sus estrellas. La evaluación debe considerar releases recientes, issues, seguridad, licencia, compatibilidad real y prueba en nuestro repositorio.

## 2. Herramientas y decisión

| Herramienta | Licencia / apertura | Señal pública observada | Uso en Camporee | Estado |
|---|---|---:|---|---|
| Figma | Plataforma propietaria; MCP oficial | Ecosistema de diseño profesional | Fuente de diseño, componentes, variables y prototipos | Seleccionada |
| Figma MCP | Servidor oficial de Figma; requiere cuenta y permisos | Integración oficial con Cursor y otros clientes | Llevar contexto estructurado de Figma al agente | Seleccionado para configurar |
| Playwright | Apache-2.0 | Aproximadamente 103k estrellas / 7.3k forks en `microsoft/playwright` | Pruebas de navegador y superficies web | Preferido |
| Maestro | Apache-2.0 para el framework | Aproximadamente 16.8k estrellas / 1.1k forks en `mobile-dev-inc/Maestro` | Piloto E2E móvil Android/React Native | Piloto pendiente |
| Storybook | MIT | Aproximadamente 91.5k estrellas en repositorio principal; 1.3k en `storybookjs/react-native` | Catálogo y pruebas aisladas de componentes reales | Piloto pendiente |
| Agent Skills | Formato abierto | Adoptado por múltiples clientes/agentes | Procedimientos reutilizables con `SKILL.md` | Seleccionado |
| AGENTS.md | Convención abierta de instrucciones de repositorio | Compatible con varios agentes de programación | Reglas compartidas y contexto permanente | En uso |
| Cursor/Grok Build Project Rules | Formato propio del cliente (`.mdc`) | Documentación oficial del cliente | Guardrails always-on del entorno implementador | En uso |

### 2.1 Figma

Figma es una plataforma propietaria, no una dependencia open source. Se elige por su ecosistema de diseño colaborativo, bibliotecas, prototipado y la integración MCP oficial.

Documentación: https://developers.figma.com/docs/figma-mcp-server/

Estado de la conexión Camporee (2026-12-26):
- Autenticación MCP confirmada.
- La cuenta informa un plan Starter y una seat Full en el equipo personal.
- Se creó el archivo [Camporee — Dirección visual y sistema de diseño](https://www.figma.com/design/Y8zOW13Hl42Nmdv30W3IHL).
- La creación del archivo no demuestra que las operaciones de lectura o escritura de canvas estén disponibles bajo el plan actual.

Límites a tener presentes:
- La documentación actual indica que escribir frames, componentes, variables y Auto Layout mediante MCP requiere plan Professional, Education, Organization o Enterprise y permiso de edición. Starter no aparece entre los planes compatibles con Write to canvas.
- La lectura MCP depende del plan y tipo de seat. La tabla oficial muestra hasta 20 llamadas mensuales para seats View/Collab en Starter; no lista una cuota para Full en Starter. Como la cuenta reporta una combinación Starter + Full, debemos probar lectura real sobre un frame antes de darla por garantizada.
- No se ha consumido Figma AI credit en esta configuración inicial.

Configuración preferida:
- Utilizar el plugin oficial de Figma en Cursor/Grok Build cuando esté disponible.
- Usar el servidor remoto oficial `https://mcp.figma.com/mcp`.
- Autenticar la cuenta y comprobar acceso al archivo.
- Mantener SDC y decisiones aprobadas vinculados al frame/nodo correspondiente.

La escritura en el lienzo depende del plan de Figma, permisos de edición y cliente MCP. No asumir que la lectura y la escritura tienen los mismos permisos.

### 2.2 Playwright

Repositorio: https://github.com/microsoft/playwright

Playwright es un framework de automatización y testing web que soporta Chromium, Firefox y WebKit. Su repositorio es open source bajo Apache-2.0 y supera las 100 mil estrellas en la captura revisada.

Decisión:
- Preferir Playwright para páginas web, paneles web y superficies ejecutadas en navegador.
- No asumir que sustituye un framework de pruebas E2E de interfaz nativa Android.

### 2.3 Maestro

Repositorio: https://github.com/mobile-dev-inc/Maestro

Maestro es open source bajo Apache-2.0. El framework permite flujos E2E para Android, iOS y web, con comandos YAML y automatización basada en la capa de accesibilidad de la plataforma.

Decisión:
- Realizar un piloto con recorridos reales de Camporee en Android cuando exista una build ejecutable.
- Evaluar estabilidad, selectores accesibles, depuración, ejecución en emulador/dispositivo, CI y mantenimiento de flujos.
- El framework/CLI es open source. Maestro Studio Desktop, aunque se ofrece gratuitamente, no es open source; no será requisito del proceso.

### 2.4 Storybook

Repositorio principal: https://github.com/storybookjs/storybook  
Storybook para React Native: https://github.com/storybookjs/react-native  
Documentación de opciones React Native: https://storybook.js.org/docs/get-started/frameworks/react-native-web-vite

Storybook es open source bajo MIT y permite desarrollar, documentar y probar componentes en aislamiento. Para React Native existen dos opciones con compromisos distintos:

- **On-device:** se ejecuta en la app/simulador/dispositivo. Mayor fidelidad a módulos y plataforma nativa, con un conjunto de funciones más limitado.
- **React Native Web:** presenta componentes en navegador mediante React Native Web. El entorno es más rico, pero algunos módulos y comportamientos nativos no se reproducen exactamente.

Decisión:
- Probar Storybook cuando exista una primera biblioteca real de componentes.
- Comparar ambas opciones con componentes reales de Camporee.
- No adoptarlo solamente para documentar frames de Figma: Figma ya resuelve el catálogo de intención visual. Storybook debe aportar valor al permitir ejecutar componentes reales, variar props, explorar estados y probar interacción.

### 2.5 Agent Skills

Especificación: https://agentskills.io/specification  
Descripción: https://agentskills.io/home  
Guía de Skills para Cursor/Grok Build: https://docs.grok.com/build/agents-window/help/customization/skills

Se utilizará el formato abierto `SKILL.md`, que permite empaquetar instrucciones, recursos y scripts opcionales en una habilidad reutilizable. La estructura y ruta de descubrimiento dependen del cliente.

Para el agente principal Cursor/Grok Build se utiliza:
` .cursor/skills/<skill-name>/SKILL.md `

Las habilidades iniciales:
- `camporee-sdc-authoring`
- `camporee-ui-implementation`
- `camporee-ui-review`

Si se incorpora otro agente, verificar su ruta de skills y compatibilidad antes de duplicar o migrar. No asumir que todos los clientes descubren las habilidades desde la misma carpeta.

## 3. Pilotos requeridos

### Figma MCP
- [x] Añadir el plugin/servidor oficial en Cursor/Grok Build.
- [x] Autenticar la cuenta.
- [x] Crear el archivo de trabajo de dirección visual.
- [ ] Comprobar lectura de un frame real.
- [ ] Confirmar si el plan permite escritura MCP en canvas; según la documentación actual, requiere plan Professional o superior.
- [ ] Verificar lectura de componentes, variables, Auto Layout y anotaciones.
- [ ] Comprobar si el plan/permisos permiten escritura en lienzo; no es requisito para la primera fase.
- [ ] Confirmar que los agentes consultan el frame correcto y no solo capturas.

### Maestro
- [ ] Ejecutar un flujo sencillo de apertura y navegación en Android.
- [ ] Identificar elementos por etiquetas/IDs de accesibilidad estables.
- [ ] Cubrir un flujo con formulario, validación, carga y error.
- [ ] Evaluar capturas, depuración, CI y estabilidad.

### Storybook
- [ ] Implementar un componente real y reusable.
- [ ] Crear historias para sus variantes y estados.
- [ ] Comparar on-device y React Native Web.
- [ ] Verificar interacción, documentación y pruebas.
- [ ] Decidir adopción según beneficio observado.

## 4. Regla de revisión

Volver a evaluar estas herramientas cuando:
- Cambie sustancialmente el stack de Camporee.
- Una herramienta pierda mantenimiento o compatibilidad.
- Aparezca una alternativa de mayor adopción o mejor adecuación.
- Un piloto muestre fricción o valor insuficiente.
- Cambien licencias, permisos, precios o condiciones de uso.

La decisión final debe apoyarse en una prueba dentro de Camporee y quedar documentada. Los indicadores de popularidad son evidencia complementaria, no un criterio único.
