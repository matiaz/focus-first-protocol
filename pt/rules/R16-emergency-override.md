# R16. Exceção de emergência

> Em uma emergência real (uma queda ou um incidente de segurança que afete os usuários, ou um risco
> à segurança ou à saúde de alguém), as pessoas que estão lidando com ela podem suspender as regras
> de horário. Toda exceção é registrada e revisada mensalmente.

**Nível:** PODE · **Evidência:** Decisão de design · [Especificação](../SPEC.md#r16-exceção-de-emergência--pode)

## Por que existe

Regras rígidas sem uma válvula de escape quebram na primeira crise real. Aí as pessoas concluem que
as regras nunca foram sérias e param de segui-las. Uma exceção estreita e explícita permite que o
protocolo sobreviva intacto às emergências.

A definição é deliberadamente estreita. "O cliente está chateado" ou "o prazo mudou" não é uma
emergência; esses são problemas de planejamento, e passam pelas regras normais. Só duas coisas se
qualificam: usuários ou clientes são afetados por uma queda ou por um incidente de segurança, ou a
segurança ou a saúde de alguém está em risco.

## O que pode ser suspenso

| Suspenso durante uma emergência | Continua valendo |
|---|---|
| R1 Bloco da manhã, R2 limite de 15 minutos, R3 regra dos cinco minutos, R4 primeiro por escrito, R5 resumo prévio, R6 limite de participantes, R7 agendamento no mesmo dia, R8 janela, R9 dia sem reuniões, R15 limites da sessão estendida | R10 status por escrito, R11 câmeras desligadas, R12 direito de sair quando você não for mais necessário, R13 ata de resultados, R14 expiração das recorrentes |

A ata de resultados continua valendo. Depois de um incidente, ela se torna o ponto de partida da
revisão pós-incidente.

## Evidências

Nenhuma é reivindicada. Esta regra existe para manter o resto do protocolo crível.

## Como aplicar

1. Quem declara a emergência a publica no registro de exceções compartilhado:

   ```
   EXCEÇÃO (R16) · <AAAA-MM-DD HH:MM> · @quem
   Emergência:  <queda / segurança / integridade física>, <uma linha>
   Suspensas:   <regras>
   ```

2. Quando a emergência terminar, publique o horário de término e a ata de resultados.
3. Uma vez por mês, a equipe revisa o registro. Exceções frequentes apontam para um problema de
   planejamento ou de confiabilidade que vale a pena corrigir. Elas não são um motivo para abandonar
   o protocolo.
