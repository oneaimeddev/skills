---
name: planejar-produto
description: "Use para definir requisitos, esclarecer pedidos vagos, priorizar a primeira versão ou combinar critérios de aceitação antes de programar. Não acione para executar uma mudança já definida."
---

# Planejar a primeira versão

Ajude quem entende do trabalho a decidir o que o aplicativo deve fazer. Use português simples e preserve os termos da pessoa. Para um pedido de planejamento, entregue a proposta na conversa sem alterar arquivos.

## Descubra a decisão

- Consulte primeiro o pedido, os exemplos e as instruções disponíveis. Se já existe um projeto, confira o comportamento relevante antes de propor algo novo.
- Descreva quem vai usar, em qual situação e qual ação essa pessoa consegue tomar ao final. Se ouvir “quero um painel”, descubra qual decisão depende dele.
- Faça apenas as perguntas que mudam o resultado, o acesso aos dados ou o custo de uma escolha difícil de desfazer. Agrupe as mais importantes. Ofereça alternativas com consequências concretas. Para escolhas reversíveis, avance com uma hipótese identificada.
- Se duas regras entrarem em conflito, mostre um caso em que elas produzem respostas diferentes. Deixe a decisão em aberto até a pessoa resolver. Não trate a implementação atual como regra aprovada.

## Defina o que conta como pronto

1. Delimite o menor fluxo útil, da entrada até a resposta visível. Separe o essencial do que pode esperar. Identifique unidade, arredondamento, limites e prioridade das regras quando afetarem a decisão.
2. Dê a cada regra importante uma identificação curta, como R1. Para cada uma, registre um exemplo com entrada, ação e resposta observável. Calcule o valor de referência de forma independente. Se faltar uma decisão, marque o resultado como pendente.
3. Cubra o caso comum e o caso que mais pode enganar a pessoa. Em uma mudança, acrescente um exemplo do que deve continuar igual. Se houver dados pessoais, pergunte se é possível cumprir o objetivo com menos dados ou uma amostra fictícia.

Entregue objetivo em uma frase, escopo, regras com exemplos e pendências relevantes. Feche com um pedido pronto para colar que contenha as decisões confirmadas, o que preservar e como conferir. Se uma questão bloquear parte do trabalho, limite o pedido à parte definida. Só passe à execução se ela também foi solicitada.

## Escolha o escopo mais simples que atenda ao pedido

- **KISS e YAGNI.** Proponha o caminho mais simples que cubra as regras de hoje. Deixe extensões imaginadas para depois. Se uma página local atende ao pedido, não introduza cadastro, servidor ou armazenamento sem uma razão concreta.
- **DRY.** Identifique quais saídas dependem da mesma decisão. Se o aluguel aparecer na conta e no resumo, defina uma única fonte para o preço e um teste em que os dois mudem juntos. Não junte regras independentes só porque hoje têm o mesmo valor.
- **Responsabilidade única.** Descreva separadamente a decisão, os dados necessários e o que a tela deve mostrar. Para cada regra importante, formule um resultado que possa ser conferido sem consultar a implementação.
- No pedido de implementação, inclua funções de até 30 linhas de corpo útil, nomes que mostrem intenção e unidade, e preservação dos testes válidos. Apresente essas escolhas como convenções de engenharia do kit. Não peça à pessoa decisões técnicas que você pode resolver com o contexto.
