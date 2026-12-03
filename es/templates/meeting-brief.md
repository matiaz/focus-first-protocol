# Plantilla de resumen previo

Requerido por [R5](../rules/R05-no-brief-no-meeting.md). Una página como máximo. Enlázalo desde la
invitación y pon la línea "Decisión necesaria" en la propia invitación.

```
RESUMEN · <Tema> · <AAAA-MM-DD HH:MM> · 15 min

Decisión necesaria:  <una pregunta que termine en una decisión>
Decide:              @nombre
Asistentes:          @nombre (por qué se necesita), @nombre (por qué se necesita)   ← 5 como máximo, incluido quien decide
Contexto:            - <como máximo 5 puntos que alguien necesita para decidir>
Opciones:            1. <opción> 2. <opción>
Recomendación:       <opción y por qué, o "Ninguna">
Hilo escrito:        <enlace al hilo donde empezó el tema (R4)>
```

## Ejemplo

```
RESUMEN · Reintentos de cobro · 2026-12-04 14:20 · 15 min

Decisión necesaria:  ¿Reintentamos automáticamente los pagos con tarjeta fallidos, y cuántas veces?
Decide:              @ana
Asistentes:          @luis (responsable del servicio de facturación), @marta (datos de volumen de soporte)
Contexto:            - El 4 % de las renovaciones falla en el primer intento de cobro
                     - Soporte atiende ~120 tickets de pagos fallidos al mes
                     - Nuestro proveedor de pagos admite reintentos programados sin costo adicional
Opciones:            1. Sin reintentos (hoy)  2. 3 reintentos en 7 días  3. 5 reintentos en 14 días
Recomendación:       2: recupera la mayoría de los fallos sin mantener cuentas abiertas durante dos semanas
Hilo escrito:        hilo de #billing, 2026-12-02
```
