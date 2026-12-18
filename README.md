# Desafios para estágio — Analu

A [Analu](https://analu.app) é a secretária de WhatsApp de consultórios e clínicas: conversa
com o paciente, marca, remarca e confirma consultas, e dá à clínica um painel com agenda,
pacientes e financeiro.

Os desafios abaixo saem de problemas que resolvemos no dia a dia. Veja a vaga que combina com
você, escolha **um** desafio e resolva.

## Vagas

Estamos contratando **2 estagiários**. Ninguém espera que você saiba tudo: você vem pra aprender,
com muito feedback e trabalho de verdade.

- **Contratação:** PJ ou bolsa do CNPq(4h)
- **Horário:** totalmente flexível, você organiza com a faculdade
- **Local:** remoto (home office)
- **Residir e estudar** em Aracaju/Sergipe

### Product Engineer Intern

Pra quem abre um app e já pensa "eu faria esse botão diferente".

**O que você vai fazer**

- Desenhar telas e fluxos do painel da clínica no Figma, da ideia ao protótipo
- Transformar esses designs em interface de verdade, em React e Next.js
- Conversar com médicos e secretárias, entender onde eles travam e propor melhorias
- Cuidar dos detalhes: estados de carregamento, erro e vazio, celular, acessibilidade
- Escrever os textos da interface de um jeito que qualquer pessoa entenda

**O que esperamos**

- Noção de design de interface: hierarquia, espaçamento, tipografia
- Figma no básico (frames, componentes, auto layout)
- HTML, CSS e JavaScript ou TypeScript no básico
- Já ter usado React, nem que seja em projeto de faculdade ou pessoal
- Usar IA (Claude e afins) para estudar e programar mais rápido, sabendo revisar o que ela gera

**Diferenciais**

- Portfólio com telas ou projetos que você desenhou
- Ter feito alguma pesquisa ou teste com usuário

**Ferramentas:** Figma, TypeScript, React, Next.js, Tailwind CSS, Radix UI, Claude

**Desafios recomendados:** [Agenda com dropdown](./desafios/agenda-dropdown.md),
[Inbox de conversas](./desafios/inbox-conversas.md) ou
[Editor de nota com template](./desafios/editor-nota.md)

### Software Engineer Intern

Pra quem gosta de entender como as coisas funcionam por baixo e quer mexer com agente de IA
rodando em produção.

**O que você vai fazer**

- Construir funcionalidades de ponta a ponta: banco, API e tela
- Trabalhar no agente que conversa com os pacientes no WhatsApp: ferramentas, regras de segurança e avaliação
- Escrever testes e investigar bugs de produção
- Mexer com filas, integrações e tudo o que acontece quando um paciente manda mensagem

**O que esperamos**

- Lógica de programação sólida e TypeScript (ou JavaScript) no básico
- Noção de API HTTP e banco de dados (SQL no básico)
- Git no dia a dia
- Curiosidade por LLM e agentes: saber o que é um prompt e o que é tool calling ajuda
- Usar IA (Claude e afins) no fluxo de desenvolvimento, sabendo revisar o que ela gera

**Diferenciais**

- Projeto pessoal com LLM (chatbot, agente, automação)
- Postgres, Redis ou filas
- Node.js ou Bun

**Ferramentas:** TypeScript, Bun, Hono, PostgreSQL, Drizzle, Redis, BullMQ, AI SDK, Next.js, Claude

**Desafios recomendados:** qualquer um de [backend](#backend) ou de [IA](#ia). Os de IA são os
mais próximos do dia a dia.

## Desafios

### Backend

- [Motor de disponibilidade de agenda](./desafios/disponibilidade-agenda.md)
- [Contador de janelas de conversa](./desafios/janelas-de-conversa.md)
- [Webhook de WhatsApp idempotente com fila](./desafios/webhook-idempotente.md)
- [Repasse e fechamento mensal](./desafios/repasse-fechamento.md)

### IA

- [RAG com os materiais da clínica](./desafios/rag-materiais-clinica.md)
- [Context engineering do agente](./desafios/context-engineering.md)
- [Mini agente de agendamento com LLM](./desafios/agente-agendamento-llm.md) (hard core)

### Frontend

- [Agenda com dropdown](./desafios/agenda-dropdown.md)
- [Inbox de conversas](./desafios/inbox-conversas.md)
- [Editor de nota com template](./desafios/editor-nota.md)

## Nossa stack

É o que usamos na Analu. Você **não** precisa conhecer tudo, mas usar no desafio seria bom.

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
