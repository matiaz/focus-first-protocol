# R16. Excepción por emergencia

> En una emergencia real (una caída del servicio o un incidente de seguridad que afecte a los
> usuarios, o un riesgo para la seguridad o la salud de alguien), las personas que la atienden pueden
> suspender las reglas de tiempo. Cada excepción se registra y se revisa mensualmente.

**Nivel:** PUEDE · **Evidencia:** Decisión de diseño · [Especificación](../SPEC.md#r16-excepción-por-emergencia--puede)

## Por qué existe

Las reglas estrictas sin una válvula de escape se rompen en la primera crisis real. Entonces la
gente concluye que las reglas nunca fueron en serio y deja de seguirlas. Una excepción acotada y
explícita permite que el protocolo sobreviva intacto a las emergencias.

La definición es deliberadamente acotada. "El cliente está molesto" o "la fecha límite se movió" no
son emergencias; son problemas de planificación y pasan por las reglas normales. Solo dos cosas
califican: usuarios o clientes afectados por una caída del servicio o un incidente de seguridad, o
un riesgo para la seguridad o la salud de alguien.

## Qué se puede suspender

| Se suspende durante una emergencia | Sigue aplicando |
|---|---|
| R1 Bloque de la mañana, R2 límite de 15 minutos, R3 regla de los cinco minutos, R4 primero por escrito, R5 resumen previo, R6 límite de asistentes, R7 reservas para el mismo día, R8 ventana, R9 día sin reuniones, R15 límites de la sesión extendida | R10 el estado se comunica por escrito, R11 cámaras apagadas, R12 derecho a retirarse cuando ya no se te necesita, R13 acta de resultados, R14 caducidad de las reuniones recurrentes |

El acta de resultados sigue aplicando. Después de un incidente, se convierte en el punto de partida
de la revisión posterior al incidente.

## Evidencia

No se afirma ninguna. Esta regla existe para que el resto del protocolo siga siendo creíble.

## Cómo aplicarla

1. Quien declara la emergencia la publica en el registro de excepciones compartido:

   ```
   EXCEPCIÓN (R16) · <AAAA-MM-DD HH:MM> · @quién
   Emergencia:   <caída / seguridad / integridad de las personas>, <una línea>
   Suspendidas:  <reglas>
   ```

2. Cuando la emergencia termine, publica la hora de cierre y el acta de resultados.
3. Una vez al mes, el equipo revisa el registro. Las excepciones frecuentes señalan un problema de
   planificación o de confiabilidad que vale la pena resolver. No son un motivo para abandonar el
   protocolo.
