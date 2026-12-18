# Desafios para estágio — Analu

A [Analu](https://analu.app) é a secretária de WhatsApp de consultórios e clínicas: conversa
com o paciente, marca, remarca e confirma consultas, e dá à clínica um painel com agenda,
pacientes e financeiro.

Os desafios abaixo saem de problemas que resolvemos no dia a dia. Escolha **um** e resolva.

## Sobre a vaga

- **Contratação:** PJ ou bolsa do CNPq
- **Horário:** totalmente flexível, você organiza com a faculdade
- **Local:** remoto (home office)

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

## Nossa stack

É o que usamos na Analu. Você **não** precisa conhecer tudo, nem usar isso no desafio. Mas, se
usar, vai ter um gostinho de como é o dia a dia aqui.

**Geral**

- TypeScript em tudo, num monorepo com [Turborepo](https://turbo.build) e [Bun](https://bun.sh)
- Tipos compartilhados entre o painel e a API

**Frontend (painel da clínica)**

- [Next.js](https://nextjs.org) (App Router) e React
- [Tailwind CSS](https://tailwindcss.com) e componentes em cima do [Radix UI](https://www.radix-ui.com)
- [TanStack Query](https://tanstack.com/query) para dados do servidor
- React Hook Form + [Zod](https://zod.dev) nos formulários
- [Playwright](https://playwright.dev) para testes end-to-end

**Backend**

- [Hono](https://hono.dev) com RPC tipado (o frontend chama a API com tipos de ponta a ponta) e OpenAPI
- PostgreSQL com [Drizzle ORM](https://orm.drizzle.team)
- Filas com [BullMQ](https://docs.bullmq.io) e Redis (mensagens do WhatsApp, lembretes, cobranças)
- Testes com `bun test`

**IA**

- [AI SDK](https://ai-sdk.dev) para o agente: tool calling, vários modelos e fallback entre provedores
- Transcrição de áudio do WhatsApp
- Avaliação do agente com pacientes simulados e juiz automático: é open source, dá uma olhada no
  [analu-bench](https://github.com/JulioPeixoto/analu-bench)

**Dia a dia**

- Sentry e OpenTelemetry para saber o que acontece em produção
- GitHub Actions no CI, issues no Linear
- IA no fluxo de desenvolvimento (Claude Code e afins)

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
