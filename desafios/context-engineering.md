# Context engineering do agente

## Contexto

A cada mensagem do paciente, o agente da Analu precisa decidir o que responder. Para isso o
modelo recebe um **contexto**: as instruções, os dados da clínica, as consultas do paciente, o
histórico da conversa e o resultado das ferramentas.

Mandar tudo é caro, lento e, por incrível que pareça, deixa o agente **pior**: ele se perde em
mensagem velha, confunde datas e repete coisa que já fez. Mandar pouco faz ele esquecer o que o
paciente acabou de dizer.

Seu trabalho é construir a função que monta esse contexto e **provar com números** que ela é
melhor do que mandar tudo.

## O que o agente precisa saber

Dados da clínica (fictícios):

- nome, endereço, fuso horário, horário de funcionamento
- serviços (nome, duração, preço), profissionais e quais serviços cada um atende
- convênios aceitos
- datas bloqueadas (feriados, férias)

Dados da conversa:

- histórico de mensagens (paciente, agente, equipe), que pode ter **centenas** de mensagens e
  meses de idade
- mensagens encaminhadas e transcrições de áudio
- consultas futuras do paciente
- resultados de ferramentas já chamadas na conversa (ex.: lista de horários livres)

## Problemas que sua montagem precisa resolver

1. **Histórico longo:** quando o paciente volta depois de mais de 24h sem mensagem, a conversa
   recomeça: o que foi dito antes da pausa não vale mais
2. **Datas relativas:** "quinta que vem", "amanhã de manhã" só funcionam se o modelo souber
   que dia é hoje, no fuso da clínica
3. **Resultado de ferramenta verboso:** uma lista com 200 horários livres não precisa ir inteira
4. **Ação já feita:** depois de marcar, o paciente diz "obrigado" e o agente não pode marcar de novo
5. **Custo:** a parte que não muda entre mensagens (instruções, dados da clínica) deve vir
   primeiro, para aproveitar o cache de prompt do provedor
6. **Orçamento:** o contexto tem um limite de tokens configurável e nunca passa dele

## Entregáveis

- [ ] Uma função pura `buildContext(clinic, conversation, now, budget)` → mensagens prontas pro
      modelo (system + histórico)
- [ ] Uma versão **ingênua** para comparar: manda tudo, sem tratamento
- [ ] Agente simples com pelo menos `listar_horarios` e `marcar_consulta`, que roda com as duas
      versões
- [ ] Gerador de conversas fictícias, incluindo conversas longas, com pausa de dias e com
      consulta já marcada
- [ ] **Conjunto de avaliação** com pelo menos 20 situações e o resultado esperado. Exemplos:
  - conversa de 300 mensagens, paciente pede horário → agente oferece horário certo
  - paciente volta depois de 3 dias → agente não usa o que foi combinado antes da pausa
  - "quinta que vem às 10h" numa terça → marca no dia certo
  - "obrigado" depois de marcar → nenhuma ferramenta chamada
- [ ] Relatório comparando ingênua x sua versão: acertos, tokens de entrada, custo e latência
- [ ] Testes unitários da `buildContext` (sem chamar LLM): corte por pausa, orçamento, ordem
      das seções

## Bônus

- [ ] Resumo do histórico antigo em vez de cortar (e mostrar se ajudou ou atrapalhou)
- [ ] Ablação: tirar uma seção de cada vez e medir o impacto no acerto
- [ ] Medir quanto do contexto veio do cache do provedor
- [ ] Classificador de escopo com um modelo pequeno e barato antes do modelo principal

## Hard core

- [ ] Rodar a avaliação várias vezes e mostrar a variação: a diferença entre as versões é real
      ou é sorte?
- [ ] Mesma avaliação com dois modelos diferentes: a melhor montagem para um é a melhor para o outro?

## O que avaliamos

- Clareza sobre o que entra no contexto, em que ordem e por quê
- `buildContext` testável e sem efeito colateral
- Rigor da comparação (mesmas situações, várias execuções, números honestos)
- Atenção a custo e latência
