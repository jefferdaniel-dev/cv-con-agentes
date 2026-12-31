<div align="center">

<img src="docs/readme/portada.svg" alt="CV con Agentes: vitrina de mi equipo de IA que busca empleo conmigo" width="100%">

<p><b>Un equipo de agentes de IA que revisa ofertas de empleo, califica mi ajuste y adapta mi hoja de vida sin inventar nada.</b><br>Esta es la vitrina de un sistema privado que uso a diario: aquí está cómo funciona, cómo evalúo a los agentes y lo que lleva hasta hoy, sin el código.</p>

<p>
<img src="https://img.shields.io/badge/Claude_Code-BB9AF7?style=flat-square&logo=anthropic&logoColor=1A1B26" alt="Claude Code">
<img src="https://img.shields.io/badge/Python-7AA2F7?style=flat-square&logo=python&logoColor=1A1B26" alt="Python">
<img src="https://img.shields.io/badge/LaTeX-7AA2F7?style=flat-square&logo=latex&logoColor=1A1B26" alt="LaTeX">
<img src="https://img.shields.io/badge/scikit--learn-E0AF68?style=flat-square&logo=scikitlearn&logoColor=1A1B26" alt="scikit-learn">
<img src="https://img.shields.io/badge/Gmail_MCP-7DCFFF?style=flat-square&logo=gmail&logoColor=1A1B26" alt="Gmail MCP">
<img src="https://img.shields.io/badge/WSL-7DCFFF?style=flat-square&logo=linux&logoColor=1A1B26" alt="WSL">
</p>

<a href="https://jefferdaniel-dev.github.io/cv-con-agentes/tablero/">📊 Ver el tablero</a> · <a href="#-así-se-ve">🎬 Así se ve</a> · <a href="#-el-problema">🎯 El problema</a> · <a href="#-qué-hace">✨ Qué hace</a> · <a href="#️-cómo-funciona">⚙️ Cómo funciona</a> · <a href="#-pruebas">🧪 Pruebas</a> · <a href="#-retos-con-la-ia">🤖 Retos con la IA</a> · <a href="#-pendientes">✅ Pendientes</a> · <a href="#-documentación">📚 Documentación</a>

</div>

## 🎬 Así se ve

<img src="docs/readme/demo.gif" alt="Simulación en tres partes: revisar ofertas, salud de los agentes y evaluación con notas por agente; al final, las cifras reales" width="100%">

<sub>Las tres primeras pantallas son una simulación con datos ficticios que sigue el orden real de <code>/revisar-ofertas</code>, <code>salud.py</code> y <code>/evals</code>. La última muestra las cifras reales al 30 de diciembre de 2026.</sub>

## 🎯 El problema

| Antes | Después |
|---|---|
| Leía decenas de ofertas al día y decidía a ojo cuáles valían la pena | Cada oferta se califica con una rúbrica fija y la misma oferta da el mismo puntaje |
| Ajustaba la hoja de vida a mano, con el riesgo de exagerar | Un agente la adapta y otro verifica línea por línea que no se inventó nada |
| No sabía qué aprender para pasar de QA a AI Engineer | Una memoria de brechas convierte las ofertas en un Top 10 de qué estudiar |

### Por qué es una vitrina

El sistema real vive en un repositorio privado, porque tiene mi hoja de vida, las ofertas reales y el registro de cada postulación. Aquí muestro el diseño, la forma de evaluar a los agentes y las cifras reales. Las instrucciones de los agentes, los scripts y la rúbrica completa se quedan en el privado. Los ejemplos de [`ejemplos/`](ejemplos/oferta-ficticia.md) son inventados.

## ✨ Qué hace

<table>
  <tr>
    <td width="50%">📨 <b>Lee ofertas</b><br>Del correo, de LinkedIn y de 7 portales, por tandas y sin repetir las que ya vio.</td>
    <td width="50%">🎯 <b>Califica mi ajuste</b><br>Parte la oferta en requisitos y calcula el % con una rúbrica fija.</td>
  </tr>
  <tr>
    <td>📄 <b>Adapta el CV en LaTeX</b><br>Un CV por vacante: cambia el orden y el énfasis, nunca los hechos.</td>
    <td>🔍 <b>Verifica los hechos</b><br>Un chequeo automático y un agente verificador antes de dar el PDF por listo.</td>
  </tr>
  <tr>
    <td>📊 <b>Aprende del mercado</b><br>Registra qué habilidades pide cada oferta y las agrupa en perfiles de cargo con machine learning.</td>
    <td>🧾 <b>Se evalúa a sí mismo</b><br>Pruebas con errores inyectados, notas por agente, un auditor independiente y un registro de errores.</td>
  </tr>
</table>

## ⚙️ Cómo funciona

Fischer es la sesión principal de Claude Code: reparte el trabajo y no acepta lo que entregan las piezas sin revisarlo. La decisión de postular siempre es mía.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'},'flowchart':{'curve':'step'}}}%%
flowchart LR
    A[📨 Oferta<br>correo, LinkedIn o portal] -->|una pegada| C1["/oferta"]
    A -->|las nuevas del día| C2["/revisar-ofertas"]
    C1 & C2 --> F{👑 Fischer}
    F --> AL[♗ Alfil<br>% de ajuste]
    AL -->|siempre| PE[♙ Peón<br>brechas<br>⚙ Top 10 de brechas]
    AL -->|ajuste alto| CA[♘ Caballo<br>CV adaptado<br>⚙ chequeo del CV]
    AL -->|ajuste alto| DA[♕ Dama<br>sueldo]
    AL -->|zona dudosa| Q[🙋 Me pregunta]
    AL -->|bajo| X[⛔ Se descarta]
    CA --> TO[♖ Torre<br>verificación<br>⚙ chequeo del CV]
    TO -->|falla| CA
    TO -->|pasa| R[📄 PDF listo]
    R --> C3["/postular<br>yo decido y envío"]
    C3 --> REG[(🗂️ Registro de ofertas)]
    F -.->|al cerrar| SAL[🩺 Salud de los agentes]
    REG -.->|cada cierto número de envíos| C4["/auditar"]
    C4 --> KA[🧾 Karpov<br>auditoría]
    KA -.->|lo que encuentra| C5["/evals<br>casos congelados"]
    REG -.->|solo totales, con mi sí| T[🌐 Tablero]
```

| Agente | Rol | Modelo | Permisos |
|:---:|---|:---:|---|
| 👑 Fischer | Orquesta y desconfía: revisa el diff y el PDF antes de aceptar | El de la sesión | Todo, pero no edita el CV |
| ♗ Alfil | Calcula el % de ajuste con la rúbrica | Sonnet | Solo lectura |
| ♘ Caballo | Adapta el CV de cada oferta y compila el PDF | Sonnet | Solo la carpeta de la oferta |
| ♖ Torre | Verifica que no se inventó ni se cambió ningún hecho | Sonnet | Solo lectura |
| ♕ Dama | Investiga sueldos solo con cargo, ciudad y nivel | Haiku | Solo su archivo de sueldos |
| ♙ Peón | Lleva la memoria de brechas hacia AI Engineer | Haiku | Solo su archivo de brechas |
| ⚖️ Capablanca | Califica a los agentes de 1 a 10 | Opus | Solo el registro de errores |
| 🧾 Karpov | Audita postulaciones enviadas sin ver el puntaje de Alfil | Opus | Solo su informe |

Más detalle en [docs/arquitectura.md](docs/arquitectura.md).

## 📁 Estructura

```
cv-con-agentes/
├── README.md              # esta vitrina
├── docs/
│   ├── arquitectura.md    # roles, modelos, permisos y por qué Fischer es la sesión principal
│   ├── como-se-evaluan.md # el ciclo de calidad de los agentes
│   ├── estadisticas.md    # cifras reales con fecha de corte y gráficos
│   ├── mercado.md         # mapa de habilidades: perfiles de cargo con machine learning
│   ├── como-se-armo.md    # línea de tiempo
│   ├── retos-con-ia.md    # mi rol y los retos
│   ├── tablero/           # tablero interactivo con filtros (una sola página, sin librerías)
│   └── readme/            # portada y GIF de la simulación
└── ejemplos/              # un caso inventado de punta a punta
```

## 🧪 Pruebas

La mitad del sistema no hace CV: mide a los agentes que los hacen.

- **Banco de pruebas:** 5 ofertas con rango de puntaje esperado y 3 casos para el verificador, uno con 3 errores inyectados a propósito.
- **Nota por agente:** de 1 a 10; un dato inventado o un falso "pasa" limita la nota a 5.
- **Evals del CV:** 7 casos congelados que miden verdad, adaptación real y que dos perfiles opuestos no se parezcan.
- **Auditor independiente:** otro modelo y otra rúbrica, sin ver el puntaje de Alfil.
- **Reglas de mejora:** todo error se anota; si un error sale dos veces, cambiar el agente es obligatorio, y después se corre la regresión.

| Batería | Alfil | Torre | Variación máx. entre corridas |
|:---:|:---:|:---:|:---:|
| v1 | 3,9 | 5,0 | 7 puntos |
| v2 | 4,9 | 7,8 | 11,8 puntos |
| v3 | 6,1 | 7,9 | 3,5 puntos |
| v4 | 7,3 | 5,0* | 4,3 puntos |

<sub>* Torre detectó todos los errores inyectados, pero afirmó como verificado un hecho falso y la regla la dejó en 5. Prefiero una métrica estricta a una bonita.</sub>

### Lo que lleva hasta hoy

Al 30 de diciembre de 2026: **3.189 ofertas revisadas**, 496 calificadas por Alfil, **83 CV adaptados** y **107 errores de los agentes registrados con su corrección**. El detalle, con gráficos, está en [docs/estadisticas.md](docs/estadisticas.md) y en el [tablero interactivo](https://jefferdaniel-dev.github.io/cv-con-agentes/tablero/), con filtros por plataforma y por perfil y el ciclo completo en [docs/como-se-evaluan.md](docs/como-se-evaluan.md).

## 🤖 Retos con la IA

Diseñé el sistema y dirigí a la IA: definí los roles, las reglas, los permisos y las pruebas, y le di las indicaciones de cada agente. La IA escribió los archivos con esas indicaciones y yo revisé cada resultado.

| Reto | Mi aporte |
|---|---|
| Caballo reformuló un hecho y le cambió el alcance | Puse una regla dura: se reordenan frases, nunca se reescribe un hecho |
| El verificador dio por verificado un cambio al revés | Exigí citar la línea literal de ambos archivos, y que Fischer revise el diff y el PDF |
| La misma oferta daba 54 % y 61 % en dos corridas | Pedí una rúbrica con reglas fijas y medir la variación entre corridas como métrica propia |

**[Leer los 8 retos y cómo los resolví →](docs/retos-con-ia.md)**

## ✅ Pendientes

- [x] Equipo de agentes con roles, permisos mínimos y un orquestador que verifica
- [x] Banco de pruebas con errores inyectados y cuatro baterías medidas
- [x] Registro único de ofertas, postulación asistida y auditor independiente
- [x] Mapa de habilidades del mercado con machine learning
- [ ] Guardar la primera corrida completa de los evals del CV
- [x] Primeras auditorías de postulaciones reales con Karpov
- [ ] GIF del flujo con una oferta inventada
- [ ] Evaluador de ofertas con RAG, desplegado como API

## 📚 Documentación

| Archivo | Qué tiene |
|---|---|
| [docs/arquitectura.md](docs/arquitectura.md) | Los 8 agentes, sus modelos y permisos, y las decisiones de diseño |
| [docs/como-se-evaluan.md](docs/como-se-evaluan.md) | El ciclo de calidad: pruebas, notas, evals, auditor y reglas de mejora |
| [docs/estadisticas.md](docs/estadisticas.md) | Ofertas por semana, embudo, errores por agente y notas por batería |
| [docs/tablero/](https://jefferdaniel-dev.github.io/cv-con-agentes/tablero/) | Tablero interactivo (se abre en GitHub Pages): ofertas, embudo, perfiles, brechas y calidad de los agentes, con filtros |
| [docs/mercado.md](docs/mercado.md) | Perfiles de cargo encontrados con machine learning y qué me falta para cada uno |
| [docs/como-se-armo.md](docs/como-se-armo.md) | Línea de tiempo del sistema |
| [docs/retos-con-ia.md](docs/retos-con-ia.md) | Mi rol y los 8 retos de construir con agentes |
| [ejemplos/](ejemplos/oferta-ficticia.md) | Una oferta inventada, su calificación y el cambio del CV |
