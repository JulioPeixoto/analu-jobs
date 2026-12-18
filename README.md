# Desafios para estágio — Analu

A [Analu](https://analu.app) é a secretária de WhatsApp de consultórios e clínicas: conversa
com o paciente, marca, remarca e confirma consultas, e dá à clínica um painel com agenda,
pacientes e financeiro.

Os desafios abaixo saem de problemas que resolvemos no dia a dia. Escolha **um** e resolva.

## Desafios

### Backend

- [Motor de disponibilidade de agenda](./desafios/disponibilidade-agenda.md)
- [Contador de janelas de conversa](./desafios/janelas-de-conversa.md)
- [Webhook de WhatsApp idempotente com fila](./desafios/webhook-idempotente.md)
- [Repasse e fechamento mensal](./desafios/repasse-fechamento.md)
- [Mini agente de agendamento com LLM](./desafios/agente-agendamento-llm.md) (hard core)

### Frontend

- [Agenda com dropdown](./desafios/agenda-dropdown.md)
- [Inbox de conversas](./desafios/inbox-conversas.md)
- [Editor de nota com template](./desafios/editor-nota.md)

## Como entregar

1. Resolva num repositório **público** seu no GitHub.
2. Escreva um README dizendo como rodar, o que você fez, o que ficou de fora e por quê.
3. Compartilhe o repositório com [@JulioPeixoto](https://github.com/JulioPeixoto).

Não precisa fazer todos os bônus. É melhor entregar o básico bem feito, testado e explicado do
que tudo pela metade.

## Regras gerais

- **Dados fictícios sempre.** É saúde: nada de nome, telefone ou CPF de gente real (LGPD).
- **TypeScript** é o preferido, mas não obrigatório. Diga no README por que escolheu outra linguagem.
- Pode usar IA para programar. Você precisa saber explicar cada linha na conversa depois.
- Commits pequenos e com mensagem clara contam a favor.

## O que olhamos em qualquer desafio

- A regra de negócio está certa, inclusive nos casos de borda?
- Tem teste para o que importa?
- O código é fácil de ler por quem não escreveu?
- O README deixa claro como rodar e quais decisões foram tomadas?
