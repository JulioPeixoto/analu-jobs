# Agenda com dropdown

## Contexto

Uma clínica precisa ver a agenda da semana e agir sobre cada consulta sem sair da tela.
Cada consulta tem um menu de ações, e as ações que valem dependem do status dela e de o
horário já ter passado ou não.

## Entregáveis

- [ ] Tela de agenda semanal com botões de semana anterior, próxima semana e "Hoje"
- [ ] Faixa com os 7 dias da semana e a quantidade de consultas de cada dia; clicar num dia lista as consultas dele
- [ ] Dropdown de **profissional** ("Todos" ou um profissional)
- [ ] Dropdown de **status**: Todos, Aguardando confirmação, Confirmadas, Realizadas, Canceladas, Não compareceu
- [ ] Busca de paciente pelo nome dentro do dia selecionado
- [ ] Em cada consulta, um **menu de ações (⋯)** que segue as regras abaixo
- [ ] Dados mockados (JSON ou uma API fake) com pelo menos 2 profissionais e 30 consultas, todos fictícios
- [ ] Testes das regras do menu

### Regras do menu de ações

| Ação           | Habilitada quando                                              |
|----------------|----------------------------------------------------------------|
| Confirmar      | status é "Aguardando confirmação" e o horário ainda não passou |
| Remarcar       | status não é "Cancelada" nem "Realizada"                       |
| Cancelar       | status não é "Cancelada" nem "Realizada"                       |
| Realizada      | o horário já passou e o status é "Aguardando" ou "Confirmada"  |
| Não compareceu | o horário já passou e o status é "Aguardando" ou "Confirmada"  |

Uma ação desabilitada aparece no menu, mas não pode ser escolhida. Escolher uma ação muda o
status da consulta na tela.

## Regra principal

O **menu de ações tem que ser feito do zero**, sem Radix, shadcn, Headless UI nem outra biblioteca
de dropdown. Os filtros podem usar `<select>` nativo ou biblioteca.

O menu precisa:

- abrir e fechar com clique, Enter, Espaço e Esc
- navegar pelos itens com as setas, pulando os desabilitados
- fechar ao clicar fora e devolver o foco para o botão ⋯
- seguir o padrão [Menu Button do WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/)
- não ser cortado quando a consulta está no fim da lista ou na borda da tela

## Bônus

- [ ] Filtros e dia selecionado guardados na URL (recarregar a página mantém a tela)
- [ ] Remarcar abre um modal para escolher nova data e horário
- [ ] Cancelar pede confirmação
- [ ] Layout que funciona bem no celular
- [ ] Atualização otimista com uma API fake que às vezes falha (e desfaz a mudança)

## Hard core

- [ ] Fuso horário: a clínica fica em `America/Sao_Paulo` e o navegador pode estar em outro fuso
- [ ] Teste end-to-end (Playwright) usando só o teclado

## O que avaliamos

- Acessibilidade e comportamento do dropdown (é o centro do desafio)
- Regras de negócio isoladas da interface e cobertas por testes
- Organização dos componentes e do estado (filtros, seleção, mutações)
- README explicando como rodar e as decisões tomadas
- Histórico de commits
