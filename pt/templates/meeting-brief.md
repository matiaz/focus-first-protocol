# Modelo de resumo prévio

Exigido pela [R5](../rules/R05-no-brief-no-meeting.md). No máximo uma página. Inclua o link para ele
no convite, e coloque a linha "Decisão necessária" no próprio convite.

```
RESUMO · <Tema> · <AAAA-MM-DD HH:MM> · 15 min

Decisão necessária:  <uma pergunta que termina em uma decisão>
Decide:              @nome
Participantes:       @nome (por que é necessário), @nome (por que é necessário)   ← no máximo 5, incluindo quem decide
Contexto:            - <no máximo 5 tópicos de que um leitor precisa para decidir>
Opções:              1. <opção> 2. <opção>
Recomendação:        <opção e por quê, ou "Nenhuma">
Discussão escrita:   <link para a conversa em que o tema começou (R4)>
```

## Exemplo

```
RESUMO · Novas tentativas de cobrança · 2026-12-04 14:20 · 15 min

Decisão necessária:  Devemos tentar de novo automaticamente os pagamentos com cartão que falharam, e quantas vezes?
Decide:              @ana
Participantes:       @luis (responsável pelo serviço de cobrança), @marta (dados de volume do suporte)
Contexto:            - 4% das renovações falham na primeira tentativa de cobrança
                     - O suporte atende ~120 chamados de pagamento com falha por mês
                     - Nosso provedor de pagamentos permite novas tentativas agendadas sem custo extra
Opções:              1. Sem novas tentativas (hoje)  2. 3 tentativas em 7 dias  3. 5 tentativas em 14 dias
Recomendação:        2: recupera a maioria das falhas sem manter contas em aberto por duas semanas
Discussão escrita:   conversa em #cobranca, 2026-12-02
```
