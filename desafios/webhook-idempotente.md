# Webhook de WhatsApp idempotente com fila

## Contexto

Cada mensagem que o paciente manda no WhatsApp chega até nós por um **webhook**: o provedor faz um
`POST` no nosso servidor. Só que o provedor:

- pode mandar a **mesma mensagem mais de uma vez**
- espera resposta rápida (se demorarmos, ele reenvia)
- às vezes fica fora do ar quando tentamos responder

E o paciente costuma mandar várias mensagens seguidas: "oi", "tudo bem?", "queria marcar uma
consulta". Responder três vezes fica estranho.

Seu trabalho é receber essas mensagens, processar cada uma **exatamente uma vez** e responder sem
duplicar.

## O provedor (simulado)

Você vai construir também um **provedor falso**, um servidor separado que:

1. Dispara webhooks no seu servidor com o formato abaixo
2. Às vezes reenvia o mesmo webhook (configurável, ex.: 20% das vezes)
3. Expõe `POST /messages` para você enviar respostas, e falha em parte delas
   (configurável, ex.: 10% com HTTP 500)
4. Guarda tudo o que recebeu em `POST /messages`, para conferir se houve resposta duplicada

```json
{
  "event": "message.received",
  "message": {
    "id": "wamid.ABC123",
    "from": "+5511900000001",
    "to": "+5511900009999",
    "text": "queria marcar uma consulta",
    "timestamp": "2027-03-01T09:00:00-03:00"
  }
}
```

## Entregáveis

- [ ] `POST /webhook`: valida o payload, coloca na fila e responde `200` rápido (sem processar ali)
- [ ] Fila com worker (BullMQ + Redis, ou outra; justifique)
- [ ] Mensagem com o mesmo `id` é processada **uma vez só**, mesmo chegando duas vezes ao mesmo tempo
- [ ] O worker salva a mensagem no banco e responde ao paciente (a resposta pode ser fixa, tipo
      "Recebemos sua mensagem!")
- [ ] Falha ao responder → tenta de novo com backoff, **sem** mandar duas respostas quando a
      primeira tentativa na verdade deu certo
- [ ] `docker compose up` sobe tudo (seu servidor, provedor falso, Redis, banco)
- [ ] Teste que dispara 1.000 webhooks com reenvios e falhas e, no final, confere:
      cada mensagem salva uma vez e cada mensagem respondida uma vez

## Bônus

- [ ] **Agrupamento (debounce):** mensagens do mesmo paciente com menos de N segundos de
      intervalo geram uma resposta só
- [ ] Assinatura do webhook: o provedor assina o corpo com HMAC e você rejeita o que não bate
- [ ] Dead letter: mensagem que falhou todas as tentativas vai para um lugar onde dá para ver e reprocessar
- [ ] Indicador de "digitando..." enquanto processa, sem que uma falha nele derrube o job

## Hard core

- [ ] Ordem: mensagens do mesmo paciente são processadas na ordem em que foram enviadas, mesmo com
      vários workers em paralelo
- [ ] Explique no README o que acontece se o worker morrer **depois** de enviar a resposta e
      **antes** de marcar como enviada, e como seu sistema lida com isso

## O que avaliamos

- Idempotência de verdade (não só "na maioria das vezes")
- Entendimento de falhas parciais e retries
- Testes que provam o comportamento sob reenvio e concorrência
- Facilidade de rodar o projeto
