# Repasse e fechamento mensal

## Contexto

Numa clínica com vários profissionais, o paciente paga à clínica e a clínica repassa a cada
profissional a parte dele. No fim do mês, a clínica **fecha** o mês: os valores ficam congelados e
viram o extrato que o profissional recebe.

O problema aparece quando o dinheiro não se comporta: paciente que paga em duas vezes, pagamento
estornado depois do fechamento, profissional cuja regra mudou no meio do mês.

## Regras

**Cobrança:** o que o paciente deve por um atendimento. Tem valor total, profissional e serviço.

**Recebimento:** um pagamento (total ou parcial) de uma cobrança, com data. Pode ser **estornado**
depois, com data do estorno.

**Regra de repasse** do profissional:

- **Percentual** sobre o que foi recebido (ex.: 40%), ou
- **Valor fixo** por atendimento (ex.: R$ 80,00). Se a cobrança foi paga só em parte, o fixo é
  proporcional ao que entrou
- Exceções por serviço (ex.: 40% no geral, mas 60% em "Procedimento")
- A regra vale do jeito que estava **quando a cobrança foi criada**. Mudar a regra depois não
  muda cobranças antigas.

**Fechamento:**

- Meses fecham em ordem: não dá para fechar março com fevereiro aberto
- Só fecha mês que já terminou
- Depois de fechado, **nenhum valor daquele mês muda**
- Recebimento ou estorno com data num mês fechado entra no primeiro mês aberto, como ajuste
- Se o ajuste deixar o profissional devendo (saldo negativo), o saldo passa para o mês seguinte

**Dinheiro:** sempre em centavos (inteiros). Arredondamento meio para cima, e documente onde ele acontece.

## Entregáveis

- [ ] API para cadastrar profissionais, regras, cobranças, recebimentos e estornos
- [ ] `GET /payouts/:month` → prévia do repasse de cada profissional no mês (enquanto aberto)
- [ ] `POST /payouts/:month/close` → fecha o mês, ou recusa dizendo o motivo
- [ ] `GET /payouts/:month/professionals/:id` → extrato: cobranças, valores e total
- [ ] Testes cobrindo:
  - percentual e fixo, com cobrança paga inteira e em parte
  - exceção por serviço
  - regra alterada depois da cobrança criada
  - estorno antes e depois do fechamento
  - saldo negativo passando para o mês seguinte
  - tentativa de fechar fora de ordem ou mês não terminado

## Bônus

- [ ] Convênio: o atendimento é pago pelo plano de saúde semanas depois, e o repasse só conta
      quando o convênio paga
- [ ] Exportar o extrato em PDF ou CSV
- [ ] Reabrir o último mês fechado (com registro de quem reabriu e por quê)

## Hard core

- [ ] Prove com um teste baseado em propriedades (ex.: fast-check) que, para qualquer sequência
      de recebimentos e estornos, a soma dos extratos de todos os meses é igual ao que o
      profissional deveria receber no total

## O que avaliamos

- Dinheiro em inteiros e arredondamento consciente
- Imutabilidade depois do fechamento
- Modelagem dos dados (o que é guardado e o que é calculado)
- Testes que contam a história das regras
