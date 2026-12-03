# Focus First Protocol: Especificação

| | |
|---|---|
| Versão | 1.0.1 |
| Status | Publicada |
| Data | 2026-12-03 |
| Licença | [CC BY 4.0](../LICENSE) |

> Esta é uma tradução. A versão em inglês é a normativa; em caso de divergência, prevalece o texto em inglês.

## 1. Propósito

O Focus First Protocol (FFP) é um conjunto de regras para reuniões. Ele torna o trabalho focado o
padrão e as reuniões, a exceção. Quando as pessoas se reúnem, a reunião é curta, começa na hora, tem
um propósito escrito e termina com um resultado escrito.

O protocolo se apoia em uma ideia: **cada pessoa começa o dia com um bloco de trabalho sem
interrupções que dura até o almoço.** Todas as outras regras protegem esse bloco ou mantêm as
reuniões restantes pequenas o bastante para caber na tarde.

## 2. Convenções

As palavras-chave DEVE, NÃO DEVE, DEVERIA, NÃO DEVERIA e PODE são usadas como descrito na
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) e na [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)
quando, e somente quando, aparecem em maiúsculas.

O texto em inglês é o normativo. As traduções são oferecidas por conveniência; em caso de
divergência, prevalece o texto em inglês.

Cada regra tem um link para uma página que explica por que ela existe, o que dizem as evidências e
como aplicá-la. Os níveis de evidência são definidos na [seção 8](#8-níveis-de-evidência).

## 3. Escopo

O protocolo rege as **reuniões internas**: reuniões em que todos os participantes pertencem à equipe
ou à organização que o adota.

- Reuniões externas (clientes, parceiros, fornecedores, candidatos a vagas) estão fora do escopo.
  Quem adota o protocolo DEVERIA aplicar R1 a elas sempre que controlar o horário.
- Encontros sociais que não tratam de trabalho (almoços, comemorações) estão fora do escopo.

## 4. Definições

- **Reunião**: qualquer conversa síncrona sobre trabalho entre duas ou mais pessoas, agendada ou
  não, presencial, por telefone ou por vídeo.
- **Chamada improvisada**: uma reunião que começa sem convite no calendário.
- **Organizador**: a pessoa que agenda a reunião. O organizador também é um participante.
- **Participante**: qualquer pessoa convidada para uma reunião. Todo participante é obrigatório; não
  existem participantes opcionais.
- **Horário de almoço**: o horário que cada pessoa declara para o almoço. Se nenhum for declarado, é
  das 12:00 às 13:00 no fuso horário local da pessoa.
- **Bloco da manhã**: o tempo desde o início da jornada de trabalho de uma pessoa até o fim do seu
  horário de almoço.
- **Resumo prévio**: o documento escrito que justifica uma reunião ([modelo](templates/meeting-brief.md)).
- **Ata de resultados**: o resultado escrito de uma reunião ([modelo](templates/outcome-record.md)).
- **Canal compartilhado**: um espaço escrito que toda a equipe pode ler, como um canal de chat da
  equipe, um documento compartilhado ou um ticket. Uma mensagem direta não é um canal compartilhado.
- **Troca por escrito**: uma mensagem e sua resposta.
- **Emergência**: conforme definido em R16.

## 5. Regras

### R1. Bloco da manhã · DEVE

1. Uma reunião NÃO DEVE ser agendada, solicitada ou realizada antes do fim do horário de almoço de
   qualquer participante.
2. Cada pessoa DEVE declarar seu horário de almoço onde os colegas possam vê-lo, como no horário de
   trabalho do seu calendário.
3. Cada pessoa PODE começar sua jornada de trabalho quando quiser. Seu Bloco da manhã começa junto
   com ela.
4. Entre fusos horários, uma reunião só PODE ser marcada quando o Bloco da manhã de todos os
   participantes já tiver terminado e a jornada de trabalho de nenhum participante tiver terminado.

Por quê: [rules/R01-morning-block.md](rules/R01-morning-block.md)

### R2. Limite de quinze minutos · DEVE

1. Uma reunião DEVE ser agendada para 15 minutos ou menos.
2. Uma reunião DEVE terminar no horário agendado, concluída ou não. Os temas pendentes continuam por
   escrito.
3. Somente uma sessão estendida (R15) pode durar mais.

Por quê: [rules/R02-fifteen-minute-cap.md](rules/R02-fifteen-minute-cap.md)

### R3. Regra dos cinco minutos · DEVE

1. Uma reunião começa no horário agendado. Ninguém espera pelos participantes atrasados.
2. Se algum participante, incluindo o organizador, não tiver entrado 5 minutos após o início, a
   reunião é cancelada.
3. Uma reunião cancelada NÃO DEVE ser remarcada. O tema continua por escrito: o organizador DEVE
   publicar o resumo prévio em um canal compartilhado em até 2 horas, e a decisão é tomada lá.

Por quê: [rules/R03-five-minute-rule.md](rules/R03-five-minute-rule.md)

### R4. Primeiro por escrito · DEVE

1. Todo tema DEVE começar por escrito, em um canal compartilhado.
2. Uma reunião só PODE ser agendada quando:
   1. três trocas por escrito não resolveram o tema, ou
   2. o tema é sensível e pessoal (feedback, conflito, bem-estar), e colocá-lo por escrito
      prejudicaria as pessoas envolvidas.

Por quê: [rules/R04-async-first.md](rules/R04-async-first.md)

### R5. Sem resumo prévio, sem reunião · DEVE

1. Todo convite de reunião DEVE declarar, em uma frase, a decisão que a reunião vai tomar, e DEVE
   incluir o link para um resumo prévio.
2. Um resumo prévio DEVE caber em uma página e seguir o [modelo de resumo prévio](templates/meeting-brief.md).
3. Os participantes DEVEM ler o resumo prévio antes da reunião. O tempo da reunião é para decidir,
   não para apresentar.

Por quê: [rules/R05-no-brief-no-meeting.md](rules/R05-no-brief-no-meeting.md)

### R6. No máximo cinco participantes · DEVE

1. Uma reunião NÃO DEVE ter mais de 5 participantes, incluindo o organizador.
2. O resumo prévio DEVE nomear exatamente um responsável pela decisão e dar o motivo pelo qual cada
   um dos outros participantes é necessário.
3. Pessoas que só precisam saber o resultado NÃO DEVEM ser convidadas. Elas leem a ata de resultados.

Por quê: [rules/R06-five-attendees.md](rules/R06-five-attendees.md)

### R7. Sem agendamento no mesmo dia · DEVE

1. Uma reunião DEVE ser agendada antes do fim do dia de trabalho anterior de todos os participantes.
2. Uma chamada improvisada NÃO DEVE começar sem o consentimento por escrito de todos os envolvidos.
   Sem resposta significa não. Uma chamada improvisada com consentimento está isenta apenas da
   cláusula 1; todas as outras regras se aplicam a ela.

Por quê: [rules/R07-no-same-day-booking.md](rules/R07-no-same-day-booking.md)

### R8. Janela da tarde · DEVERIA

1. Cada equipe DEVERIA declarar uma janela de reuniões diária depois do Bloco da manhã, como das
   14:00 às 16:00.
2. As reuniões DEVERIAM ser marcadas em sequência dentro da janela, em blocos de 20 minutos: 15
   minutos de reunião e 5 minutos de pausa, começando em :00, :20 e :40.
3. O tempo fora da janela DEVERIA ser tratado como tempo de foco.

Por quê: [rules/R08-afternoon-window.md](rules/R08-afternoon-window.md)

### R9. Dia sem reuniões · DEVERIA

1. Cada equipe DEVERIA declarar pelo menos um dia de trabalho inteiro por semana sem reuniões,
   incluindo sessões estendidas.
2. Uma equipe PODE declarar até três.

Por quê: [rules/R09-meeting-free-day.md](rules/R09-meeting-free-day.md)

### R10. Status por escrito · DEVE

1. Atualizações de status, relatórios de progresso e comunicados DEVEM ser compartilhados por
   escrito, nunca em uma reunião. Isso inclui as reuniões diárias (stand-ups).

Por quê: [rules/R10-status-is-written.md](rules/R10-status-is-written.md)

### R11. Câmeras desligadas por padrão · DEVE

1. As câmeras DEVEM estar desligadas por padrão.
2. Um participante PODE ligar a câmera porque quer ou porque a reunião precisa disso, como para
   mostrar um objeto físico ou um quadro branco.
3. Os participantes NÃO DEVEM pedir nem esperar que alguém ligue a câmera.

Por quê: [rules/R11-cameras-off.md](rules/R11-cameras-off.md)

### R12. Direito de recusar e de sair · DEVE

1. Qualquer pessoa PODE recusar um convite que viole uma regra DEVE deste protocolo. Citar a regra é
   toda a justificativa necessária, como "Recusado: R5".
2. Qualquer participante PODE sair de uma reunião quando não estiver mais agregando valor.
3. Recusar ou sair com base nesta regra NÃO DEVE ser usado contra ninguém.

Por quê: [rules/R12-right-to-decline-and-leave.md](rules/R12-right-to-decline-and-leave.md)

### R13. Ata de resultados · DEVE

1. Toda reunião que acontece DEVE produzir uma ata de resultados, publicada em um canal compartilhado
   em até 2 horas após o seu fim.
2. O organizador a escreve, a menos que indique outra pessoa no início da reunião.
3. Ela DEVE seguir o [modelo de ata de resultados](templates/outcome-record.md): menos de 150
   palavras, uma seção vazia diz "Nenhum", e cada ação tem um único responsável e um único prazo.
4. Uma reunião sem ata de resultados é tratada como se nunca tivesse acontecido: nenhuma de suas
   decisões é vinculante.

Por quê: [rules/R13-outcome-record.md](rules/R13-outcome-record.md)

### R14. Reuniões recorrentes expiram · DEVE

1. Toda reunião recorrente DEVE terminar no máximo 30 dias depois de começar ou de ser renovada pela
   última vez.
2. A renovação exige um novo resumo prévio explicando por que a reunião ainda é necessária. Os
   participantes PODEM recusá-la com base na R12.

Por quê: [rules/R14-recurring-meetings-expire.md](rules/R14-recurring-meetings-expire.md)

### R15. Sessão estendida · PODE

1. Uma reunião PODE durar mais do que a R2 permite, até 60 minutos, como sessão estendida.
2. Uma sessão estendida DEVE ser identificada como tal no convite, DEVE ter um resumo prévio e NÃO
   DEVE acontecer em um dia sem reuniões.
3. Cada pessoa PODE participar de no máximo uma sessão estendida por semana.
4. Todas as outras regras se aplicam a ela.

Por quê: [rules/R15-extended-session.md](rules/R15-extended-session.md)

### R16. Exceção de emergência · PODE

1. Uma emergência é:
   1. uma queda em produção ou um incidente de segurança que afeta usuários ou clientes, ou
   2. um risco à segurança ou à saúde de alguém.

   Nada mais é uma emergência.
2. Durante uma emergência, as pessoas que trabalham nela PODEM suspender as regras R1 a R9 e R15.
3. Toda exceção DEVE ser registrada em um canal compartilhado: quem, quando, quais regras e por quê.
4. A equipe DEVERIA revisar seu registro de exceções todo mês.

Por quê: [rules/R16-emergency-override.md](rules/R16-emergency-override.md)

## 6. Conformidade e adoção

1. Uma equipe ou organização está em conformidade com o FFP v1.0 quando aplica todas as regras DEVE.
2. Uma equipe PODE ajustar qualquer regra publicando o ajuste e o seu motivo em uma
   [declaração de adoção](templates/adoption.md). Ela então declara "Seguimos o FFP v1.0 com ajustes"
   e inclui o link para a declaração.
3. Quando uma equipe adota o protocolo, ela DEVERIA cancelar todas as reuniões recorrentes
   existentes, esperar duas semanas e remarcar apenas as que ainda forem necessárias, seguindo estas
   regras.
4. Uma pessoa PODE adotar o protocolo para o seu próprio calendário, mesmo que sua equipe não o
   tenha adotado.
5. A redação de referência é: "Seguimos o Focus First Protocol v1.0", com um link para este
   documento.

## 7. Versionamento

As versões são numeradas como `MAJOR.MINOR.PATCH`. As equipes citam `MAJOR.MINOR` (por exemplo,
"FFP v1.0"), porque somente esses números alteram as regras.

- **MAJOR** aumenta quando uma regra é removida ou quando seu significado muda de uma forma que pode
  quebrar uma adoção existente (por exemplo, um DEVERIA vira DEVE, ou um limite muda).
- **MINOR** aumenta com novas regras DEVERIA ou PODE, esclarecimentos que mantêm o significado e
  atualizações de evidências.
- **PATCH** aumenta com mudanças que não afetam nenhuma regra: traduções, correções de digitação e
  links quebrados.
- Cada versão recebe uma tag no repositório (por exemplo, `v1.0.1`) e é publicada como release com a
  respectiva entrada do changelog.
- Os números das regras nunca são reutilizados. Uma regra removida mantém seu número, marcada como
  retirada.

## 8. Níveis de evidência

Cada página de regra classifica suas evidências. Os níveis são deliberadamente conservadores.

| Nível | Significado |
|---|---|
| Moderada | Pesquisas revisadas por pares ou com amostras grandes sustentam o efeito da regra, mas ninguém testou a regra em si. |
| Indireta | As pesquisas sustentam o mecanismo em que a regra se apoia. A regra não foi testada. |
| Prática | Empresas documentam seu uso com bons resultados, mas não há dados controlados. |
| Fraca | Apoia-se em uma heurística ou em estudos pequenos ou conduzidos por fornecedores. |
| Decisão de design | Nenhuma evidência é alegada. A regra existe para fazer as outras regras funcionarem. |

Nenhuma regra da v1.0 é classificada como "Sólida", porque nenhuma foi testada diretamente. Veja
[docs/evidence.md](docs/evidence.md) para todas as fontes e para a lista de afirmações populares que
deliberadamente não usamos.
