# R13. Ata de resultados

> Toda reunião produz uma ata de resultados curta e por escrito, publicada em um canal compartilhado
> em até 2 horas. Uma reunião sem ata nunca aconteceu.

**Nível:** DEVE · **Evidência:** Prática · [Especificação](../SPEC.md#r13-ata-de-resultados--deve)

## Por que funciona

Decisões tomadas em voz alta se apagam rapidamente. Uma semana depois, dois participantes se lembram
de dois resultados diferentes, e as pessoas que não foram convidadas não sabem de nada. Um registro
curto por escrito fixa a decisão, informa todos os afetados e transforma intenções vagas em ações
com um responsável e uma data.

O formato é rígido de propósito:

- **Decisão** vem primeiro, porque uma reunião existe para decidir. Se ela continuar dizendo
  "Nenhuma", essa reunião deveria ter sido por escrito.
- **Um responsável por ação.** Quando uma equipe é dona de uma ação, ninguém é dono dela.
- **Uma data, nunca "o quanto antes".** Uma data pode ser verificada; "o quanto antes" não pode.
- **Menos de 150 palavras**, para que seja escrita em dois minutos e lida em um.

A cláusula 4 ("uma reunião sem ata nunca aconteceu") é o que faz as pessoas realmente a escreverem.

## O que dizem as evidências

- **Planos específicos são executados.** Uma meta-análise de 94 testes constatou que planos que
  especificam quando, onde e como melhoram o alcance de metas, com um tamanho de efeito de d = 0.65
  (Gollwitzer & Sheeran, 2006). Uma ação com um responsável e uma data é esse tipo de plano.
  <https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes>
- **37signals:** "A escrita solidifica, o chat dissolve." <https://37signals.com/how-we-communicate>
- **Handbook do GitLab.** As reuniões são documentadas para que as pessoas que não participaram
  possam acompanhar e contribuir. <https://handbook.gitlab.com/handbook/company/culture/all-remote/meetings/>

**Limites.** O formato é nosso. As evidências apoiam planos específicos e registros escritos em
geral, não este modelo.

## Benefícios

- Acabou o "o que foi que nós decidimos?"
- As pessoas que não foram convidadas continuam informadas, o que mantém as reuniões pequenas (R6).
- As ações são executadas, porque cada uma tem um responsável e uma data.
- Com o tempo, a linha Decisão mostra quais reuniões eram realmente necessárias.

## Como aplicar

Use o [modelo de ata de resultados](../templates/outcome-record.md):

```
ATA · <Tema> · <AAAA-MM-DD> · <minutos> · <participantes>

Decisão:    <uma linha, ou "Nenhuma: <motivo>">
Detalhes:   - <no máximo 3 itens de contexto necessários para agir>
Ações:      - <tarefa> · @responsável · prazo <data>
Bloqueios:  - <o que está bloqueado> · @quem desbloqueia · necessário até <data>
```

1. O organizador a escreve, a menos que indique outra pessoa no início.
2. Publique-a no canal compartilhado em até 2 horas. Nunca em uma mensagem direta.
3. Escreva "Nenhum" nas seções vazias em vez de removê-las.
4. Coloque o link dela na conversa em que o tema começou (R4).

## Objeções

**"Isso é burocracia."** Leva dois minutos. Compare isso com uma segunda reunião para lembrar o que
a primeira decidiu.
