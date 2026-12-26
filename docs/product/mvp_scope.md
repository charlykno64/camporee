# Camporee — MVP Scope

**Producto:** Camporee  
**Documento:** Mapa y alcance funcional del MVP  
**Versión:** 0.1.0  
**Estado:** Borrador para revisión  
**Constitución de referencia:** `.specify/memory/constitution.md` — versión 1.0.0  
**Plataforma inicial:** Android  
**Tecnología objetivo:** React Native

---

## 1. Propósito de este documento

Este documento define el mapa funcional del MVP de Camporee.

Su propósito es organizar las capacidades que formarán parte de la primera versión del producto, establecer sus límites, identificar dependencias y preparar el trabajo posterior de diseño UX/UI y especificación funcional.

No es una especificación funcional detallada, un documento de arquitectura ni un plan de implementación.

Su función es servir como referencia común para decidir:

- Qué construiremos en el MVP.
- Qué problemas de usuario resolverá cada área.
- Qué actores participarán.
- Cómo se relacionan las distintas áreas funcionales.
- Qué funcionalidades quedan fuera del MVP.
- Qué decisiones ya están acordadas y cuáles siguen pendientes.
- En qué orden conviene diseñar, especificar e implementar.

Las especificaciones funcionales posteriores deberán respetar este documento y la Constitución ratificada.

## 2. Visión del MVP

El MVP de Camporee debe demostrar que la plataforma puede acompañar al Conquistador en su relación con el movimiento y con su club, ayudándolo a comprender su situación y su progreso.

Debe servir a dos grandes grupos:

1. Personas que ya pertenecen a un club de Conquistadores.
2. Personas que todavía no pertenecen a un club y desean conocer el movimiento o encontrar una oportunidad para participar.

El MVP no debe ser únicamente una herramienta administrativa para directores ni una aplicación para consultar puntuaciones de Camporees.

La prioridad es construir una experiencia útil para el Conquistador, sin descuidar las herramientas necesarias para que los clubes puedan organizarse y acompañar a sus integrantes.

### 2.1 Objetivo principal

Demostrar el valor de una plataforma que permita al Conquistador:

- Conocer su situación dentro del movimiento.
- Descubrir qué son los Conquistadores si todavía no los conoce.
- Encontrar clubes y oportunidades de participación.
- Vincularse con un club mediante un proceso autorizado.
- Consultar su club y unidad.
- Conocer su progreso, clases, especialidades y logros.
- Acceder a recursos espirituales y educativos.

Al mismo tiempo, el MVP debe proporcionar a los responsables las herramientas básicas para administrar membresías, autoridades y datos necesarios para el funcionamiento seguro del club.

### 2.2 Principio de experiencia

**Primero claridad, después oportunidades.**

La experiencia debe ayudar al usuario a comprender dónde está, qué ha conseguido, qué le falta, cuál es su siguiente paso y por qué es importante.

## 3. Organización funcional del MVP

El MVP se organizará inicialmente en seis áreas funcionales.

Estas áreas representan dominios de producto y no necesariamente módulos técnicos, paquetes de software o secciones independientes de la interfaz.

La división podrá ajustarse durante el diseño y la especificación, siempre que se conserven las responsabilidades y los límites funcionales acordados.

### Área 01 — Primera experiencia, cuenta y descubrimiento

**Objetivo:** permitir que cualquier persona comience a utilizar Camporee y encuentre una experiencia adecuada a su situación.

**Usuarios principales:**
- Conquistador que ya pertenece a un club.
- Joven interesado en participar.
- Persona que desea descubrir qué son los Conquistadores.

**Alcance funcional:**
- Bienvenida y presentación de Camporee.
- Registro y autenticación.
- Inicio y cierre de sesión.
- Recuperación de cuenta.
- Identificación de la situación inicial del usuario.
- Contenido introductorio sobre el movimiento.
- Exploración sin necesidad de pertenecer a un club.
- Descubrimiento y búsqueda de clubes.
- Información básica de los clubes que permita conocerlos y evaluar una posible participación.

**Experiencia inicial acordada:**

La aplicación debe permitir identificar cuál de estas situaciones describe al usuario:

1. Ya pertenezco a un club.
2. Conozco los clubes y quiero participar.
3. Quiero descubrir qué son los Conquistadores.

La elección debe personalizar la experiencia, no limitar injustificadamente el acceso.

**Límites:**
- No debe exponer perfiles de menores a desconocidos.
- No debe facilitar que personas desconocidas localicen menores.
- No debe exigir una membresía para consultar contenido introductorio.

**Pendiente de diseño:**
- Flujo completo de bienvenida.
- Navegación inicial.
- Campos necesarios para el registro.
- Tratamiento de edades y cuentas de menores.
- Información pública de los clubes.
- Experiencia de búsqueda y descubrimiento.

### Área 02 — Clubes, membresías y organización

**Objetivo:** permitir que los clubes estén representados en Camporee y que sus integrantes, unidades y responsables tengan relaciones y permisos claros.

**Usuarios principales:**
- Conquistador.
- Padre, madre o tutor.
- Consejero.
- Subdirector.
- Director.
- Pastor o autoridad superior.
- Administrador de Camporee.

**Alcance funcional:**
- Consulta de la información del club.
- Solicitudes de ingreso.
- Aprobación o rechazo de membresías.
- Consulta de la membresía y unidad del Conquistador.
- Administración básica de integrantes.
- Roles y permisos.
- Registro de autoridades.
- Verificación de directores y pastores.
- Vigencias configurables de cargos.
- Fechas de revisión y renovación.
- Gestión de bajas conforme a las atribuciones correspondientes.
- Trazabilidad mínima de operaciones administrativas.

**Reglas acordadas:**

La cuenta de usuario es independiente de la membresía.

Un usuario puede tener una cuenta sin pertenecer a ningún club.

Solicitar pertenencia no equivale a tener una membresía aprobada.

La aprobación de membresía debe realizarla un director previamente autorizado.

**Proceso manual de autorización parental:**

Durante el MVP, el administrador del proyecto verifica y autoriza manualmente a los directores.

El director autorizado es responsable de seguir el procedimiento de inscripción del club y obtener el consentimiento firmado del padre, madre o tutor legal del menor.

La aprobación de membresía en Camporee presupone que el director autorizado ha cumplido ese procedimiento.

No se contempla un sistema independiente de autorización parental dentro de Camporee para el MVP.

**Autoridad y vigencias:**

Los responsables deben tener atribuciones correspondientes a su nivel organizativo. No todos los directores pueden aprobar cualquier club o autoridad.

Los periodos de vigencia deben ser configurables y no depender automáticamente del año calendario.

**Límites:**
- No se desarrollará un sistema organizativo excesivamente complejo para una adopción inicial.
- Los movimientos administrativos conservarán únicamente la trazabilidad necesaria para el MVP.
- La automatización de la verificación de autoridades queda para versiones futuras.

**Pendiente de diseño y especificación:**
- Estructura de información de clubes y unidades.
- Estados completos de una solicitud.
- Reglas de aprobación y rechazo.
- Matriz de roles y permisos.
- Flujo de cambios de club.
- Procedimiento de bajas.
- Jerarquía organizativa y atribuciones detalladas.

### Área 03 — Perfil y progreso del Conquistador

**Objetivo:** permitir que el Conquistador conozca su trayectoria y comprenda su progreso dentro del movimiento.

**Usuarios principales:**
- Conquistador.
- Consejero.
- Director.
- Otros responsables autorizados, según sus funciones.

**Alcance funcional:**
- Perfil personal.
- Historial personal.
- Consulta de clases.
- Consulta de especialidades.
- Registro de logros anteriores declarados.
- Consulta de reconocimientos.
- Diferenciación de estados de los logros.

**Estados de los logros:**

La plataforma debe distinguir claramente entre:

1. Declarado por el usuario.
2. Reconocido por el club.
3. Formalmente verificado.

Un logro declarado no debe presentarse como oficialmente reconocido ni verificado.

**Experiencia deseada:**

El usuario debe poder comprender qué ha conseguido, qué le falta y cuáles son sus siguientes oportunidades de progreso.

El progreso debe representar aprendizaje, esfuerzo, servicio y crecimiento, no reducir el valor de la persona a puntos o clasificaciones.

**Límites:**
- No se desarrollará un sistema completo de asignación de actividades individuales.
- No se desarrollará la asignación de actividades de unidad.
- No se incluirá validación formal de evidencias y requisitos de especialidades.
- No se implementará gamificación avanzada.

**Pendiente de diseño y especificación:**
- Estructura del perfil.
- Presentación visual del progreso.
- Organización de clases y especialidades.
- Información de requisitos y estados.
- Tratamiento de logros anteriores.
- Permisos para consultar y modificar información.

### Área 04 — Recursos espirituales y educativos

**Objetivo:** ofrecer recursos que ayuden al crecimiento espiritual y educativo del Conquistador y faciliten el acceso a contenidos relevantes del ministerio.

**Usuarios principales:**
- Conquistador.
- Persona interesada en conocer el movimiento.
- Responsables del club.

**Alcance funcional:**
- Consulta de recursos espirituales.
- Consulta de recursos educativos.
- Organización y clasificación básica de contenidos.
- Acceso a contenido introductorio sobre los Conquistadores.
- Presentación de recursos con información suficiente para comprender su propósito.

**Condiciones:**
- Los recursos deben respetar los derechos de uso y distribución.
- No se debe asumir que todos los materiales estarán disponibles desde el lanzamiento.
- El contenido debe responder al propósito espiritual y educativo del producto.

**Límites:**
- No se contempla una plataforma editorial compleja.
- No se contempla un sistema avanzado de cursos o aprendizaje.
- No se contempla asignación de actividades o tareas por consejeros.

**Pendiente de diseño y especificación:**
- Categorías y organización de contenidos.
- Tipos de recursos.
- Administración y publicación.
- Fuentes de contenido y derechos de uso.
- Relación entre recursos y progreso personal.

### Área 05 — Cuidado, seguridad y protección

**Objetivo:** proteger a los usuarios, especialmente a los menores, y proporcionar información pertinente para responder ante situaciones de emergencia.

**Usuarios principales:**
- Conquistador.
- Miembros de su unidad.
- Consejeros.
- Directores.
- Administrador de Camporee.

**Alcance funcional:**

**Información médica y de emergencia:**
- Registro de información pertinente para el cuidado del Conquistador.
- Contactos de emergencia.
- Consulta restringida de información necesaria en situaciones de cuidado.
- Protección reforzada de datos médicos.
- Acceso basado en responsabilidades y necesidad legítima.

La información de emergencia pertinente debe estar disponible para los miembros de la unidad y responsables autorizados que la necesiten para proteger o atender al Conquistador.

Esto no implica acceso general al expediente médico completo.

**Seguridad de cuentas y comunidad:**
- Protección básica de autenticación.
- Limitación de intentos abusivos.
- Recuperación segura de cuentas.
- Bloqueo o suspensión cuando corresponda.
- Reporte de suplantación.
- Denuncias e incidentes.
- Gestión sencilla de casos.
- Confidencialidad del denunciante.
- Escalamiento de incidentes graves fuera de la jerarquía directa del club cuando sea necesario.

**Límites:**
- No se desarrollará una red social.
- No habrá mensajería privada.
- No se implementará todavía la gestión del equipo médico de un Camporee.
- No se implementará un sistema avanzado de respuesta a emergencias de eventos.

**Pendiente de diseño y especificación:**
- Matriz detallada de acceso a información médica.
- Campos exactos de la ficha de emergencia.
- Procedimientos de denuncia e incidentes.
- Estados y niveles de gravedad de los casos.
- Procedimientos de suspensión y recuperación.
- Tratamiento de suplantaciones.

### Área 06 — Privacidad y gestión de datos personales

**Objetivo:** permitir que los usuarios ejerzan sus derechos y que la plataforma gestione sus datos de forma responsable.

**Usuarios principales:**
- Usuario de Camporee.
- Administrador de Camporee.

**Alcance funcional:**
- Solicitud de eliminación de cuenta y datos desde la aplicación.
- Solicitud de eliminación mediante un canal oficial de correo electrónico.
- Verificación de las solicitudes.
- Comunicación del estado y resultado.
- Gestión de eliminación de datos aplicables.
- Conservación de información únicamente cuando exista una razón u obligación válida.
- Protección de datos personales durante el ciclo de vida de la cuenta.

**Condiciones:**

La eliminación de una cuenta debe considerar sus relaciones con clubes, historial y registros administrativos, respetando las obligaciones de conservación que correspondan.

**Límites:**
- No se definirá todavía un sistema avanzado de portabilidad de datos.
- No se inventarán periodos de retención sin una revisión legal y de privacidad.
- No se eliminarán automáticamente registros que deban conservarse por una obligación legítima.

**Pendiente de diseño y especificación:**
- Flujo de solicitud y verificación.
- Tratamiento de cuentas con membresías activas.
- Datos que pueden eliminarse, anonimizarse o conservarse.
- Plazos y comunicación al usuario.
- Procedimiento operativo para solicitudes por correo.

**Nota de organización:** esta área podrá integrarse posteriormente con el área 05 si durante la especificación se comprueba que no necesita una especificación independiente. Se mantiene separada en este mapa para dar visibilidad propia a la privacidad y gestión de datos.

## 4. Capacidades transversales

Las siguientes capacidades afectan a varias áreas y no deben definirse de forma aislada en cada especificación.

### 4.1 Identidad y cuentas

La cuenta representa la identidad de acceso del usuario.

No debe confundirse con:
- Su membresía en un club.
- Su unidad.
- Sus responsabilidades.
- Su autoridad organizativa.

### 4.2 Roles y permisos

Los permisos deben definirse de forma coherente y centralizada.

Cada área debe especificar qué acciones necesitan sus usuarios, pero las reglas generales de autorización deben mantenerse consistentes.

### 4.3 Protección de menores

La privacidad y seguridad de menores debe aplicarse a todas las áreas.

No debe existir una funcionalidad que permita descubrir, localizar o consultar información de menores sin una relación y autorización legítimas.

### 4.4 Estados y trazabilidad

Los procesos deben utilizar estados comprensibles y verificables.

Las operaciones administrativas importantes deben conservar trazabilidad mínima suficiente para conocer qué ocurrió y quién tenía autoridad para realizarlo.

### 4.5 Accesibilidad y claridad

La interfaz debe ser comprensible para adolescentes, jóvenes y adultos responsables.

La navegación y la presentación de información deben favorecer la comprensión antes que la acumulación de opciones.

### 4.6 Contenido y derechos de uso

Los recursos deben contar con una procedencia y condiciones de uso compatibles con su publicación en Camporee.

### 4.7 Preparación para evolución futura

Aunque el funcionamiento offline no forma parte del MVP, las decisiones de producto y arquitectura no deben impedir innecesariamente su incorporación.

La consulta offline de contenidos, programa y recursos esenciales de Camporees será una prioridad de versiones posteriores.

## 5. Funcionalidades explícitamente fuera del MVP

Las siguientes capacidades no forman parte del alcance inicial:

1. Actividades individuales asignadas por consejeros.
2. Actividades de unidad asignadas por consejeros.
3. Red social completa.
4. Mensajería privada.
5. Gamificación avanzada.
6. Validación formal de evidencias y requisitos de especialidades.
7. Puntuación avanzada de Camporees.
8. Inspecciones y evaluación de campamentos.
9. Gestión del equipo médico de un Camporee.
10. Bluetooth.
11. Sincronización offline completa.
12. Automatización avanzada de verificación de autoridades.
13. Funciones avanzadas de administración editorial o aprendizaje.

Que una capacidad esté fuera del MVP no significa que esté descartada para siempre.

Las funcionalidades futuras deben evaluarse según el propósito del producto, su valor para los usuarios, la seguridad y los costes de mantenimiento.

## 6. Relación y dependencias entre áreas

Las áreas tienen dependencias funcionales.

Una primera aproximación es la siguiente:

| Área | Dependencias principales |
|---|---|
| 01. Primera experiencia y descubrimiento | Identidad, cuentas, información pública de clubes |
| 02. Clubes y organización | Identidad, roles, autoridad y membresías |
| 03. Perfil y progreso | Identidad, membresía y modelo de clases y especialidades |
| 04. Recursos | Catálogo de contenidos y permisos de consulta |
| 05. Cuidado y seguridad | Identidad, relaciones de club y unidad, roles y permisos |
| 06. Privacidad y datos | Identidad, cuentas, membresías y registros relacionados |

Estas dependencias son conceptuales. La arquitectura técnica y las dependencias de implementación se definirán posteriormente.

## 7. Orden recomendado de trabajo

El orden de trabajo debe priorizar la experiencia del usuario y reducir el riesgo de construir funcionalidades sin comprender su propósito.

### Etapa 1 — Mapa del producto

- Revisar y aprobar este documento.
- Confirmar las áreas funcionales.
- Identificar actores y términos compartidos.
- Identificar dependencias y decisiones pendientes.

### Etapa 2 — Diseño de la experiencia inicial

Diseñar la experiencia completa de los dos grandes recorridos:

**Recorrido A: Conquistador que ya pertenece a un club**
- Descubre Camporee.
- Crea o utiliza su cuenta.
- Identifica su club.
- Consulta su relación con el club.
- Accede a su espacio personal y progreso.

**Recorrido B: Persona que descubre el movimiento**
- Conoce Camporee.
- Descubre qué son los Conquistadores.
- Explora contenidos introductorios.
- Descubre clubes.
- Conoce cómo puede participar.
- Puede iniciar una solicitud de ingreso cuando corresponda.

Ambos recorridos deben formar parte de una experiencia coherente.

### Etapa 3 — UX y arquitectura de información

- Definir navegación.
- Definir jerarquía de información.
- Identificar pantallas y estados.
- Diseñar recorridos principales.
- Identificar situaciones vacías, errores y estados pendientes.

### Etapa 4 — Diseño visual de la UI

- Definir dirección visual.
- Diseñar wireframes.
- Diseñar prototipos.
- Definir componentes visuales iniciales.
- Establecer criterios de accesibilidad y consistencia.

### Etapa 5 — Especificaciones funcionales

Crear especificaciones independientes por área o conjunto coherente de funcionalidades.

Cada especificación debe incluir:
- Objetivos y problemas de usuario.
- Actores.
- Requisitos funcionales.
- Reglas de negocio.
- Estados y flujos.
- Criterios de aceptación.
- Requisitos de seguridad y privacidad.
- Dependencias.
- Decisiones pendientes.

Las especificaciones deben ser coherentes entre sí y con la Constitución.

### Etapa 6 — Arquitectura y preparación de implementación

Una vez que las funcionalidades iniciales estén suficientemente definidas:

- Elaborar el plan técnico.
- Definir arquitectura.
- Identificar entidades y relaciones de datos.
- Definir interfaces e integraciones.
- Preparar tareas implementables.
- Establecer pruebas y criterios de calidad.

### Etapa 7 — Implementación incremental

Desarrollar el producto por incrementos pequeños, verificables y funcionales.

Cada incremento debe aportar valor identificable y cumplir sus criterios de aceptación.

## 8. Estrategia de especificaciones

No se debe crear una especificación independiente por cada pantalla o componente visual.

Las especificaciones deben representar capacidades funcionales coherentes.

La división inicial propuesta es:

| Identificador | Especificación | Área |
|---|---|---|
| CAMP-01 | Primera experiencia, cuenta y descubrimiento | 01 |
| CAMP-02 | Clubes, membresías y organización | 02 |
| CAMP-03 | Perfil y progreso del Conquistador | 03 |
| CAMP-04 | Recursos espirituales y educativos | 04 |
| CAMP-05 | Cuidado, seguridad y protección | 05 |
| CAMP-06 | Privacidad y gestión de datos personales | 06 |

Esta división es provisional.

Las áreas 05 y 06 podrán fusionarse si su alcance final no justifica mantener dos especificaciones.

Las capacidades transversales deben documentarse de forma compartida para evitar contradicciones entre especificaciones.

## 9. Clasificación de decisiones

Las decisiones del proyecto deben clasificarse como:

- **Acordado:** decisión aceptada y que debe respetarse.
- **Provisional:** propuesta de organización o alcance que puede cambiar.
- **Hipótesis por validar:** supuesto que necesita evidencia o prueba.
- **Pendiente:** decisión que todavía no se ha tomado.

No se deben convertir hipótesis o propuestas provisionales en requisitos definitivos sin aprobación.

## 10. Decisiones acordadas

A la fecha de este documento, se consideran acordadas las siguientes:

1. Camporee acompañará al Conquistador durante todo el año.
2. El Conquistador es el usuario prioritario.
3. La plataforma también debe servir a personas que todavía no pertenecen a un club.
4. La primera plataforma será Android.
5. React Native es la tecnología objetivo.
6. La cuenta será independiente de la membresía.
7. La aprobación de membresía estará limitada a directores autorizados.
8. La verificación inicial de directores y pastores será manual.
9. El director autorizado será responsable de obtener el consentimiento parental firmado mediante el procedimiento manual de inscripción del club.
10. Los cargos tendrán vigencias configurables y fechas de revisión.
11. Los logros declarados, reconocidos y verificados se distinguirán.
12. La información médica y de emergencia tendrá protección reforzada.
13. Los miembros de la unidad y responsables autorizados podrán consultar la información de emergencia pertinente cuando la necesiten para cuidar al Conquistador.
14. El MVP incluirá mecanismos sencillos de denuncias, incidentes y protección de cuentas.
15. La eliminación de cuenta y datos podrá solicitarse desde la aplicación y por correo electrónico.
16. Las actividades individuales y de unidad asignadas por consejeros quedan fuera del MVP.
17. El funcionamiento offline completo queda fuera del MVP.
18. La arquitectura deberá evitar bloquear innecesariamente futuras capacidades offline.
19. No se desarrollará una red social ni mensajería privada en el MVP.

## 11. Decisiones pendientes

Los siguientes temas requieren definición durante el diseño y las especificaciones:

### Experiencia y navegación
- Estructura de navegación principal.
- Organización de las secciones.
- Diseño de la pantalla principal.
- Diferencias entre experiencia de miembro y visitante.
- Información y acciones prioritarias.

### Registro y cuentas
- Campos de registro.
- Reglas de edad.
- Tratamiento de cuentas de menores.
- Recuperación y verificación de identidad.
- Datos mínimos necesarios para crear una cuenta.

### Clubes y organización
- Información pública y privada de un club.
- Estados completos de membresía.
- Flujo de cambio de club.
- Matriz detallada de roles y permisos.
- Atribuciones exactas de autoridades.
- Procedimientos de baja.

### Perfil y progreso
- Campos del perfil.
- Modelo de clases y especialidades.
- Presentación del progreso.
- Tratamiento de logros anteriores.
- Permisos de consulta y modificación.

### Recursos
- Catálogo inicial.
- Categorías.
- Fuentes y responsables de publicación.
- Derechos de uso.
- Frecuencia de actualización.

### Cuidado y seguridad
- Campos de la ficha de emergencia.
- Matriz de acceso a información médica.
- Procedimiento de denuncias.
- Estados y gravedad de incidentes.
- Procedimientos de suspensión y recuperación.

### Privacidad
- Datos eliminables, anonimizables y conservables.
- Procedimiento de eliminación.
- Plazos de atención.
- Reglas de retención y obligaciones aplicables.

### Validación del producto
- Criterios para considerar exitoso el MVP.
- Indicadores de adopción.
- Validación con Conquistadores, familias y directores.
- Pruebas de usabilidad y seguridad.

## 12. Relación con otros documentos

Este documento depende de la Constitución ratificada de Camporee.

Las especificaciones funcionales deberán desarrollar sus áreas sin contradecir los principios establecidos.

Los documentos de UX/UI deberán representar las experiencias y recorridos definidos.

Los documentos técnicos deberán explicar cómo se implementarán las capacidades acordadas.

La fuente de verdad del proyecto será la documentación versionada en el repositorio, no el historial de conversaciones con herramientas de IA.

## 13. Gobierno y cambios

Este documento podrá modificarse durante la definición del producto.

Cada cambio importante deberá:
- Identificar la decisión modificada.
- Explicar el motivo.
- Indicar si afecta el alcance del MVP.
- Identificar las especificaciones o documentos afectados.
- Distinguir si se trata de una decisión acordada, provisional, una hipótesis o un pendiente.

Ninguna propuesta provisional debe considerarse requisito definitivo sin aprobación.

La Constitución ratificada prevalece sobre este documento cuando exista un conflicto.

---

**Versión:** 0.1.0  
**Estado:** Borrador para revisión  
**Última modificación:** 2026-11-07