# Editor de nota com template

## Contexto

Depois de atender, o profissional escreve uma nota sobre o atendimento. Cada clínica tem seu
jeito de organizar essa nota, então ela é montada a partir de um **template** com seções
(ex.: "Queixa principal", "História", "Conduta").

A nota fica em **rascunho** enquanto o profissional escreve. Quando ele **assina**, a nota não pode
mais ser editada.

> Use apenas texto fictício. Não coloque informação de nenhum paciente real.

## Regras

- Um **template** tem nome e uma lista ordenada de seções. Cada seção tem título, texto de ajuda
  (placeholder) e se é obrigatória ou não.
- Ao criar uma nota, o profissional escolhe um template e as seções aparecem vazias.
- O rascunho salva sozinho (**autosave**), sem botão de salvar.
- Só dá para assinar se todas as seções obrigatórias estiverem preenchidas.
- Depois de assinada, a nota vira só leitura e mostra quem assinou e quando.

## Entregáveis

- [ ] Tela de templates: criar, editar, reordenar seções (arrastar ou botões subir/descer) e excluir
- [ ] Tela da nota: escolher template, preencher as seções e assinar
- [ ] Autosave com indicador de estado: "Salvando…", "Salvo às 14:32", "Sem conexão — salvo localmente"
- [ ] Não salvar a cada tecla: agrupe as mudanças (debounce) e explique o tempo escolhido
- [ ] Botão **Assinar** desabilitado com explicação de quais seções faltam
- [ ] Confirmação antes de assinar ("Depois de assinada, a nota não pode ser editada")
- [ ] Nota assinada em modo leitura
- [ ] API fake que às vezes demora e às vezes falha
- [ ] Testes de: autosave, bloqueio de assinatura com seção obrigatória vazia e modo leitura

## Detalhes que fazem diferença

- Fechar a aba com alteração não salva → avisar antes
- Editar o template **não** muda notas que já foram criadas com ele
- Se o salvamento falhar, nada do que foi digitado pode se perder

## Bônus

- [ ] Editor de texto rico simples (negrito, lista) em cada seção
- [ ] Textos padrão: trechos prontos que o profissional insere com um atalho (ex.: digitar `/`)
- [ ] Mesma nota aberta em duas abas: avisar que há uma versão mais nova
- [ ] Exportar a nota assinada em PDF

## Hard core

- [ ] Funcionar offline: escrever sem internet e sincronizar quando voltar, resolvendo conflito
      se a mesma nota foi editada em outro lugar

## O que avaliamos

- Confiabilidade do autosave (nada se perde)
- Feedback claro para o usuário em cada estado
- Modelagem do template e da nota
- Testes dos fluxos importantes
