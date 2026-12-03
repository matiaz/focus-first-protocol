# R14. Reuniões recorrentes expiram

> Toda reunião recorrente termina depois de no máximo 30 dias. Para mantê-la, o organizador a renova
> com um novo resumo prévio explicando por que ela ainda é necessária.

**Nível:** DEVE · **Evidência:** Prática · [Especificação](../SPEC.md#r14-reuniões-recorrentes-expiram--deve)

## Por que funciona

As reuniões recorrentes são criadas por um motivo, e sobrevivem a esse motivo. Ninguém cancela um
alinhamento semanal depois que o seu propósito acabou: cancelar parece uma declaração, enquanto
mantê-lo parece não custar nada. Assim, os calendários se enchem de reuniões que ninguém agendaria
hoje.

Uma data de expiração inverte o padrão. Em vez de alguém ter que justificar o cancelamento, o
organizador tem que justificar a manutenção. A cada 30 dias, cada reunião recorrente precisa
conquistar o seu lugar de novo.

## O que dizem as evidências

- **A limpeza de calendários da Shopify.** Em janeiro de 2023, a Shopify apagou todas as reuniões
  recorrentes com 3 ou mais pessoas, com um período de espera de duas semanas antes que qualquer uma
  pudesse ser recriada. Depois, a empresa relatou ter eliminado 322,000 horas de reuniões, "o
  equivalente a contratar 150 novos funcionários". São números relatados pela própria empresa, e as
  quedas relatadas no tempo em reuniões são contraditórias (14% vs 33%).
  <https://www.npr.org/2023/02/15/1156804295/shopify-delete-meetings-zoom-virtual-productivity>
  · <https://fortune.com/2023/07/12/remote-work-zoom-meeting-shopify-cost-calculator-modern-work-broken/>
- **As reuniões deveriam parar quando o seu propósito acaba.** O e-mail de Musk à Tesla em 2018: a
  frequência das reuniões deveria "cair rapidamente assim que o assunto urgente for resolvido"
  (reprodução pela imprensa de um e-mail vazado).
  <https://www.inc.com/marcel-schwantes/5-productivity-tips-from-elon-musks-leaked-email-to-tesla-employees.html>

**Limites.** A Shopify fez uma limpeza única; nós a tornamos permanente. O período de 30 dias é uma
decisão de design.

## Benefícios

- Os calendários ficam limpos sem que ninguém precise limpá-los.
- Cada reunião recorrente que sobra tem um motivo atual para existir.
- Os participantes ganham um momento regular e legítimo para sair.

## Como aplicar

1. Ao criar uma reunião recorrente, defina a data de término para no máximo 30 dias depois.
2. Antes que ela expire, decida se ela ainda é necessária. Se for, escreva um novo resumo prévio
   explicando por quê e envie uma nova série.
3. Quando a sua equipe adotar o protocolo, cancele todas as reuniões recorrentes existentes e
   espere duas semanas antes de reagendar qualquer uma (veja o
   [guia de adoção](../docs/adoption-guide.md)).

## Objeções

**"A nossa reunião individual (1:1) semanal é sempre necessária."** Então renová-la leva uma linha.
O objetivo não é acabar com reuniões úteis; é garantir que cada uma delas continue sendo uma
escolha.
