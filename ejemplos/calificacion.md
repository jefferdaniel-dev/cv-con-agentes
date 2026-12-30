# Ejemplo 2: la calificación de Alfil

[← Volver al README](../README.md) · Anterior: [la oferta](oferta-ficticia.md) · Siguiente: [el CV adaptado](fragmento-cv.md)

Así se ve lo que devuelve Alfil sobre la [oferta inventada](oferta-ficticia.md), para un candidato inventado. La rúbrica completa no se publica; aquí está la idea: cada requisito es una fila, se compara con el inventario de capacidades del candidato y pesa según sea central, obligatorio o deseable.

| # | Requisito | Tipo | Peso | Cobertura | Por qué |
|---|---|---|---|---|---|
| 1 | Playwright, nivel sólido | Central | 3 | Sí (1) | Uso laboral sostenido. Es central porque la oferta pide nivel sólido |
| 2 | Python | Obligatorio | 2 | Sí (1) | Nivel medio con evidencia laboral |
| 3 | Pruebas de APIs | Obligatorio | 2 | Sí (1) | Evidencia laboral |
| 4 | CI/CD | Obligatorio | 2 | Sí (1) | Azure DevOps, una de las opciones que da la oferta |
| 5 | Evaluación de LLM | Obligatorio | 2 | Parcial (0,5) | Experiencia en QA, pero sin proyecto de evaluación de LLM |
| 6 | Docker | Obligatorio | 2 | No (0) | Sin evidencia |
| 7 | Pruebas de performance | Deseable | 1 | No (0) | Sin evidencia |

**Puntaje** = suma de (peso × cobertura) / suma de pesos = (3 + 2 + 2 + 2 + 1 + 0 + 0) / (3 + 2 + 2 + 2 + 2 + 2 + 1) = 10 / 14 = **71 %**

**Filtros** (no entran al puntaje): 3 años de automatización, cumple · remoto Colombia, cumple · no pide inglés.

**Recomendación:** seguir. El ajuste supera el umbral, así que Fischer lanza a Caballo para adaptar el CV, a Dama para el sueldo y a Peón para anotar Docker y performance en la memoria de brechas.
