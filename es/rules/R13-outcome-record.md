# R13. Acta de resultados

> Toda reunión produce un acta de resultados corta y por escrito, publicada en un canal compartido
> dentro de las 2 horas siguientes. Una reunión sin acta nunca ocurrió.

**Nivel:** DEBE · **Evidencia:** Práctica · [Especificación](../SPEC.md#r13-acta-de-resultados--debe)

## Por qué funciona

Las decisiones tomadas de palabra se desvanecen rápido. Una semana después, dos asistentes recuerdan
dos resultados distintos, y quienes no fueron invitados no saben nada. Un acta corta y por escrito
fija la decisión, informa a todos los afectados y convierte intenciones vagas en acciones con un
responsable y una fecha.

El formato es estricto a propósito:

- **La decisión** va primero, porque una reunión existe para decidir. Si una reunión sigue diciendo
  "Ninguna", debió haberse resuelto por escrito.
- **Un responsable por acción.** Cuando un equipo es responsable de una acción, nadie lo es.
- **Una fecha, nunca "lo antes posible".** Una fecha se puede verificar; "lo antes posible", no.
- **Menos de 150 palabras**, para que se escriba en dos minutos y se lea en uno.

La cláusula 4 ("una reunión sin acta nunca ocurrió") es lo que hace que la gente de verdad la escriba.

## Qué dice la evidencia

- **Los planes específicos se cumplen.** Un metaanálisis de 94 pruebas encontró que los planes que
  especifican cuándo, dónde y cómo mejoran el logro de metas, con un tamaño del efecto de d = 0.65
  (Gollwitzer & Sheeran, 2006). Una acción con un responsable y una fecha es ese tipo de plan.
  <https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes>
- **37signals:** "Lo escrito se solidifica, el chat se disuelve". <https://37signals.com/how-we-communicate>
- **Manual de GitLab.** Las reuniones se documentan para que quienes no asistieron puedan seguirlas
  y contribuir. <https://handbook.gitlab.com/handbook/company/culture/all-remote/meetings/>

**Límites.** El formato es nuestro. La evidencia respalda los planes específicos y los registros
escritos en general, no esta plantilla.

## Beneficios

- Se acabó el "¿qué decidimos?".
- Quienes no fueron invitados se mantienen informados, lo que permite que las reuniones sean pequeñas (R6).
- Las acciones se cumplen, porque cada una tiene un responsable y una fecha.
- Con el tiempo, la línea de Decisión muestra qué reuniones eran realmente necesarias.

## Cómo aplicarla

Usa la [plantilla del acta de resultados](../templates/outcome-record.md):

```
ACTA · <Tema> · <AAAA-MM-DD> · <minutos> · <asistentes>

Decisión:  <una línea, o "Ninguna: <por qué>">
Detalles:  - <como máximo 3 viñetas del contexto necesario para actuar>
Acciones:  - <tarea> · @responsable · vence <fecha>
Bloqueos:  - <qué está bloqueado> · @quién desbloquea · necesario para <fecha>
```

1. El organizador la escribe, a menos que designe a otra persona al inicio.
2. Publícala en el canal compartido dentro de las 2 horas siguientes. Nunca en un mensaje directo.
3. Escribe "Ninguno" en las secciones vacías en lugar de eliminarlas.
4. Enlázala desde el hilo donde empezó el tema (R4).

## Objeciones

**"Es burocracia."** Toma dos minutos. Compáralo con una segunda reunión para recordar qué decidió
la primera.
