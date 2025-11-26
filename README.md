# Aplicación de Trivia

Aplicación interactiva de preguntas y respuestas con temporizador y sistema de puntuación.

## 📋 Contenido del Proyecto

### Documentación
- **REQUISITOS.md**: Análisis completo de requisitos funcionales y técnicos
- **questions.json**: Banco de 15 preguntas de trivia variadas

### Estructura de Archivos

```
trivia/
├── REQUISITOS.md      # Análisis detallado de requisitos
├── questions.json     # Banco de preguntas (15 preguntas)
└── README.md         # Este archivo
```

## 📚 Banco de Preguntas

El archivo `questions.json` contiene 15 preguntas de trivia con las siguientes características:

- **Categorías**: Geografía, Historia, Ciencia, Literatura, Deportes, Arte, Naturaleza
- **Dificultades**: Fácil, Medio, Difícil
- **Formato**: Cada pregunta tiene 4 opciones de respuesta, una correcta
- **Extras**: Incluye explicaciones para cada respuesta correcta

### Ejemplo de Estructura

```json
{
  "id": "q001",
  "question": "¿Cuál es la capital de Francia?",
  "options": [
    {"text": "Londres", "isCorrect": false},
    {"text": "París", "isCorrect": true},
    {"text": "Madrid", "isCorrect": false},
    {"text": "Roma", "isCorrect": false}
  ],
  "category": "Geografía",
  "difficulty": "easy",
  "explanation": "París es la capital y ciudad más poblada de Francia."
}
```

## 🎯 Funcionalidades Principales (Según REQUISITOS.md)

1. Sistema de preguntas aleatorias sin repetición
2. Temporizador por pregunta (30 segundos)
3. Sistema de puntuación con bonificaciones por velocidad
4. Feedback visual inmediato
5. Pantalla de resultados al finalizar

## 🚀 Próximos Pasos

1. Implementar la interfaz de usuario (HTML/CSS)
2. Desarrollar la lógica del juego (JavaScript)
3. Integrar el sistema de temporizador
4. Implementar el sistema de puntuación
5. Agregar animaciones y transiciones

## 📖 Referencias

Consulta `REQUISITOS.md` para:
- Análisis completo de requisitos funcionales
- Especificaciones técnicas detalladas
- Comportamiento esperado del sistema
- Recomendaciones de UX y accesibilidad

---

**Nota**: Este es un proyecto en desarrollo. El análisis de requisitos está completo y listo para implementación.

