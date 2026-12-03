# Focus First Protocol

[English](../README.md) · Español · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md)

> Esta es una traducción. La versión en inglés es la normativa; si hay alguna diferencia, prevalece el texto en inglés.

Un protocolo abierto y versionado para las reuniones: **reúnete menos, reúnete por menos tiempo y
protege las horas en las que ocurre el trabajo real.**

> Versión 1.0.1 · Publicada · [Lee la especificación](SPEC.md) · [Versiones](https://github.com/matiaz/focus-first-protocol/releases)

## La idea

La mayoría de las jornadas laborales están cortadas en pedazos por las reuniones, y cada reunión
cuesta más que su duración. Está la hora anterior, cuando empezar cualquier cosa profunda parece
inútil. Está el tiempo posterior, dedicado a retomar lo que estabas haciendo. Y están los bloques
largos y tranquilos que interrumpe, que es donde se hace el trabajo difícil.

El Focus First Protocol hace que la concentración sea lo normal y las reuniones, la excepción.

**Cada persona empieza el día con un Bloque de la mañana sin interrupciones que dura hasta el
almuerzo.** Empieza a las 7:00 o a las 10:00, tú eliges, y tienes cuatro o cinco horas de trabajo
real antes de tu primer descanso. Las reuniones vienen después del almuerzo. Son breves, empiezan a
tiempo, tienen un propósito escrito y terminan con un resultado escrito. La mayoría de los temas
nunca necesitan una reunión, porque se resuelven primero por escrito.

## Las reglas

| # | Regla | Nivel |
|---|---|---|
| [R1](rules/R01-morning-block.md) | **Bloque de la mañana.** Sin reuniones antes del almuerzo. | DEBE |
| [R2](rules/R02-fifteen-minute-cap.md) | **Límite de quince minutos.** Las reuniones duran 15 minutos como máximo y terminan a tiempo. | DEBE |
| [R3](rules/R03-five-minute-rule.md) | **Regla de los cinco minutos.** Si alguien llega más de 5 minutos tarde, la reunión se cancela y continúa por escrito. No se reprograma. | DEBE |
| [R4](rules/R04-async-first.md) | **Primero por escrito.** Todo tema empieza por escrito. Solo hay reunión si tres intercambios escritos no bastan. | DEBE |
| [R5](rules/R05-no-brief-no-meeting.md) | **Sin resumen previo no hay reunión.** La invitación indica la decisión y enlaza un resumen previo de una página. | DEBE |
| [R6](rules/R06-five-attendees.md) | **Cinco asistentes como máximo.** Un responsable de la decisión, y ningún asistente opcional. | DEBE |
| [R7](rules/R07-no-same-day-booking.md) | **Sin reservas para el mismo día.** Las llamadas improvisadas requieren consentimiento por escrito. | DEBE |
| [R8](rules/R08-afternoon-window.md) | **Ventana de la tarde.** Las reuniones se agrupan en espacios de 20 minutos: 15 minutos de reunión más 5 minutos de descanso. | DEBERÍA |
| [R9](rules/R09-meeting-free-day.md) | **Día sin reuniones.** Al menos un día completo por semana. | DEBERÍA |
| [R10](rules/R10-status-is-written.md) | **El estado se comunica por escrito.** Sin reuniones de estado y sin reuniones diarias (stand-ups). | DEBE |
| [R11](rules/R11-cameras-off.md) | **Cámaras apagadas por defecto.** Encendidas solo cuando se necesitan o se quieren. | DEBE |
| [R12](rules/R12-right-to-decline-and-leave.md) | **Derecho a rechazar y a retirarse.** Basta con nombrar la regla. | DEBE |
| [R13](rules/R13-outcome-record.md) | **Acta de resultados.** Un resultado escrito y breve en un plazo de 2 horas, o la reunión nunca ocurrió. | DEBE |
| [R14](rules/R14-recurring-meetings-expire.md) | **Las reuniones recurrentes caducan** a los 30 días, salvo que se renueven. | DEBE |
| [R15](rules/R15-extended-session.md) | **Sesión extendida.** Hasta 60 minutos, como máximo una vez por semana por persona. | PUEDE |
| [R16](rules/R16-emergency-override.md) | **Excepción por emergencia.** Solo para caídas del servicio y seguridad de las personas, y siempre registrada. | PUEDE |

Cada regla enlaza a su fundamento: por qué funciona, qué dice la investigación, sus beneficios, cómo
aplicarla y respuestas a las objeciones comunes.

## Por qué confiar en él

Cada regla cita sus fuentes y califica su evidencia con honestidad. Ninguna de las tres reglas
centrales ha sido probada directamente por la investigación. Se basan en lo que se sabe sobre las
interrupciones, la atención, la hora del día y la impuntualidad, y lo decimos en cada página.

También enumeramos afirmaciones populares sobre productividad que deliberadamente *no* usamos,
porque sus fuentes no las respaldan, como los famosos "23 minutos para volver a concentrarse".
Consulta [docs/evidence.md](docs/evidence.md).

## Adóptalo

**Como equipo:** completa la [declaración de adopción](templates/adoption.md), publícala y sigue la
[guía de adopción](docs/adoption-guide.md). Luego di:

> Seguimos el [Focus First Protocol v1.0](https://github.com/matiaz/focus-first-protocol/blob/main/es/SPEC.md).

**Por tu cuenta:** protege tu Bloque de la mañana, pide resúmenes previos y envía actas de
resultados. La [guía de adopción](docs/adoption-guide.md#por-tu-cuenta) muestra cómo.

**Plantillas:** [Resumen previo](templates/meeting-brief.md) ·
[Acta de resultados](templates/outcome-record.md) · [Declaración de adopción](templates/adoption.md)

## Estructura del repositorio

```
SPEC.md            El protocolo normativo: reglas, definiciones, conformidad, versionado
rules/             Una página por regla: por qué funciona, evidencia, beneficios, cómo aplicarla
templates/         Resumen previo, acta de resultados, declaración de adopción
docs/evidence.md   Todas las fuentes, y las afirmaciones que deliberadamente no usamos
docs/adoption-guide.md   Cómo implantarlo en un equipo, o cómo seguirlo por tu cuenta
```

## Contribuir

Las mejoras son bienvenidas, sobre todo en la evidencia: nuevos estudios, mejores fuentes o
correcciones. Consulta [CONTRIBUTING.md](../CONTRIBUTING.md).

## Licencia

[CC BY 4.0](../LICENSE). Úsalo, adáptalo y tradúcelo, incluso con fines comerciales, siempre que
menciones al Focus First Protocol y enlaces a este repositorio.
