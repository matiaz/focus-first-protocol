# Focus First Protocol

[English](../README.md) · [Español](../es/README.md) · Português · [Français](../fr/README.md) · [Deutsch](../de/README.md)

> Esta é uma tradução. A versão em inglês é a normativa; em caso de divergência, prevalece o texto em inglês.

Um protocolo aberto e versionado para reuniões: **reúna-se menos, reúna-se por menos tempo e proteja
as horas em que o trabalho de verdade acontece.**

> Versão 1.0.1 · Publicada em 2026-12-03 · [Leia a especificação](SPEC.md) · [Releases](https://github.com/matiaz/focus-first-protocol/releases)

## A ideia

A maioria dos dias de trabalho é picotada por reuniões, e cada reunião custa mais do que a sua
duração. Há a hora antes dela, quando começar qualquer coisa profunda parece inútil. Há o tempo
depois dela, gasto para voltar ao que você estava fazendo. E há os blocos longos e tranquilos que
ela interrompe, que é onde o trabalho difícil acontece.

O Focus First Protocol torna o foco o padrão e as reuniões, a exceção.

**Cada pessoa começa o dia com um Bloco da manhã sem interrupções que dura até o almoço.** Comece às
7:00 ou às 10:00, a escolha é sua, e você tem quatro ou cinco horas de trabalho de verdade antes da
primeira pausa. As reuniões ficam para depois do almoço. Elas são curtas, começam na hora, têm um
propósito escrito e terminam com um resultado escrito. A maioria dos temas nem chega a precisar de
reunião, porque é resolvida primeiro por escrito.

## As regras

| # | Regra | Nível |
|---|---|---|
| [R1](rules/R01-morning-block.md) | **Bloco da manhã.** Nenhuma reunião antes do almoço. | DEVE |
| [R2](rules/R02-fifteen-minute-cap.md) | **Limite de quinze minutos.** As reuniões duram no máximo 15 minutos e terminam na hora. | DEVE |
| [R3](rules/R03-five-minute-rule.md) | **Regra dos cinco minutos.** Se alguém se atrasar mais de 5 minutos, a reunião é cancelada e continua por escrito. Sem remarcação. | DEVE |
| [R4](rules/R04-async-first.md) | **Primeiro por escrito.** Todo tema começa por escrito. Reúna-se somente depois que três trocas por escrito não resolverem. | DEVE |
| [R5](rules/R05-no-brief-no-meeting.md) | **Sem resumo prévio, sem reunião.** O convite declara a decisão e inclui o link para um resumo prévio de uma página. | DEVE |
| [R6](rules/R06-five-attendees.md) | **No máximo cinco participantes.** Um responsável pela decisão, e nenhum participante opcional. | DEVE |
| [R7](rules/R07-no-same-day-booking.md) | **Sem agendamento no mesmo dia.** Chamadas improvisadas precisam de consentimento por escrito. | DEVE |
| [R8](rules/R08-afternoon-window.md) | **Janela da tarde.** As reuniões são agrupadas em blocos de 20 minutos: 15 minutos de reunião mais 5 minutos de pausa. | DEVERIA |
| [R9](rules/R09-meeting-free-day.md) | **Dia sem reuniões.** Pelo menos um dia inteiro por semana. | DEVERIA |
| [R10](rules/R10-status-is-written.md) | **Status por escrito.** Nada de reuniões de status, e nada de reuniões diárias (stand-ups). | DEVE |
| [R11](rules/R11-cameras-off.md) | **Câmeras desligadas por padrão.** Ligadas somente quando necessário ou desejado. | DEVE |
| [R12](rules/R12-right-to-decline-and-leave.md) | **Direito de recusar e de sair.** Citar a regra é suficiente. | DEVE |
| [R13](rules/R13-outcome-record.md) | **Ata de resultados.** Um resultado escrito e curto em até 2 horas, ou a reunião nunca aconteceu. | DEVE |
| [R14](rules/R14-recurring-meetings-expire.md) | **Reuniões recorrentes expiram** após 30 dias, a menos que sejam renovadas. | DEVE |
| [R15](rules/R15-extended-session.md) | **Sessão estendida.** Até 60 minutos, no máximo uma vez por semana por pessoa. | PODE |
| [R16](rules/R16-emergency-override.md) | **Exceção de emergência.** Somente para quedas e questões de segurança, e sempre registrada. | PODE |

Cada regra tem um link para a sua justificativa: por que funciona, o que dizem as pesquisas, seus
benefícios, como aplicá-la e respostas a objeções comuns.

## Por que confiar nele

Cada regra cita suas fontes e classifica suas evidências com honestidade. Nenhuma das três regras
centrais foi testada diretamente por pesquisas. Elas se apoiam no que se sabe sobre interrupções,
atenção, horário do dia e atrasos, e dizemos isso em cada página.

Também listamos afirmações populares sobre produtividade que deliberadamente *não* usamos, porque
suas fontes não as sustentam, como os famosos "23 minutos para recuperar o foco". Veja
[docs/evidence.md](docs/evidence.md).

## Adote-o

**Como equipe:** preencha a [declaração de adoção](templates/adoption.md), publique-a e siga o
[guia de adoção](docs/adoption-guide.md). Depois, declare:

> Seguimos o [Focus First Protocol v1.0](https://github.com/matiaz/focus-first-protocol/blob/main/pt/SPEC.md).

**Por conta própria:** proteja o seu Bloco da manhã, peça resumos prévios e envie atas de
resultados. O [guia de adoção](docs/adoption-guide.md#por-conta-própria) mostra como.

**Modelos:** [Resumo prévio](templates/meeting-brief.md) ·
[Ata de resultados](templates/outcome-record.md) · [Declaração de adoção](templates/adoption.md)

## Estrutura do repositório

```
SPEC.md            O protocolo normativo: regras, definições, conformidade, versionamento
rules/             Uma página por regra: por que funciona, evidências, benefícios, como aplicar
templates/         Resumo prévio, ata de resultados, declaração de adoção
docs/evidence.md   Todas as fontes, e as afirmações que deliberadamente não usamos
docs/adoption-guide.md   Como implantá-lo em uma equipe, ou segui-lo por conta própria
```

## Como contribuir

Melhorias são bem-vindas, especialmente de evidências: novos estudos, fontes melhores ou correções.
Veja [CONTRIBUTING.md](../CONTRIBUTING.md).

## Licença

[CC BY 4.0](../LICENSE). Use, adapte e traduza, inclusive para fins comerciais, desde que você dê o
crédito ao Focus First Protocol e inclua um link para este repositório.
