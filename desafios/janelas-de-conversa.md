# Contador de janelas de conversa

## Contexto

O plano de cada clínica inclui uma cota de **janelas de conversa** por mês. Passou da cota, cada
janela a mais é cobrada. Contar errado significa cobrar a mais (cliente bravo) ou a menos
(prejuízo). Por isso a regra precisa ser exata.

## Regras

**Janela de conversa** é o período que começa quando o **paciente** escreve e a mensagem anterior
**dele** naquela conversa tem mais de 24h, ou não existe.

- Mensagem da clínica (resposta, lembrete de consulta) **não** abre janela.
- A resposta do paciente a um lembrete abre janela, se ele não escrevia havia mais de 24h.
- Cada conversa é de um paciente com uma clínica.
- A janela conta no mês em que foi aberta, no fuso da clínica.

**Cota e excedente**

- Cada clínica tem uma cota mensal: `quotaPerProfessional × número de profissionais`
  (ex.: 100 janelas × 3 profissionais = 300 janelas).
- Cada janela além da cota custa um valor fixo (ex.: R$ 0,50).
- Valores sempre em **centavos** (inteiros).

## Entrada

Um arquivo JSON (ou CSV) com mensagens, fora de ordem:

```json
[
  { "id": "m1", "clinicId": "c1", "patientPhone": "+5511900000001", "from": "patient", "sentAt": "2027-03-01T09:00:00-03:00" },
  { "id": "m2", "clinicId": "c1", "patientPhone": "+5511900000001", "from": "clinic",  "sentAt": "2027-03-01T09:01:00-03:00" },
  { "id": "m3", "clinicId": "c1", "patientPhone": "+5511900000001", "from": "patient", "sentAt": "2027-03-02T10:00:00-03:00" }
]
```

E as clínicas:

```json
[{ "id": "c1", "timezone": "America/Sao_Paulo", "professionals": 3, "quotaPerProfessional": 100, "overageCents": 50 }]
```

## Saída

Por clínica e mês: janelas abertas, cota, janelas excedentes e valor do excedente.

```json
{ "clinicId": "c1", "month": "2027-03", "windows": 312, "quota": 300, "overage": 12, "overageCents": 600 }
```

## Entregáveis

- [ ] CLI ou API que recebe as mensagens e devolve o relatório
- [ ] Testes cobrindo:
  - primeira mensagem do paciente na conversa
  - paciente escrevendo de novo com 23h59 e com 24h01 de intervalo
  - resposta a um lembrete da clínica
  - janela aberta às 23h do dia 31, no fuso da clínica
  - mensagens chegando fora de ordem
  - mensagem duplicada (mesmo `id`)
- [ ] Gerador de dados fictícios para testar com volume (ex.: 1 milhão de mensagens)

## Bônus

- [ ] **Retomada de conversa:** quando o paciente volta depois de mais de 24h sem **nenhuma**
      mensagem na conversa (dele ou da clínica), a conversa recomeça. Se estava com um atendente
      humano, volta para o robô. Marque cada janela como retomada ou não.
- [ ] Processamento em streaming: ler o arquivo sem carregar tudo na memória
- [ ] Profissionais mudando no meio do mês (a cota usa o maior número do mês? o do último dia?
      Escolha, justifique no README e teste)

## Hard core

- [ ] Versão incremental: as mensagens chegam uma a uma (fila ou endpoint) e o contador fica
      sempre atualizado, sem reprocessar o histórico

## O que avaliamos

- A regra exata, principalmente nas bordas das 24h e da virada de mês
- Uso de inteiros para dinheiro
- Clareza dos testes (alguém lê o teste e entende a regra?)
- Desempenho com volume grande
