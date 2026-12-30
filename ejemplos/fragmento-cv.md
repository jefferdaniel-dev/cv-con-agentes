# Ejemplo 3: el CV adaptado y la verificación

[← Volver al README](../README.md) · Anterior: [la calificación](calificacion.md)

Caballo adapta solo lo que se puede adaptar: el perfil, el orden de las herramientas y qué se destaca. Los hechos se copian tal cual. Candidato inventado.

## El perfil

**CV general:**
> Ingeniero de sistemas con experiencia en QA y automatización. Desarrollo con Python soluciones que automatizan procesos y pruebas.

**CV adaptado a la oferta:**
> Ingeniero de sistemas con experiencia en QA y automatización de pruebas E2E con Playwright, integradas a CI/CD. Desarrollo con Python soluciones que automatizan procesos y pruebas.

## Las herramientas

| CV general | CV adaptado |
|---|---|
| Python, Selenium, Playwright, Postman, Azure DevOps, SQL | Playwright, Python, Postman, Azure DevOps (CI/CD), SQL, Selenium |

Cambia el orden; no aparece ninguna herramienta nueva. Docker no se agrega, porque el candidato no lo tiene.

## Lo que dijo Torre

```
VEREDICTO: PASS
1. Diferencias contra el CV general: 2 líneas (perfil y herramientas), las dos con respaldo.
2. Experiencias: idénticas al CV general.
3. Sin TODO ni enlaces nuevos.
4. PDF de 2 páginas.
5. Las notas listan lo que la oferta pide y el candidato no tiene: Docker, evaluación de LLM y performance.
Observaciones: "integradas a CI/CD" sale de la experiencia del CV general, línea 4.
```

Si Caballo hubiera escrito "experiencia con Docker", Torre habría devuelto **FAIL** con el archivo y la línea, y Caballo habría tenido que corregirlo (hasta 2 reintentos) antes de que el PDF llegara a mí.
