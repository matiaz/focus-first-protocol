# Modelo de ata de resultados

Exigido pela [R13](../rules/R13-outcome-record.md). Publique-a em um canal compartilhado em até 2
horas após a reunião.

```
ATA · <Tema> · <AAAA-MM-DD> · <minutos> · <participantes>

Decisão:    <uma linha, ou "Nenhuma: <motivo>">
Detalhes:   - <no máximo 3 tópicos de contexto necessários para agir>
Ações:      - <tarefa> · @responsável · prazo <data>
Bloqueios:  - <o que está bloqueado> · @quem desbloqueia · necessário até <data>
```

## Regras

- Menos de 150 palavras.
- Escreva "Nenhum" em uma seção vazia; nunca remova a seção.
- Cada ação tem **um** responsável (uma pessoa, nunca uma equipe) e **uma** data (nunca "o quanto
  antes").
- Cada bloqueio indica a pessoa que pode desbloqueá-lo.
- Publique-a em um canal compartilhado, nunca em uma mensagem direta, e inclua o link para ela na
  conversa original.

## Exemplo

```
ATA · Novas tentativas de cobrança · 2026-12-04 · 15 min · @ana @luis @marta

Decisão:    3 novas tentativas automáticas em 7 dias (dias 1, 3, 7), depois enviar e-mail ao cliente.
Detalhes:   - Vale apenas para renovações, não para primeiras compras
            - As contas continuam ativas durante o período de novas tentativas
Ações:      - Configurar o cronograma de novas tentativas no provedor de pagamentos · @luis · prazo 2026-12-09
            - Atualizar o texto do e-mail de pagamento com falha · @marta · prazo 2026-12-08
Bloqueios:  - Acesso ao sandbox do provedor para testes · @ana · necessário até 2026-12-05
```
