# R3. Regra dos cinco minutos

> Se alguém se atrasar mais de 5 minutos, a reunião é cancelada. Ela não é remarcada: o tema
> continua por escrito.

**Nível:** DEVE · **Evidência:** Indireta · [Especificação](../SPEC.md#r3-regra-dos-cinco-minutos--deve)

## Por que funciona

Esperar por um participante atrasado pune todos os que chegaram no horário. Também ensina a equipe
inteira que os horários de início são só sugestões. Em uma reunião de 15 minutos, 5 minutos são um
terço do tempo.

Cancelar parece duro, mas é a regra mais gentil do protocolo. Ninguém é culpado e ninguém fica preso
em uma sala de espera. O tema também não morre: ele passa para a escrita, onde provavelmente deveria
ter estado desde o início.

Não remarcar importa da mesma forma. Se o atraso simplesmente gera um novo horário, ele não custa
nada a quem se atrasou e acrescenta mais uma reunião ao calendário de todos. Passar o tema para a
escrita mantém o calendário limpo e faz a pontualidade importar, sem que ninguém precise fiscalizá-la.

## O que dizem as evidências

- **Inícios atrasados são comuns e custosos.** Rogelberg et al. (*European Journal of Work and
  Organizational Psychology*, 2014) estudaram 195 funcionários e mais de 300 reuniões: 37% das
  reuniões começaram atrasadas. O atraso causava frustração, era visto como falta de respeito e
  fazia quem se atrasou parecer mal-educado. <https://www.bps.org.uk/research-digest/scourge-meeting-late-comers>
- **O atraso prejudica a própria reunião.** Allen, Lehmann-Willenbrock & Rogelberg (*Journal of
  Organizational Behavior*, 2018) constataram que o atraso estava "negativamente relacionado tanto
  com a satisfação quanto com a eficácia da reunião". Em um experimento, grupos designados
  aleatoriamente para começar no horário, com 5 minutos de atraso ou com 10 minutos de atraso
  diferiram em satisfação, eficácia e comportamento do grupo.
  <https://digitalcommons.unomaha.edu/psychfacpub/199>

**Limites.** Nenhum estudo testa o cancelamento de reuniões por atraso. As evidências mostram que o
atraso é custoso. O cancelamento junto com a passagem para a escrita é o nosso remédio, e é uma
decisão de design.

## Benefícios

- A pontualidade vira a norma rapidamente, porque a consequência é imediata e visível.
- O tempo de ninguém fica refém.
- Muitas reuniões canceladas acabam se mostrando desnecessárias: a conversa por escrito as resolve.

## Como aplicar

1. No horário de início + 5 minutos, se faltar alguém, o organizador encerra a chamada.
2. O organizador publica um cancelamento no canal compartilhado em até 2 horas:

   ```
   CANCELADA (R3) · <Tema> · <AAAA-MM-DD>
   Este tema continua por escrito. Resumo prévio: <link>
   Responsável pela decisão: @nome · Responda até <data>
   ```

3. A decisão é tomada nessa conversa e registrada como qualquer outra.

## Objeções

**"Minha reunião anterior se estendeu."** Pela R2 e pela R8, as reuniões terminam no horário e são
seguidas por uma pausa de 5 minutos, então atrasos desse tipo não deveriam acontecer. Se um
acontecer, a regra continua valendo: o protocolo prefere uma decisão por escrito a uma sala de
espera.

**"Isso é rígido demais para a liderança."** A regra é impessoal de propósito. Ela vale para o CEO
exatamente como vale para todos os outros, e é por isso que as pessoas a aceitam.
