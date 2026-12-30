# Cómo se armó

[← Volver al README](../README.md)

El sistema creció en seis semanas, siempre a partir de un problema real: cada pieza nueva respondió a un error o a un cuello de botella que apareció usándolo.

| Fecha | Hito | Qué lo motivó |
|---|---|---|
| 17 nov 2026 | Primeras ofertas en el registro | Llevar la cuenta de qué ofertas ya había visto |
| 20 nov | Memoria de brechas hacia AI Engineer | Saber qué aprender según lo que piden las ofertas |
| 21 nov | Equipo de agentes con tema de ajedrez, banco de pruebas y baterías v1 y v2 | Un solo agente hacía todo y se equivocaba sin que nadie lo notara |
| 22 nov | Rúbrica fija de Alfil, notas de 1 a 10 por agente y baterías v3 a v5 | La misma oferta daba puntajes distintos en dos corridas |
| 8 dic | El orquestador pasa a ser Fischer, la sesión principal | Un subagente no puede lanzar a otros subagentes |
| 12 dic | Top 10 de brechas calculado por script | Las cuentas a mano tenían errores |
| 14 dic | Evals del CV con 7 casos congelados y chequeo automático | Medir con números si un cambio en los agentes mejora o empeora los CV |
| 15 dic | Pruebas A/B entre versiones y alertas de salud de los agentes | Saber si la versión nueva era más rápida sin perder calidad |
| 18 dic | Registro único de ofertas, menú de Fischer, postulación asistida y auditor Karpov | El registro estaba repartido y no había quién revisara lo ya enviado |
| 29 dic | 2.999 ofertas revisadas y 94 errores registrados | Uso diario |
| 30 dic | Mapa de habilidades con machine learning y esta vitrina | Mostrar el sistema sin publicar el código |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
    A[Nov<br>registro y brechas] --> B[Nov<br>equipo de agentes<br>y pruebas]
    B --> C[Dic<br>Fischer como sesión]
    C --> D[Dic<br>evals y A/B]
    D --> E[Dic<br>registro único<br>y auditor]
    E --> F[Dic<br>mapa de habilidades<br>y vitrina]
```
