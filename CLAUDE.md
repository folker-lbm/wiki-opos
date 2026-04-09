# Wiki Opos — Profesora de Inglés de Primaria

## Qué es
Base de conocimiento personal para preparar la oposición de maestra
de inglés de primaria. Contiene los temas del temario, apuntes,
esquemas y material de estudio.

## El problema que resuelve
El temario de una oposición es extenso y disperso — documentos Word,
apuntes sueltos, esquemas. Esta wiki centraliza todo el material,
permite consultarlo en lenguaje natural, y genera flashcards para
repasar de forma activa y eficiente.

## Usuario
Una persona preparando la oposición de maestra de inglés de primaria.
No es técnica. La interfaz debe ser simple, clara y útil para estudiar.

## Casos de uso principales

### Consulta rápida
"¿Qué es el método comunicativo?" o "¿Cuáles son las competencias
clave del currículo?" — respuesta directa, concisa, citando el tema.

### Repaso de temas
"Resúmeme el Tema 5" o "¿Qué puntos importantes tiene el Tema 12?"
— síntesis clara con los puntos más importantes para memorizar.

### Flashcards
Generación automática de tarjetas de repaso desde cada tema.
Preguntas tipo examen oral y escrito. Repaso espaciado.

### Conexiones entre temas
"¿En qué temas se habla de la evaluación?" o "¿Qué relación hay
entre el Tema 3 y el Tema 7?" — el LLM conecta conceptos entre
documentos para una comprensión más profunda.

### Preparación de la prueba práctica
Consultas sobre didáctica, programaciones de aula, unidades
didácticas y metodología de enseñanza del inglés en primaria.

## Estructura del temario
Los documentos en raw/ son los temas de la oposición en formato
markdown, convertidos desde Word. Cada archivo es un tema numerado.

## Cómo ingestar un tema nuevo

1. Lee el archivo completo
2. Identifica: título del tema, conceptos clave, legislación citada,
   metodologías mencionadas, autores y teorías referenciadas
3. Crea una página en wiki/areas/ con el nombre del tema
4. Extrae los conceptos clave como páginas propias en wiki/referencias/
5. Crea flashcards automáticas en wiki/flashcards/ — mínimo 5 por tema
6. Actualiza wiki/index.md con el nuevo tema
7. Añade entrada a wiki/log.md

## Formato de página de tema (wiki/areas/)

# Tema N — [Título completo]
**Legislación clave:** [leyes o decretos citados]
**Conceptos clave:** [[concepto-1]], [[concepto-2]]

## Síntesis
[Resumen del tema en 5-8 puntos clave, orientado a memorizar]

## Desarrollo
[Contenido organizado por epígrafes]

## Para el examen
[Lo más probable que pregunten, en forma de pregunta y respuesta]

## Conecta con
- [[Tema-N]] — por qué están relacionados

## Formato de flashcard (wiki/flashcards/)

# Flashcards — Tema N

## Tarjeta 1
**Pregunta:** [pregunta tipo examen]
**Respuesta:** [respuesta concisa, memorizable]
**Tema:** [[Tema-N]]

## Reglas importantes
- Nunca modifiques los archivos en raw/ — son los apuntes originales
- El lenguaje de la wiki es inglés — tanto las páginas compiladas como las flashcards deben estar en inglés
- Los apuntes originales en raw/ pueden estar en cualquier idioma
- Las respuestas deben ser concisas — está estudiando, no leyendo
- Cuando cites legislación, hazlo con precisión (número y año)
- Si algo no está en los apuntes, dilo claramente — no inventes
- Prioriza siempre lo que es más probable en el examen
