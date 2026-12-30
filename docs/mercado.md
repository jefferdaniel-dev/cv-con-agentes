# Mapa de habilidades del mercado

[← Volver al README](../README.md)

Con las habilidades que pide cada oferta, agrupé las ofertas en **5 perfiles de cargo** con machine learning no supervisado y marqué qué tengo y qué me falta para cada uno. La conclusión: el perfil que más aparece es el de AI Engineer de LLM en producción, y lo que me separa de él es RAG, frameworks de agentes, despliegue y observabilidad.

## Los datos

| Dato | Valor |
|---|---|
| Ofertas analizadas por Peón | 375, del 20 nov al 27 dic de 2026 |
| Ofertas con su lista de habilidades legible y al menos 3 habilidades | 252 |
| Habilidades distintas que aparecen en 8 ofertas o más | 66 |
| Habilidades por oferta, en promedio | 9,7 |

Las habilidades las extrajo Peón de cada oferta con nombres unificados (por ejemplo, LangChain, LangGraph y CrewAI cuentan como "Frameworks de agentes"). Las ofertas salen de mis búsquedas, así que el mapa describe el mercado al que apunto (IA y QA en Colombia y LatAm), no todo el mercado.

## Cómo se hizo

1. Una matriz de 252 ofertas × 66 habilidades, con 1 si la oferta pide la habilidad y 0 si no.
2. Cada fila normalizada para que una oferta larga no pese más que una corta.
3. K-means con k de 3 a 7. El índice de silueta salió parecido en todos (entre 0,10 y 0,12), así que elegí k = 5, el que daba perfiles más fáciles de explicar.
4. Para cada perfil, el % de sus ofertas que pide cada habilidad y el *lift* (cuántas veces más la pide ese perfil que el promedio).

Una silueta de 0,12 es baja: los perfiles se solapan, porque casi todas las ofertas de IA piden Python y APIs. Los grupos sirven para orientarse, no como categorías exactas.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial','xyChart':{'plotColorPalette':'#bb9af7'}}}}%%
xychart-beta horizontal
    title "Ofertas por perfil"
    x-axis ["AI Engineer de LLM", "Automatización e integración", "IA aplicada e implementación", "ML y datos", "QA y pruebas"]
    y-axis "Ofertas" 0 --> 90
    bar [80, 58, 53, 41, 20]
```

## Los 5 perfiles y qué me falta

✅ lo tengo · 🟡 parcial · ❌ me falta (según mi inventario de capacidades)

### 1. AI Engineer de LLM en producción (80 ofertas)

| Habilidad | % de las ofertas | Yo |
|---|---|---|
| RAG | 79 % | ❌ |
| Frameworks de agentes | 69 % | ❌ |
| Despliegue de IA en producción | 68 % | ❌ |
| Evaluación y pruebas de sistemas de IA | 68 % | 🟡 |
| Python avanzado | 68 % | 🟡 |
| Observabilidad y monitoreo | 64 % | ❌ |
| Prompt engineering y uso de LLMs | 61 % | 🟡 |
| APIs REST y webhooks | 61 % | 🟡 |

### 2. Automatización e integración (58 ofertas)

| Habilidad | % de las ofertas | Yo |
|---|---|---|
| APIs REST y webhooks | 59 % | 🟡 |
| Automatización de procesos y workflows | 45 % | ✅ |
| IDEs agénticos y desarrollo asistido por IA | 41 % | ✅ |
| Sistemas multiagente | 38 % | ✅ |
| Python avanzado | 36 % | 🟡 |

### 3. IA aplicada e implementación (53 ofertas)

Aquí caen muchos cargos de Forward Deployed Engineer, especialistas de implementación y automatización con IA.

| Habilidad | % de las ofertas | Yo |
|---|---|---|
| Prompt engineering y uso de LLMs | 100 % | 🟡 |
| APIs REST y webhooks | 66 % | 🟡 |
| Python avanzado | 42 % | 🟡 |
| Automatización de procesos y workflows | 40 % | ✅ |

### 4. ML y datos (41 ofertas)

| Habilidad | % de las ofertas | Yo |
|---|---|---|
| Python avanzado | 83 % | 🟡 |
| Nube | 80 % | 🟡 |
| Machine learning clásico y métricas | 80 % | ❌ |
| Despliegue de IA en producción | 63 % | ❌ |
| MLOps | 44 % | ❌ |
| Docker | 37 % | ❌ |

### 5. QA y pruebas (20 ofertas)

| Habilidad | % de las ofertas | Yo |
|---|---|---|
| Automatización de pruebas E2E | 85 % | ✅ |
| CI/CD | 80 % | ✅ |
| Pruebas de APIs | 70 % | ✅ |
| Pruebas funcionales y diseño de pruebas | 60 % | ✅ |
| Jira y gestión de pruebas | 55 % | 🟡 |
| SQL y NoSQL | 55 % | ✅ |
| Evaluación y pruebas de sistemas de IA | 50 % | 🟡 |
| Pruebas de performance | 45 % | ❌ |

## Habilidades que van juntas

Los pares que más se piden juntos (índice de Jaccard: ofertas que piden las dos, entre ofertas que piden alguna):

| Par | Ofertas con las dos | Jaccard |
|---|---|---|
| APIs REST + Python avanzado | 80 | 0,44 |
| APIs REST + Prompt engineering | 76 | 0,43 |
| Bases vectoriales + Embeddings | 22 | 0,43 |
| RAG + Frameworks de agentes | 48 | 0,42 |
| RAG + Python avanzado | 66 | 0,42 |
| RAG + Observabilidad | 51 | 0,41 |
| Despliegue en producción + Observabilidad | 52 | 0,41 |

## Qué saco de esto

- Hoy encajo de lleno en **QA y pruebas** y en buena parte de **Automatización e integración**.
- Para **IA aplicada e implementación** me falta poco: subir prompt engineering y APIs de básico a medio con un proyecto.
- Para **AI Engineer de LLM**, RAG aparece junto con frameworks de agentes, despliegue y observabilidad. Un solo proyecto que junte las cuatro, como el evaluador de ofertas con RAG desplegado como API, cierra la mayor parte de la distancia.
