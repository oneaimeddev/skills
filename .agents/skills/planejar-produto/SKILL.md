---
name: planejar-produto
description: "Use para esclarecer uma ideia, definir escopo, requisitos e critérios de aceitação de um produto, processo ou alteração técnica antes de implementar. Dispense para tarefas já especificadas que só exigem execução."
---

# Planejar uma mudança

Entregue um plano na conversa. Só escreva arquivos ou avance para implementação quando o pedido também incluir essas ações. Use a linguagem da pessoa e explique termos técnicos pela consequência prática.

## Descubra o que precisa mudar

1. Consulte o pedido, as instruções do projeto e as evidências existentes. Identifique quem ou o que consome o resultado, o evento que inicia o fluxo e o efeito observável desejado. Pode ser uma pessoa, uma integração ou uma rotina automática.
2. Distinga comportamento atual, requisito confirmado e hipótese. Em projeto existente, identifique o que precisa permanecer compatível. Não transforme uma limitação acidental em regra de negócio.
3. Pergunte apenas sobre decisões que alteram o resultado, a autorização, o custo ou a reversibilidade. Quando duas interpretações forem plausíveis, mostre uma entrada que gere respostas diferentes e a consequência de cada escolha. Avance nas partes independentes.
4. Delimite uma entrega utilizável de ponta a ponta. Aplique KISS e YAGNI ao separar necessidades atuais de extensões hipotéticas. Evite escolher tecnologias antes de conhecer as restrições.

## Torne as regras verificáveis

- Registre entradas, unidades, pré-condições, saída e efeitos permitidos apenas quando relevantes. Explicite prioridades entre regras concorrentes. Para integrações, considere contratos, repetição e falha parcial. Para dados, investigue ausência, duplicação e sensibilidade quando aplicável.
- Dê identificadores curtos às regras importantes. Para cada uma, descreva um cenário com estado inicial, ação e resultado esperado independente da implementação. Inclua o caso mais propenso a erro e, em mudanças, um comportamento a preservar.
- Aplique DRY identificando consumidores da mesma decisão. Não una políticas independentes por coincidência de valores. Separe a regra de como o resultado chega ao consumidor.

Entregue objetivo, escopo, critérios, pendências decisivas e um pedido pronto para executar a parte definida. Para código novo ou alterado, indique a convenção do kit de até 30 linhas úteis por função, responsabilidades claras e testes pertinentes. Não invente requisitos para preencher o formato.
