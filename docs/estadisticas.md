# Estadísticas

[← Volver al README](../README.md)

Cifras reales del sistema privado, con corte al **29 de diciembre de 2026**. Salen solo como totales: ningún nombre de empresa, enlace ni dato personal. Se recalculan desde el registro de ofertas y el registro de errores en cada actualización de esta vitrina.

## Lo que lleva hasta hoy

| Cifra | Valor |
|---|---|
| Ofertas revisadas | 2.999 |
| Calificadas por Alfil con la rúbrica | 477 |
| CV adaptados, uno por oferta | 81 |
| Postulaciones | 82 |
| Entrevistas | 3 |
| Errores de los agentes registrados con su corrección | 94 |
| Ofertas analizadas para la memoria de brechas | 375 |

## Ofertas revisadas por semana

El sistema empezó a revisar ofertas en volumen la primera semana de diciembre, cuando se sumaron la búsqueda diaria de LinkedIn y el barrido de los portales.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial','xyChart':{'plotColorPalette':'#7aa2f7'}}}}%%
xychart-beta
    title "Ofertas revisadas por semana (semana que empieza)"
    x-axis ["16 nov", "23 nov", "30 nov", "7 dic", "14 dic", "21 dic"]
    y-axis "Ofertas" 0 --> 1300
    bar [9, 6, 186, 1235, 920, 642]
```

<sub>La semana del 28 de diciembre va en curso (1 oferta al corte) y no se muestra.</sub>

## De la oferta a la entrevista

Casi todas las ofertas se descartan sin gastar una calificación completa: por inglés obligatorio, modalidad, ciudad o porque están fuera de perfil.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial','xyChart':{'plotColorPalette':'#bb9af7'}}}}%%
xychart-beta
    title "Embudo de ofertas"
    x-axis ["Revisadas", "Calificadas", "Postulaciones", "Entrevistas"]
    y-axis "Ofertas" 0 --> 3000
    bar [2999, 477, 82, 3]
```

| Paso | Ofertas | Del paso anterior |
|---|---|---|
| Revisadas | 2.999 | — |
| Calificadas por Alfil | 477 | 16 % |
| Postulaciones | 82 | 17 % |
| Entrevistas | 3 | 4 % |

<sub>El embudo es aproximado: algunas postulaciones entraron por portales que solo envían el perfil, sin pasar por la calificación completa.</sub>

## Errores de los agentes

Cada error queda en el registro con su gravedad: **grave** si llegó a mí o al PDF entregado, **media** si lo atrapó Torre o Fischer antes de entregar y **leve** si es de estilo.

```mermaid
%%{init: {'theme':'base','themeVariables':{'pie1':'#f7768e','pie2':'#e0af68','pie3':'#9ece6a','pieTextColor':'#1a1b26','pieSectionTextColor':'#1a1b26','pieTitleTextColor':'#c0caf5','pieLegendTextColor':'#c0caf5','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
pie title 94 errores por gravedad
    "Graves" : 7
    "Medios" : 46
    "Leves" : 41
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial','xyChart':{'plotColorPalette':'#7dcfff'}}}}%%
xychart-beta horizontal
    title "Errores por pieza"
    x-axis ["Alfil y su rúbrica", "Caballo", "Fischer", "Agentes de apoyo", "Torre", "Peón", "Herramientas"]
    y-axis "Errores" 0 --> 30
    bar [25, 21, 18, 11, 8, 7, 4]
```

<sub>Agrupados por la pieza que nombra cada registro. "Agentes de apoyo" son subagentes generales que leen correos y páginas; "Herramientas" son los scripts y hooks.</sub>

## Notas de los agentes por batería

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial','xyChart':{'plotColorPalette':'#7aa2f7, #f7768e'}}}}%%
xychart-beta
    title "Nota de 1 a 10 (azul: Alfil · rojo: Torre)"
    x-axis ["v1", "v2", "v3", "v4"]
    y-axis "Nota" 0 --> 10
    line [3.9, 4.9, 6.1, 7.3]
    line [5.0, 7.8, 7.9, 5.0]
```

La caída de Torre en v4 no es un retroceso del verificador: detectó todos los errores inyectados, pero afirmó como verificado un hecho falso, y la regla limita la nota a 5 en ese caso. El detalle está en [como-se-evaluan.md](como-se-evaluan.md).

## Variación del puntaje entre corridas

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial','xyChart':{'plotColorPalette':'#9ece6a'}}}}%%
xychart-beta
    title "Diferencia máxima entre dos corridas de la misma oferta (puntos)"
    x-axis ["v1", "v2", "v3", "v4"]
    y-axis "Puntos" 0 --> 12
    bar [7, 11.8, 3.5, 4.3]
```

El límite aceptado es 8 puntos. Desde v3 todas las ofertas del banco quedan por debajo.
