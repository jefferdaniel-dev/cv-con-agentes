# Retos con la IA: cómo construí el equipo de agentes

[← Volver al README](../README.md)

Esta página cuenta mi aporte en los retos reales que aparecieron al construir el sistema. Todo está registrado en el repositorio privado: el registro de errores, las reglas fechadas de cada agente y el historial de comparaciones.

## Mi rol

Diseñé el sistema y dirigí a la IA. Yo daba la idea y las indicaciones de cada agente, la IA escribía los archivos siguiendo esas indicaciones y yo revisaba cada resultado.

- **Arquitectura:** dividí el problema en roles con una sola responsabilidad, permisos mínimos y un orquestador que verifica en vez de ejecutar.
- **Evaluación:** traje mi experiencia en QA a los agentes: banco de pruebas, errores inyectados, rangos esperados y una nota que no se puede inflar.
- **Reglas:** cada cambio en un agente sale de un error anotado y queda fechado.
- **Humano en el circuito:** nada se postula ni se envía sin mi sí, oferta por oferta.

## Cómo trabajé con la IA

Cada agente es un archivo de especificación versionado en Git. Cuando un agente fallaba, el error se anotaba con su gravedad; yo decidía la corrección, la IA la escribía en el agente y una nueva batería de pruebas confirmaba si mejoró.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
    A[Yo defino la regla] --> B[La IA la escribe<br>en el agente]
    B --> C{{¿Pasa la batería<br>de pruebas?}}
    C -->|sí| D[Queda fechada<br>en el registro]
    C -->|no| A
```

## Los retos

Primero los retos donde mi aporte fue decisivo.

### 1. Alucinación con buena intención

- **El reto:** Caballo convirtió "automaticé las pruebas de los portales" en "automatizando los portales". Suena parecido, pero cambia el alcance. También escribió "experiencia en Big Data" cuando solo eran certificaciones.
- **Qué hizo la IA:** reformuló hechos para que el CV encajara mejor con la oferta.
- **Mi aporte:** puse una regla dura: se reordenan frases, nunca se reescribe un hecho. Y pedí que Torre tratara cualquier reformulación como falla, no como observación.
- **Qué quedó:** el chequeo automático y Torre rechazan cualquier línea que no exista en el CV general.

### 2. El verificador también se equivoca

- **El reto:** Torre invirtió la dirección de un cambio ("se quitó" cuando se añadió) y lo presentó como verificado.
- **Qué hizo la IA:** afirmó algo falso con seguridad.
- **Mi aporte:** exigí que, para afirmar un cambio, cite la línea literal de los dos archivos, y que Fischer no confíe en un "pasa" sin ver el diff y el PDF.
- **Qué quedó:** un dato falso presentado como verificado limita la nota del agente a 5.

### 3. Puntajes que no se repiten

- **El reto:** la misma oferta daba 54 % y 61 % en dos corridas, y la recomendación cambiaba.
- **Qué hizo la IA:** partía los requisitos de forma distinta cada vez.
- **Mi aporte:** pedí una rúbrica con reglas fijas para partir los requisitos y mapeos fijos al inventario, y medir la variación entre corridas como métrica propia.
- **Qué quedó:** la variación máxima bajó de 11,8 a 3,5 puntos.

### 4. Calibración circular

- **El reto:** al ajustar los rangos esperados con las salidas del propio agente, la mejora de v4 parecía mayor de lo que era.
- **Qué hizo la IA:** los rangos se recalibraron con los resultados del propio agente.
- **Mi aporte:** lo documenté y separé la mejora real (consistencia) de la aparente (rangos).
- **Qué quedó:** los valores esperados se fijan antes de correr.

### 5. Un orquestador que no podía orquestar

- **El reto:** la primera idea era que el orquestador fuera un subagente más, pero en Claude Code un subagente no puede lanzar a otros.
- **Qué hizo la IA:** el primer diseño ponía al orquestador como un subagente más.
- **Mi aporte:** decidí que Fischer fuera el agente de la sesión principal, con sus reglas en un archivo versionado como las de cada pieza.
- **Qué quedó:** cualquier sesión abierta en el repositorio arranca como Fischer.

### 6. Ventana de contexto

- **El reto:** los correos de LinkedIn y las páginas de ofertas agotaban el contexto del orquestador.
- **Qué hizo la IA:** leía todo dentro de la sesión principal.
- **Mi aporte:** pedí repartir por tandas de 10.
- **Qué quedó:** subagentes baratos leen y devuelven tablas compactas, y el orquestador solo trabaja con el resumen.

### 7. Costo y velocidad

- **El reto:** usar el modelo grande para todo era lento y caro.
- **Qué hizo la IA:** todas las tareas corrían con el mismo modelo.
- **Mi aporte:** asigné un modelo por rol.
- **Qué quedó:** Haiku para lo mecánico, Sonnet para analizar y Opus para evaluar.

### 8. Seguridad y privacidad

- **El reto:** un agente con acceso a Gmail y a la web podría responder correos o filtrar datos.
- **Qué hizo la IA:** trabajaba con acceso a Gmail y a la web.
- **Mi aporte:** dejé reglas que no se rompen: en Gmail solo se lee y se marca como leído; las búsquedas de sueldo llevan solo cargo, ciudad y nivel; los documentos personales no se suben.
- **Qué quedó:** esta vitrina también se revisa con un chequeo de datos sensibles antes de subir.

## Reglas que dejé

- **Nunca inventar un hecho:** el CV general es la única fuente.
- **Todo error se anota:** con gravedad, quién lo detectó y la corrección.
- **Un error que sale dos veces obliga a cambiar el agente.**
- **Ningún agente cambia sin regresión:** se vuelve a correr el banco de pruebas.
- **Nada se envía sin mi sí.**

## Qué haría distinto

- Fijaría los rangos esperados del banco de pruebas desde el primer día, antes de correr al agente.
- Guardaría desde el comienzo cada corrida de los evals, para tener la serie completa.
