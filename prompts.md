# Prompts para Desarrollo de Aplicación de Trivia

Aquí te proporciono prompts estructurados para cada fase del proyecto:

## FASE 1: ANÁLISIS

Necesito ayuda para analizar los requisitos de una aplicación de trivia.
Por favor, genera:

1. ANÁLISIS DE REQUISITOS FUNCIONALES:

   - Lista detallada de todas las funcionalidades requeridas
   - Flujo de usuario paso a paso (desde inicio hasta finalización del juego)
   - Casos de uso principales y secundarios
   - Reglas de negocio (cómo se calcula puntuación, qué pasa cuando el tiempo se agota, etc.)

2. ANÁLISIS DE REQUISITOS TÉCNICOS:

   - Estructura de datos necesaria para las preguntas y respuestas
   - Lógica de aleatorización de preguntas
   - Mecánica del temporizador y sus interacciones
   - Sistema de puntuación y sus reglas

3. ESPECIFICACIONES DE COMPORTAMIENTO:

   - ¿Qué sucede cuando se selecciona una respuesta correcta?
   - ¿Qué sucede cuando se selecciona una respuesta incorrecta?
   - ¿Qué sucede cuando el tiempo se agota?
   - ¿Cómo se transiciona entre preguntas?
   - ¿Qué se muestra al finalizar el juego?

4. RECOMENDACIONES:
   - Mejores prácticas para la estructura de datos
   - Sugerencias de experiencia de usuario (UX)
   - Consideraciones de accesibilidad

Quiero un banco de al menos 10-15 preguntas de trivia variadas con 4 opciones
de respuesta cada una para comenzar a probar la aplicación.

## FASE 1: Documentacion

Necesito crear diagramas C4 completos para una aplicación de trivia interactiva
usando la sintaxis de PlantUML. La aplicación es una SPA (Single Page Application)
desarrollada completamente en el frontend con HTML, CSS y JavaScript vanilla,
sin backend.

CONTEXTO DE LA APLICACIÓN:

- Aplicación web de trivia interactiva
- Frontend único (HTML + CSS + JavaScript)
- Almacenamiento local con localStorage
- Sin backend ni APIs externas
- Funcionalidades: preguntas aleatorias, temporizador, puntuación, feedback visual

Por favor, genera los siguientes diagramas C4 en sintaxis PlantUML:

═══════════════════════════════════════════════════════════
📍 NIVEL 1: DIAGRAMA DE CONTEXTO (C1)
═══════════════════════════════════════════════════════════
Genera un diagrama que muestre:

- El sistema "Aplicación de Trivia" como elemento central
- El actor principal: Usuario/Jugador
- Relaciones y flujos de información entre usuario y sistema
- Descripción breve de qué hace el sistema
- Si interactúa con sistemas externos (en este caso, ninguno)

Usa la sintaxis:
@startuml C1_Context
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

[Genera el diagrama aquí]

@enduml

═══════════════════════════════════════════════════════════
📦 NIVEL 2: DIAGRAMA DE CONTENEDORES (C2)
═══════════════════════════════════════════════════════════
Genera un diagrama que muestre:

- Desglose del sistema en contenedores principales:
  - Aplicación Web (SPA)
  - Navegador Web (runtime)
  - LocalStorage (persistencia)
- Tecnologías usadas en cada contenedor
- Relaciones y flujos de datos entre contenedores
- Responsabilidades de cada contenedor

Usa la sintaxis:
@startuml C2_Container
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

[Genera el diagrama aquí]

@enduml

═══════════════════════════════════════════════════════════
🧩 NIVEL 3: DIAGRAMA DE COMPONENTES (C3)
═══════════════════════════════════════════════════════════
Genera un diagrama que muestre los componentes dentro de la SPA:

COMPONENTES A INCLUIR:

1. Controlador de Juego (Game Controller)

   - Gestiona el flujo del juego
   - Controla el estado global

2. Gestor de Preguntas (Question Manager)

   - Carga y aleatoriza preguntas
   - Valida respuestas

3. Componente de Temporizador (Timer Component)

   - Cuenta regresiva por pregunta
   - Emite eventos al expirar

4. Gestor de Puntuación (Score Manager)

   - Calcula y actualiza puntos
   - Gestiona estadísticas

5. Controlador de UI (UI Controller)

   - Renderiza pantallas
   - Maneja interacciones del usuario
   - Aplica feedback visual

6. Gestor de Almacenamiento (Storage Manager)
   - Guarda/recupera datos de localStorage
   - Gestiona persistencia

Muestra las relaciones, dependencias y flujos de datos entre componentes.

Usa la sintaxis:
@startuml C3_Component
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

[Genera el diagrama aquí]

@enduml

═══════════════════════════════════════════════════════════
📋 INFORMACIÓN ADICIONAL PARA LOS DIAGRAMAS
═══════════════════════════════════════════════════════════
FLUJOS PRINCIPALES:

1. Inicio del juego → Carga preguntas → Aleatorización
2. Mostrar pregunta → Iniciar temporizador → Esperar respuesta
3. Usuario responde → Validar → Actualizar puntuación → Feedback visual
4. Timeout → Marcar incorrecta → Mostrar respuesta correcta → Siguiente
5. Fin del juego → Calcular resultados → Mostrar pantalla final
6. Reiniciar → Limpiar estado → Volver a inicio

TECNOLOGÍAS:

- HTML5 (estructura)
- CSS3 (estilos y animaciones)
- JavaScript ES6+ (lógica)
- LocalStorage API (persistencia)
- DOM API (manipulación de UI)

PATRONES DE DISEÑO:

- Module Pattern (organización del código)
- Event-Driven Architecture (para interacciones)
- MVC simplificado (separación de responsabilidades)

Por favor, genera los tres diagramas C4 completos en sintaxis PlantUML,
listos para copiar y visualizar. Incluye:

- Títulos descriptivos
- Relaciones claramente etiquetadas
- Tecnologías especificadas
- Descripciones breves en cada elemento
- Colores diferenciados para facilitar lectura

## FASE 2: DISEÑO

Basándome en el análisis previo, necesito diseñar la interfaz de la aplicación
de trivia. Por favor, proporciona:

1. ARQUITECTURA DE COMPONENTES:

   - Identificar todos los componentes visuales necesarios (pantalla de inicio,
     área de pregunta, opciones, temporizador, puntuación, pantalla final, etc.)
   - Jerarquía de elementos HTML necesarios
   - Estados de la aplicación y cómo se reflejan visualmente

2. DISEÑO DE INTERFAZ (UI):

   - Layout responsivo para móvil (320px-768px) y escritorio (768px+)
   - Esquema de colores moderno y atractivo
   - Tipografía clara y legible
   - Sistema de feedback visual (colores para correcto/incorrecto)
   - Animaciones y transiciones sugeridas
   - Diseño del temporizador visual

3. WIREFRAMES/MOCKUP TEXTUAL:

   - Descripción detallada de cada pantalla:
     - Pantalla de inicio/bienvenida
     - Pantalla de juego (pregunta activa)
     - Pantalla de resultados/finalización
   - Disposición de elementos en cada pantalla
   - Comportamiento responsive

4. PALETA DE DISEÑO:

   - Colores principales, secundarios y de acento
   - Estados: normal, hover, active, disabled
   - Indicadores de correcto (verde), incorrecto (rojo), neutral

5. ESPECIFICACIONES DE ESTILO:
   - Tamaños de fuente para diferentes elementos
   - Espaciados y márgenes
   - Bordes y sombras
   - Efectos visuales para feedback

## FASE 3: DESARROLLO

Necesito desarrollar una aplicación de trivia completa en un ÚNICO archivo HTML.
Requisitos específicos:

FUNCIONALIDADES OBLIGATORIAS:
✅ Banco de preguntas con al menos 10 preguntas variadas
✅ Aleatorización de preguntas (sin repetir)
✅ 4 opciones de respuesta por pregunta
✅ Temporizador de [especificar: 15-30] segundos por pregunta
✅ Feedback visual inmediato al seleccionar respuesta
✅ Mostrar respuesta correcta si el usuario falla
✅ Sistema de puntuación automático
✅ Pantalla final con resultados y opción de reiniciar
✅ Diseño 100% responsivo (móvil y escritorio)

CARACTERÍSTICAS TÉCNICAS:

- Todo en un solo archivo .html (HTML + CSS inline en <style> + JavaScript inline en <script>)
- Sin dependencias externas (sin CDN, sin librerías)
- JavaScript vanilla puro
- CSS moderno (Flexbox/Grid)
- Funcional al abrir directamente en navegador

ESPECIFICACIONES DE COMPORTAMIENTO:

1. Al seleccionar una respuesta:

   - Deshabilitar todas las opciones
   - Resaltar respuesta seleccionada (verde si correcta, roja si incorrecta)
   - Si es incorrecta, también resaltar la correcta en verde
   - Detener el temporizador
   - Actualizar puntuación
   - Mostrar botón "Siguiente pregunta"

2. Si el tiempo se agota:

   - Contar como respuesta incorrecta
   - Resaltar la respuesta correcta
   - Continuar automáticamente a la siguiente pregunta tras 2 segundos

3. Pantalla final:
   - Mostrar puntuación total
   - Mostrar porcentaje de aciertos
   - Mensaje motivacional según rendimiento
   - Botón para reiniciar el juego

DISEÑO:

- Moderno y limpio
- Colores vibrantes pero profesionales
- Animaciones suaves para transiciones
- Indicador visual del temporizador (barra de progreso o cuenta regresiva)
- Fuentes legibles y atractivas
- Sombras y efectos sutiles para profundidad

Por favor, genera el código completo listo para usar.

## fase 4: TESTING Y DEPLOYMENT

Necesito un plan de pruebas sencillo para una aplicación web de trivia.

═══════════════════════════════════════════════════════════
📱 INFORMACIÓN DE LA APLICACIÓN
═══════════════════════════════════════════════════════════

- Aplicación de trivia en HTML, CSS y JavaScript
- Muestra preguntas de forma aleatoria con 4 opciones
- Tiene temporizador de 20 segundos por pregunta
- Calcula puntuación automáticamente
- Muestra si la respuesta es correcta o incorrecta
- Guarda datos en localStorage
- Permite reiniciar el juego

═══════════════════════════════════════════════════════════
📋 PARTE 1: PLAN DE PRUEBAS GENERAL
═══════════════════════════════════════════════════════════

Genera un plan que incluya:

1. TIPOS DE PRUEBAS A REALIZAR:
   - Pruebas funcionales (que todo funcione correctamente)
   - Pruebas de interfaz (que se vea bien)
   - Pruebas de rendimiento (que sea rápida)
   - Pruebas en diferentes navegadores y dispositivos
   - Pruebas de seguridad básica (validaciones)
