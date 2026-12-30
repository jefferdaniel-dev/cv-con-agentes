# Arquitectura: el equipo de agentes

[← Volver al README](../README.md)

El sistema es un equipo de 8 agentes sobre Claude Code con tema de ajedrez: las **piezas** hacen el trabajo y tres **campeones del mundo** lo supervisan. Cada agente tiene un solo rol, el modelo justo para ese rol y los permisos mínimos que necesita.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart TB
    F{👑 Fischer<br>orquesta y revisa}
    subgraph Piezas [Las piezas hacen el trabajo]
        AL[♗ Alfil<br>califica]
        CA[♘ Caballo<br>adapta el CV]
        TO[♖ Torre<br>verifica]
        DA[♕ Dama<br>sueldos]
        PE[♙ Peón<br>brechas]
    end
    subgraph Campeones [Los campeones evalúan]
        CB[⚖️ Capablanca<br>notas por agente]
        KA[🧾 Karpov<br>auditoría]
    end
    F --> AL & CA & TO & DA & PE
    F --> CB & KA
```

## Quién hace qué

| Agente | Rol | Modelo | Permisos |
|:---:|---|:---:|---|
| 👑 Fischer | Es la sesión principal. Reparte el trabajo y **desconfía**: contrasta lo que reportan las piezas con el diff y el PDF | El de la sesión | Todo, pero no edita el CV |
| ♗ Alfil | Parte la oferta en requisitos atómicos, los compara con mi inventario de capacidades y calcula el % de ajuste | Sonnet | Solo lectura |
| ♘ Caballo | Crea la carpeta de la oferta, adapta el CV en LaTeX y compila el PDF | Sonnet | Solo la carpeta de esa oferta |
| ♖ Torre | Verifica línea por línea que el CV adaptado no invente ni reformule hechos | Sonnet | Solo lectura |
| ♕ Dama | Investiga rangos de sueldo en Colombia | Haiku | Solo su archivo de sueldos |
| ♙ Peón | Con cada oferta actualiza la memoria de brechas hacia AI Engineer | Haiku | Solo su archivo de brechas |
| ⚖️ Capablanca | Califica a los agentes contra un banco de pruebas y registra los errores | Opus | Solo el registro de errores |
| 🧾 Karpov | Audita postulaciones ya enviadas con su propia rúbrica, sin ver el puntaje de Alfil | Opus | Solo su informe |

## Decisiones de diseño

- **Mínimo privilegio:** el que verifica no puede editar, el que adapta nunca toca el CV original y el que busca sueldos no ve datos personales.
- **Fischer es la sesión, no un subagente:** en Claude Code un subagente no puede lanzar a otros, así que el orquestador tiene que ser la sesión principal.
- **El modelo justo:** Haiku para lo mecánico, Sonnet para analizar y Opus para evaluar. Así baja el costo sin bajar la calidad donde importa.
- **Humano en el circuito:** ningún agente postula ni responde correos. La postulación asistida prepara todo y espera mi sí, oferta por oferta.
- **Una sola fuente de verdad:** el CV general es la única fuente de los hechos; ningún CV adaptado puede decir algo que no esté ahí.
- **Registro único:** cada oferta es una fila con un ID único, y solo un script puede escribir el registro, para que no se dupliquen ni se rompan las columnas.

## Herramientas que usa

| Herramienta | Para qué |
|---|---|
| Claude Code | Agentes, comandos y hooks |
| Gmail por MCP | Leer las alertas de ofertas (solo leer y marcar como leído) |
| Navegador | Revisar LinkedIn y los portales con mi sesión |
| Python | Registro, chequeos automáticos, evals, cifras y el mapa de habilidades |
| LaTeX en WSL | Compilar el PDF de cada CV |
