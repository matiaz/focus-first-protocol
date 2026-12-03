# Focus First Protocol: Especificación

| | |
|---|---|
| Versión | 1.0.1 |
| Estado | Publicada |
| Fecha | 2026-12-03 |
| Licencia | [CC BY 4.0](../LICENSE) |

> Esta es una traducción. La versión en inglés es la normativa; si hay alguna diferencia, prevalece el texto en inglés.

## 1. Propósito

El Focus First Protocol (FFP) es un conjunto de reglas para las reuniones. Hace que el trabajo
concentrado sea lo normal y las reuniones, la excepción. Cuando las personas sí se reúnen, la reunión
es breve, empieza a tiempo, tiene un propósito escrito y termina con un resultado escrito.

El protocolo se basa en una idea: **cada persona empieza el día con un bloque de trabajo sin
interrupciones que dura hasta el almuerzo.** Todas las demás reglas protegen ese bloque, o mantienen
las reuniones que quedan lo bastante pequeñas como para caber en la tarde.

## 2. Convenciones

Las palabras clave DEBE, NO DEBE, DEBERÍA, NO DEBERÍA y PUEDE se usan como se describe en
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) y [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)
cuando, y solo cuando, aparecen en mayúsculas.

El texto en inglés es el normativo. Las traducciones se ofrecen por conveniencia; si hay alguna
diferencia, prevalece el texto en inglés.

Cada regla enlaza a una página que explica por qué existe, qué dice la evidencia y cómo aplicarla.
Los niveles de evidencia se definen en la [sección 8](#8-niveles-de-evidencia).

## 3. Alcance

El protocolo rige las **reuniones internas**: reuniones en las que todos los asistentes pertenecen al
equipo u organización que lo adopta.

- Las reuniones externas (clientes, socios, proveedores, candidatos a un puesto) quedan fuera del
  alcance. Quienes adopten el protocolo DEBERÍAN aplicarles R1 siempre que controlen el horario.
- Los encuentros sociales que no son de trabajo (almuerzos, celebraciones) quedan fuera del alcance.

## 4. Definiciones

- **Reunión**: cualquier conversación síncrona sobre trabajo entre dos o más personas, agendada o
  no, en persona, por teléfono o por video.
- **Llamada improvisada**: una reunión que empieza sin una invitación de calendario.
- **Organizador**: la persona que agenda la reunión. El organizador también es asistente.
- **Asistente**: cualquier persona invitada a una reunión. Todos los asistentes son obligatorios; no
  hay asistentes opcionales.
- **Hora del almuerzo**: el horario que cada persona declara para almorzar. Si no declara ninguno, es
  de 12:00 a 13:00 en la zona horaria local de la persona.
- **Bloque de la mañana**: el tiempo desde el inicio de la jornada laboral de una persona hasta el
  final de su hora del almuerzo.
- **Resumen previo**: el documento escrito que justifica una reunión ([plantilla](templates/meeting-brief.md)).
- **Acta de resultados**: el resultado escrito de una reunión ([plantilla](templates/outcome-record.md)).
- **Canal compartido**: un lugar escrito que todo el equipo puede leer, como un canal del chat del
  equipo, un documento compartido o un ticket. Un mensaje directo no es un canal compartido.
- **Intercambio escrito**: un mensaje y su respuesta.
- **Emergencia**: según se define en R16.

## 5. Reglas

### R1. Bloque de la mañana · DEBE

1. Una reunión NO DEBE agendarse, solicitarse ni celebrarse antes del final de la hora del almuerzo
   de cualquiera de sus asistentes.
2. Cada persona DEBE declarar su hora del almuerzo donde sus colegas puedan verla, como en el horario
   laboral de su calendario.
3. Cada persona PUEDE empezar su jornada laboral cuando quiera. Su Bloque de la mañana empieza con
   ella.
4. Entre zonas horarias, una reunión solo PUEDE ubicarse donde el Bloque de la mañana de todos los
   asistentes ya haya terminado y la jornada laboral de ninguno haya terminado.

Por qué: [rules/R01-morning-block.md](rules/R01-morning-block.md)

### R2. Límite de quince minutos · DEBE

1. Una reunión DEBE agendarse para 15 minutos o menos.
2. Una reunión DEBE terminar a la hora agendada, haya concluido o no. Los temas pendientes continúan
   por escrito.
3. Solo una sesión extendida (R15) puede durar más.

Por qué: [rules/R02-fifteen-minute-cap.md](rules/R02-fifteen-minute-cap.md)

### R3. Regla de los cinco minutos · DEBE

1. Una reunión empieza a la hora agendada. Nadie espera a los asistentes que llegan tarde.
2. Si algún asistente, incluido el organizador, no se ha unido 5 minutos después del inicio, la
   reunión se cancela.
3. Una reunión cancelada NO DEBE reprogramarse. El tema continúa por escrito: el organizador DEBE
   publicar el resumen previo en un canal compartido en un plazo de 2 horas, y la decisión se toma
   allí.

Por qué: [rules/R03-five-minute-rule.md](rules/R03-five-minute-rule.md)

### R4. Primero por escrito · DEBE

1. Todo tema DEBE empezar por escrito, en un canal compartido.
2. Solo PUEDE agendarse una reunión cuando:
   1. tres intercambios escritos no han resuelto el tema, o
   2. el tema es delicado y personal (retroalimentación, conflictos, bienestar), y ponerlo por
      escrito perjudicaría a las personas involucradas.

Por qué: [rules/R04-async-first.md](rules/R04-async-first.md)

### R5. Sin resumen previo no hay reunión · DEBE

1. Toda invitación a una reunión DEBE indicar, en una sola oración, la decisión que tomará la reunión,
   y DEBE enlazar un resumen previo.
2. Un resumen previo DEBE caber en una página y seguir la [plantilla de resumen previo](templates/meeting-brief.md).
3. Los asistentes DEBEN leer el resumen previo antes de la reunión. El tiempo de la reunión es para
   decidir, no para presentar.

Por qué: [rules/R05-no-brief-no-meeting.md](rules/R05-no-brief-no-meeting.md)

### R6. Cinco asistentes como máximo · DEBE

1. Una reunión NO DEBE tener más de 5 asistentes, incluido el organizador.
2. El resumen previo DEBE nombrar exactamente a un responsable de la decisión e indicar por qué se
   necesita a cada uno de los demás asistentes.
3. NO DEBE invitarse a las personas que solo necesitan conocer el resultado. Ellas leen el acta de
   resultados.

Por qué: [rules/R06-five-attendees.md](rules/R06-five-attendees.md)

### R7. Sin reservas para el mismo día · DEBE

1. Una reunión DEBE agendarse antes del final de la jornada laboral anterior de cada asistente.
2. Una llamada improvisada NO DEBE empezar sin el consentimiento por escrito de todas las personas
   involucradas. Si no hay respuesta, la respuesta es no. Una llamada improvisada con consentimiento
   está exenta solo de la cláusula 1; todas las demás reglas se le aplican.

Por qué: [rules/R07-no-same-day-booking.md](rules/R07-no-same-day-booking.md)

### R8. Ventana de la tarde · DEBERÍA

1. Cada equipo DEBERÍA declarar una ventana de reuniones diaria después del Bloque de la mañana, como
   de 14:00 a 16:00.
2. Las reuniones DEBERÍAN ubicarse una tras otra dentro de la ventana, en espacios de 20 minutos: 15
   minutos de reunión y 5 minutos de descanso, que empiezan a las :00, :20 y :40.
3. El tiempo fuera de la ventana DEBERÍA tratarse como tiempo de concentración.

Por qué: [rules/R08-afternoon-window.md](rules/R08-afternoon-window.md)

### R9. Día sin reuniones · DEBERÍA

1. Cada equipo DEBERÍA declarar al menos una jornada laboral completa por semana sin reuniones,
   incluidas las sesiones extendidas.
2. Un equipo PUEDE declarar hasta tres.

Por qué: [rules/R09-meeting-free-day.md](rules/R09-meeting-free-day.md)

### R10. El estado se comunica por escrito · DEBE

1. Las actualizaciones de estado, los informes de avance y los anuncios DEBEN compartirse por
   escrito, nunca en una reunión. Esto incluye las reuniones diarias (stand-ups).

Por qué: [rules/R10-status-is-written.md](rules/R10-status-is-written.md)

### R11. Cámaras apagadas por defecto · DEBE

1. Las cámaras DEBEN estar apagadas por defecto.
2. Un asistente PUEDE encender su cámara porque quiere, o porque la reunión lo necesita, como para
   mostrar un objeto físico o una pizarra.
3. Los asistentes NO DEBEN pedir ni esperar que nadie encienda su cámara.

Por qué: [rules/R11-cameras-off.md](rules/R11-cameras-off.md)

### R12. Derecho a rechazar y a retirarse · DEBE

1. Cualquier persona PUEDE rechazar una invitación que incumpla una regla DEBE de este protocolo.
   Nombrar la regla es toda la justificación necesaria, como "Rechazada: R5".
2. Cualquier asistente PUEDE retirarse de una reunión cuando ya no está aportando valor.
3. Rechazar o retirarse según esta regla NO DEBE usarse en contra de nadie.

Por qué: [rules/R12-right-to-decline-and-leave.md](rules/R12-right-to-decline-and-leave.md)

### R13. Acta de resultados · DEBE

1. Toda reunión que se celebre DEBE producir un acta de resultados, publicada en un canal compartido
   en un plazo de 2 horas desde su final.
2. La escribe el organizador, salvo que designe a otra persona al inicio de la reunión.
3. DEBE seguir la [plantilla de acta de resultados](templates/outcome-record.md): menos de 150
   palabras, una sección vacía dice "Ninguno", y cada acción tiene un solo responsable y una sola
   fecha de vencimiento.
4. Una reunión sin acta de resultados se trata como si nunca hubiera ocurrido: ninguna de sus
   decisiones es vinculante.

Por qué: [rules/R13-outcome-record.md](rules/R13-outcome-record.md)

### R14. Las reuniones recurrentes caducan · DEBE

1. Toda reunión recurrente DEBE terminar a más tardar 30 días después de empezar o de su última
   renovación.
2. La renovación requiere un nuevo resumen previo que explique por qué la reunión sigue siendo
   necesaria. Los asistentes PUEDEN rechazarla según R12.

Por qué: [rules/R14-recurring-meetings-expire.md](rules/R14-recurring-meetings-expire.md)

### R15. Sesión extendida · PUEDE

1. Una reunión PUEDE durar más de lo que permite R2, hasta 60 minutos, como sesión extendida.
2. Una sesión extendida DEBE identificarse como tal en su invitación, DEBE tener un resumen previo y
   NO DEBE celebrarse en un día sin reuniones.
3. Cada persona PUEDE asistir como máximo a una sesión extendida por semana.
4. Todas las demás reglas se le aplican.

Por qué: [rules/R15-extended-session.md](rules/R15-extended-session.md)

### R16. Excepción por emergencia · PUEDE

1. Una emergencia es:
   1. una caída de producción o un incidente de seguridad que afecta a usuarios o clientes, o
   2. un riesgo para la seguridad o la salud de alguien.
   
   Nada más es una emergencia.
2. Durante una emergencia, las personas que trabajan en ella PUEDEN suspender de R1 a R9 y R15.
3. Toda excepción DEBE registrarse en un canal compartido: quién, cuándo, qué reglas y por qué.
4. El equipo DEBERÍA revisar su registro de excepciones cada mes.

Por qué: [rules/R16-emergency-override.md](rules/R16-emergency-override.md)

## 6. Conformidad y adopción

1. Un equipo u organización cumple con FFP v1.0 cuando aplica todas las reglas DEBE.
2. Un equipo PUEDE ajustar cualquier regla publicando el ajuste y su motivo en una
   [declaración de adopción](templates/adoption.md). Entonces indica "Seguimos FFP v1.0 con ajustes"
   y enlaza la declaración.
3. Cuando un equipo adopta el protocolo, DEBERÍA cancelar todas las reuniones recurrentes existentes,
   esperar dos semanas y volver a agendar solo las que sigan siendo necesarias, según estas reglas.
4. Una persona PUEDE adoptar el protocolo para su propio calendario, aunque su equipo no lo haya
   hecho.
5. La redacción de referencia es: "Seguimos el Focus First Protocol v1.0", con un enlace a este
   documento.

## 7. Versionado

Las versiones se numeran `MAJOR.MINOR.PATCH`. Los equipos citan `MAJOR.MINOR` (por ejemplo, "FFP v1.0"),
porque solo esos números cambian las reglas.

- **MAJOR** aumenta cuando se elimina una regla, o cuando su significado cambia de una forma que
  puede invalidar una adopción existente (por ejemplo, un DEBERÍA pasa a ser un DEBE, o cambia un
  límite).
- **MINOR** aumenta con nuevas reglas DEBERÍA o PUEDE, aclaraciones que mantienen el significado y
  actualizaciones de la evidencia.
- **PATCH** aumenta con cambios que no tocan ninguna regla: traducciones, correcciones de erratas y
  enlaces rotos.
- Cada versión se etiqueta en el repositorio (por ejemplo, `v1.0.1`) y se publica como una versión
  con su entrada en el historial de cambios.
- Los números de regla nunca se reutilizan. Una regla eliminada conserva su número, marcada como
  retirada.

## 8. Niveles de evidencia

Cada página de regla califica su evidencia. Los niveles son deliberadamente conservadores.

| Nivel | Significado |
|---|---|
| Moderada | Investigación revisada por pares o con muestras grandes respalda el efecto de la regla, pero nadie ha probado la regla en sí. |
| Indirecta | La investigación respalda el mecanismo en el que se basa la regla. La regla no se ha probado. |
| Práctica | Hay empresas que documentan su uso con buenos resultados, pero no hay datos controlados. |
| Débil | Se basa en una heurística o en estudios pequeños o realizados por proveedores. |
| Decisión de diseño | No se afirma ninguna evidencia. La regla existe para que las demás reglas funcionen. |

Ninguna regla de la v1.0 tiene el nivel "Sólida", porque ninguna se ha probado directamente. Consulta
[docs/evidence.md](docs/evidence.md) para ver todas las fuentes y la lista de afirmaciones populares
que deliberadamente no usamos.
