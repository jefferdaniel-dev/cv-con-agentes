# Cómo se evalúan los agentes

[← Volver al README](../README.md)

Un agente que funciona una vez no basta: tiene que funcionar igual la próxima vez, y tengo que poder demostrarlo. Por eso cada resultado pasa por varias capas de control, cada versión de los agentes se mide con las mismas pruebas y cada error queda registrado con su corrección.

## El ciclo de calidad

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
    A[El agente entrega<br>CV, puntaje o brechas] --> B[Se revisa<br>chequeo, Torre y Fischer]
    B -->|si falla| C[Se anota el error<br>con su gravedad]
    C -->|2 veces: obligatorio| D[Cambio fechado<br>en el agente]
    D --> E[Regresión<br>banco de pruebas y evals]
    E --> G[Capablanca califica<br>nota de 1 a 10]
    G -->|siguiente versión| A
```

Ningún agente cambia sin un error anotado, y el cambio solo se acepta si la regresión y la nota lo confirman.

## Los mecanismos

| Mecanismo | Qué hace | Lo que muestra hoy |
|---|---|---|
| Banco de pruebas | 5 ofertas con un rango de puntaje esperado para Alfil y 3 casos para Torre, uno con 3 errores inyectados a propósito | 5 baterías corridas (v1 a v4 completas y una v5 corta) |
| Nota por agente | Capablanca califica de 1 a 10 con criterios ponderados; un dato inventado o un falso "pasa" limitan la nota a 5 | Alfil subió de 3,9 a 7,3; Torre llegó a 7,9 y bajó a 5,0 por afirmar un hecho falso |
| Consistencia | La misma oferta se califica dos veces y no puede variar más de 8 puntos | La variación máxima bajó de 11,8 a 3,5 puntos, y en v4 la recomendación fue la misma en 5 de 5 ofertas |
| Evals del CV | 7 casos congelados, uno ficticio de Forward Deployed Engineer: nada inventado, al menos 80 % de lo pedido arriba del CV, perfiles opuestos que no se parezcan y decisión correcta | Línea base medida; un caso quedó bajo el umbral (75 %) |
| Chequeo automático | En segundos: diferencias contra el CV original, experiencias que no se tocan, frases prohibidas, enlaces nuevos y páginas del PDF | Corre antes de Torre en cada CV |
| Cobertura arriba | Cuánto de lo que pide la oferta, y el CV puede respaldar, aparece en titular, perfil, herramientas y competencias | Misma medida y umbral que los evals |
| Verificación en dos niveles | Torre separa un hecho cambiado de un simple matiz y cita la línea literal de los dos archivos; Fischer no acepta un "pasa" sin ver el diff y el PDF | Nació de errores reales de Torre |
| Auditor independiente | Karpov audita postulaciones enviadas con otro modelo y otra rúbrica, sin ver el puntaje de Alfil; si su ajuste difiere más de 15 puntos, se anota como error | Listo; todavía sin auditorías reales |
| Registro de errores | Cada error con su agente, gravedad, quién lo detectó, la corrección y si reapareció | 107 errores: 9 graves, 53 medios y 45 leves |
| Reglas de mejora | Todo error se anota; un agente solo cambia con la corrección fechada; un error que sale 2 veces obliga a cambiar; después se corre la regresión; revisión cada 5 ofertas y cada mes | Escritas y aplicadas |
| Pruebas A/B | La versión estable y la nueva corren las mismas ofertas y se comparan tiempo y calidad | 3 comparaciones; en una tanda de 4 ofertas la espera bajó de unos 9 minutos a menos de 3, con la misma calidad de CV |
| Alertas de salud | Hooks registran cuándo empieza y termina cada agente; un script avisa si uno tarda el doble, no termina o falla más de lo normal | Corre al cerrar cada tanda |
| Métricas honestas | Documenté que los rangos de v4 se calibraron con salidas del propio agente; desde entonces los valores esperados se fijan antes de correr | En las métricas y en los retos |

## Las notas por batería

| Batería | Alfil | Torre | Qué cambió |
|:---:|:---:|:---:|---|
| v1 | 3,9 | 5,0 | Línea base: 4 de 5 puntajes fuera de rango y Torre dio por buenos hechos cambiados |
| v2 | 4,9 | 7,8 | Rúbrica e inventario de capacidades como única fuente del nivel |
| v3 | 6,1 | 7,9 | Reglas para partir los requisitos: la variación entre corridas bajó de 11,8 a 3,5 puntos |
| v4 | 7,3 | 5,0* | Peso para los requisitos centrales; misma recomendación en 5 de 5 ofertas |
| v5 (corta) | 6,0 | — | Solo 2 ofertas; no se compara con v4 |

<sub>* Torre detectó todos los errores inyectados, pero afirmó como verificado un hecho falso y la regla la limitó a 5.</sub>

## Lo que falta medir

- La primera corrida completa de los evals del CV, guardada para compararla con las siguientes.
- Las primeras auditorías de Karpov sobre postulaciones reales.
