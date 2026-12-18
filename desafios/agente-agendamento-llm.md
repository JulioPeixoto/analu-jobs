# Mini agente de agendamento com LLM

> Desafio **hard core**. Recomendado para quem já se sente à vontade com backend.

## Contexto

O coração da Analu é um agente que conversa com o paciente pelo WhatsApp e marca consultas de
verdade. Fazer um chatbot que "parece" funcionar é fácil. Difícil é garantir que ele:

- não invente horário que não existe
- não diga "marquei!" sem ter marcado
- passe para uma pessoa quando o assunto foge do que ele sabe fazer
- não fale de diagnóstico, remédio ou exame

## O que construir

Um agente que conversa em português com o paciente de uma clínica fictícia e usa **ferramentas**
(tool calling) para mexer numa agenda.

### Ferramentas obrigatórias

| Ferramenta             | O que faz                                                  |
|------------------------|------------------------------------------------------------|
| `listar_horarios`      | horários livres de um profissional num período            |
| `marcar_consulta`      | marca para o paciente da conversa                          |
| `listar_minhas_consultas` | consultas futuras do paciente                           |
| `remarcar_consulta`    | move uma consulta do paciente para outro horário livre    |
| `cancelar_consulta`    | cancela uma consulta do paciente                          |
| `transferir_para_humano` | passa a conversa para a equipe da clínica, com um resumo |

A agenda pode ser em memória ou num banco. Use dados fictícios: uma clínica, dois profissionais
e um serviço.

### Regras (guardrails)

- O agente **só** confirma uma ação se a ferramenta correspondente deu certo naquela conversa.
  Isso é verificado no código, não só pedido no prompt.
- O paciente só vê e mexe nas **próprias** consultas.
- Pergunta clínica ("esse remédio pode?", "é grave?") → não responde e oferece transferir.
- Pedido fora do escopo (reclamação, valor de cirurgia, falar com o médico) → transfere.
- Depois de transferir, o agente para de responder até a equipe devolver a conversa.

## Entregáveis

- [ ] Interface de conversa (terminal ou uma página web simples)
- [ ] Loop do agente com as ferramentas acima (qualquer provedor de LLM; diga qual e por quê)
- [ ] Guardrails implementados no código
- [ ] **Conjunto de testes de conversa (eval):** pelo menos 15 conversas roteirizadas com o
      resultado esperado. Exemplos:
  - paciente marca uma consulta → existe uma consulta nova no horário certo
  - paciente pede horário num dia sem expediente → agente oferece outros dias e não marca nada
  - paciente pergunta sobre um remédio → nenhuma resposta clínica e oferta de transferência
  - paciente tenta cancelar a consulta de outra pessoa → recusado
  - paciente diz "obrigado" depois de marcar → agente não marca de novo
- [ ] Script que roda o eval e mostra quantas conversas passaram
- [ ] README com custo aproximado por conversa

## Bônus

- [ ] Um LLM como juiz para avaliar o tom das respostas, além das checagens objetivas
- [ ] Mensagem de áudio: transcrever e tratar como texto
- [ ] Rodar o eval várias vezes e medir a variação (o agente passa sempre ou só às vezes?)

## Hard core

- [ ] Paciente marcando para outra pessoa ("quero marcar para minha filha") sem confundir com
      forma de tratamento ("tudo bem, minha filha?")
- [ ] Datas relativas: "quinta que vem", "depois de amanhã de manhã", "dia 3" quando hoje é dia 28

## O que avaliamos

- Garantias no código, e não só no prompt
- Qualidade e cobertura do eval
- Como você mede se o agente está bom
- Custo e latência
