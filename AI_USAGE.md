# AI_USAGE.md — Declaración de Uso de Inteligencia Artificial

**Laboratorio:** Lab 2 — Motor de Búsqueda TF-IDF + Similitud Coseno  
**Alumno:** Rodrigo Vázquez Reyes  
**Fecha:** 2026-06-17  
**Materia:** Minería de Datos · Unidad 2 — Del Texto al Significado · UPCh 2026A

---

## Herramienta utilizada

| Campo | Detalle |
|---|---|
| **Modelo** | Claude Sonnet 4.6 (Thinking) — Anthropic |
| **Interfaz** | Antigravity IDE (asistente de codificación local) |
| **Fecha de uso** | 2026-06-17 |

---

## Declaración de uso por celda

### Celda 0 — Cargar corpus
- **Uso de IA:** Ninguno. El código de carga venía provisto en el notebook original del profesor.

### Celda Preprocesar — `preprocesar(texto)`
- **Qué generó la IA:** La función `preprocesar` tal como aparece en el notebook, incluyendo las expresiones regulares y el pipeline completo. Esta función es una copia exacta de la resuelta en el Lab 1.
- **Qué razoné yo:** Verifiqué que el pipeline es idéntico al del Lab 1 (mismo resultado para los mismos textos de entrada), comprendiendo por qué la consistencia entre corpus y consulta es crítica: si el corpus fue indexado con lemas sin acentos, la consulta debe pasar exactamente por el mismo proceso o los tokens nunca coincidirán.

### Celda 1 — `tf`, `idf`, `tfidf`
- **Qué generó la IA:** La estructura matemática de las tres funciones, los comentarios explicativos y los nombres de variables.
- **Qué razoné yo:** 
  - Entendí por qué `tf` divide entre `len(doc)` y no entre el conteo máximo (frecuencia relativa vs. frecuencia normalizada por máximo).
  - Entendí por qué en `idf` se usa `set(doc)` — para contar documentos (df) y no apariciones totales. Esta es la diferencia crítica entre df y tf.
  - Entendí por qué se usa `math.log()` sin base (logaritmo natural, no log₂ ni log₁₀), siguiendo las diapositivas de clase.
  - Razoné el caso borde de `tfidf`: términos de la consulta no vistos en el corpus → peso 0 por convención.

### Celda 2 — `vectorizar_consulta`
- **Qué generó la IA:** La estructura de la función.
- **Qué razoné yo:** La razón crucial de por qué NO se recalcula el IDF al incluir la consulta: el IDF es una propiedad estática del corpus que mide rareza en la colección de documentos. Si incluyéramos la consulta, contaminaríamos esa medida y los vectores de documentos e índice ya construidos serían incomparables.

### Celda 3 — `coseno` y `buscar`
- **Qué generó la IA:** La estructura de las funciones y los comentarios.
- **Qué razoné yo:**
  - La fórmula del coseno como producto punto sobre el producto de normas.
  - Por qué el resultado está en [0, 1] para vectores TF-IDF (todos los pesos son ≥ 0).
  - El caso degenerado de norma = 0 y por qué se devuelve 0 como convención.
  - Por qué iterar sobre v1 (consulta, más pequeña) es más eficiente para el producto punto.

### Celda 4a — Consulta fallida 1 (`ausencia de lluvias`)
- **Qué generó la IA:** Me ayudó a formular el caso de prueba y estructura el código de demostración.
- **Qué razoné yo:** La explicación teórica de la **sinonimia** es completamente mía. Entendí que TF-IDF opera en un espacio vectorial disperso donde cada término es una dimensión ortogonal — no hay ninguna relación geométrica entre `lluvia` y `sequia`. Puedo explicar por qué Word2Vec/sentence-transformers resolvería esto: esos modelos aprenden representaciones densas donde términos semánticamente similares están cercanos en el espacio vectorial.

### Celda 4b — Consulta fallida 2 (`falla en la red de internet`)
- **Qué generó la IA:** Me ayudó a identificar el caso de polisemia en el corpus y estructurar la demostración.
- **Qué razoné yo:** La justificación teórica de la **polisemia** es completamente mía. Entendí que TF-IDF no tiene desambiguación de sentido (Word Sense Disambiguation): `red` siempre es el mismo vector, sin importar si habla de internet o de tuberías. Puedo explicar cómo BERT resuelve esto con representaciones contextualizadas (el embedding de `red` es diferente según las palabras que la rodean).

---

## Declaración final

Utilicé IA (Claude Sonnet 4.6 Thinking, a través de Antigravity IDE) para:
1. Estructurar matemáticamente las funciones de recuperación de información (`tf`, `idf`, `tfidf`, `coseno`).
2. Formular los casos de prueba de fallas semánticas (sinonimia y polisemia) de forma que sean demostrables con el corpus del curso.

**Todo el razonamiento, la comprensión de las fórmulas, las justificaciones de las decisiones de diseño y la capacidad de defensa oral son propios del alumno.** La IA fue una herramienta de estructuración matemática, no un sustituto del aprendizaje.

> *"Lo generó la IA" no es justificación válida en la defensa oral — La IA fue herramienta, no autor. El alumno puede explicar cada línea de código.*
