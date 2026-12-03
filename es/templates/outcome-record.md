# Plantilla de acta de resultados

Requerida por [R13](../rules/R13-outcome-record.md). Publícala en un canal compartido en un plazo de
2 horas desde la reunión.

```
ACTA · <Tema> · <AAAA-MM-DD> · <minutos> · <asistentes>

Decisión:  <una línea, o "Ninguna: <por qué>">
Detalles:  - <como máximo 3 puntos de contexto necesarios para actuar>
Acciones:  - <tarea> · @responsable · vence <fecha>
Bloqueos:  - <qué está bloqueado> · @quién desbloquea · necesario para <fecha>
```

## Reglas

- Menos de 150 palabras.
- Escribe "Ninguno" en una sección vacía; nunca elimines la sección.
- Cada acción tiene **un** responsable (una persona, nunca un equipo) y **una** fecha (nunca "lo antes posible").
- Cada bloqueo nombra a la persona que puede desbloquearlo.
- Publícala en un canal compartido, nunca en un mensaje directo, y enlázala desde el hilo original.

## Ejemplo

```
ACTA · Reintentos de cobro · 2026-12-04 · 15 min · @ana @luis @marta

Decisión:  3 reintentos automáticos en 7 días (días 1, 3 y 7); después, enviar un correo al cliente.
Detalles:  - Aplica solo a renovaciones, no a primeras compras
           - Las cuentas siguen activas durante el periodo de reintentos
Acciones:  - Configurar el calendario de reintentos en el proveedor de pagos · @luis · vence 2026-12-09
           - Actualizar el texto del correo de pago fallido · @marta · vence 2026-12-08
Bloqueos:  - Acceso al entorno de pruebas del proveedor · @ana · necesario para 2026-12-05
```
