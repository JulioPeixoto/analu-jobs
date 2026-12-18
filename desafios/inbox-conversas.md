# Inbox de conversas

## Contexto

O agente da Analu responde os pacientes sozinho, mas a equipe da clínica precisa acompanhar as
conversas e, às vezes, **assumir** uma delas: o paciente quer falar com alguém, o assunto é
delicado, o agente pediu ajuda. Quando a pessoa termina, devolve a conversa para o agente.

Seu trabalho é construir a tela onde a equipe faz isso.

## Entregáveis

- [ ] Lista de conversas à esquerda: nome do paciente, última mensagem, horário e contador de
      não lidas
- [ ] Ordenação pela mensagem mais recente
- [ ] Filtros em abas: **Todas**, **Com a equipe** e **Com o agente**
- [ ] Conversa aberta à direita, com balões diferentes para paciente, agente e equipe
- [ ] Botão **Assumir conversa**: a conversa passa para a equipe e o campo de texto é liberado
- [ ] Botão **Devolver ao agente**: o campo de texto volta a ficar bloqueado
- [ ] Enquanto a conversa está com o agente, a equipe só lê
- [ ] Envio **otimista**: a mensagem aparece na hora como "enviando" e vira "enviada" ou
      "falhou — tentar de novo"
- [ ] API fake (MSW, json-server ou um servidor simples) que:
  - gera mensagens novas de pacientes de tempos em tempos
  - falha em parte dos envios (ex.: 15%)
- [ ] Mensagens novas aparecem sem recarregar a página (polling, SSE ou WebSocket; justifique)
- [ ] Testes do fluxo assumir → responder → devolver

## Detalhes que fazem diferença

- Chegou mensagem nova numa conversa que não está aberta → ela sobe na lista e ganha o contador
- Chegou mensagem nova na conversa aberta → rola para baixo **só se** a pessoa já estava no fim
  (se ela subiu para ler o histórico, não arranque ela de lá)
- Duas pessoas da equipe não podem assumir a mesma conversa (a API fake recusa a segunda)
- Lista com 500 conversas não pode travar

## Bônus

- [ ] Busca por nome ou telefone
- [ ] Indicador de "o agente está digitando..."
- [ ] Separadores de dia ("Hoje", "Ontem", "12 de março")
- [ ] Layout no celular: lista e conversa em telas separadas
- [ ] Rascunho por conversa: trocar de conversa não perde o que estava sendo escrito

## Hard core

- [ ] Paginação do histórico para cima (carregar mensagens antigas sem a tela pular)
- [ ] Funcionar com a conexão caindo e voltando, sem perder nem duplicar mensagens

## O que avaliamos

- Gerenciamento de estado (servidor x local) e cache
- Atualização otimista e tratamento de falha
- Experiência de uso nos detalhes acima
- Acessibilidade (navegação por teclado, leitores de tela anunciando mensagem nova)
