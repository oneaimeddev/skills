---
name: criar-em-etapas
description: "Use para implementar uma entrega, adicionar comportamento ou corrigir um defeito em software ou automação. Não acione para pedidos exclusivos de análise, planejamento, teste ou revisão."
---

# Construir em etapas

Conclua a mudança solicitada e verifique o resultado. Respeite pausas pedidas pela pessoa. Adapte linguagem, ferramentas e modo de execução ao projeto encontrado.

## Antes da alteração

- Leia instruções e alterações locais. Encontre o ponto de entrada, os consumidores afetados e os comandos reais do projeto. Não presuma navegador, servidor, banco, sistema operacional ou linguagem.
- Defina um resultado observável e um contrato a preservar. Se faltar uma decisão essencial, explique o impacto e pergunte. Continue o trabalho independente.
- Para defeitos, tente reproduzir com um caso mínimo e registre esperado e observado. Se houver infraestrutura adequada, crie um teste de regressão e confira se a falha tem a causa prevista. Separe falhas de ambiente.

## Implementação

1. Implemente a menor mudança completa que atenda ao pedido. Siga as convenções existentes, preserve edições alheias e evite dependências especulativas (KISS e YAGNI).
2. Localize a origem das regras antes de duplicá-las (DRY). Derive saídas relacionadas da mesma decisão. Mantenha os resultados esperados dos testes independentes. Separe decisões de operações externas, use nomes explícitos e informe unidades quando necessário.
3. Valide limites na entrada antes de efeitos difíceis de desfazer. Use retornos antecipados quando simplificarem o fluxo. Trate falhas sem ocultar a causa nem expor dados sensíveis. Para operações repetíveis, verifique se uma nova tentativa pode duplicar efeitos. Para interfaces humanas, preserve navegação por teclado, rótulos e mensagens acessíveis.
4. Restrinja efeitos ao escopo autorizado. Não deduza permissão para publicar, enviar mensagens, apagar dados ou alterar ambientes reais a partir de uma tarefa local.

## Limite de 30 linhas

Para funções, métodos e funções anônimas novos ou alterados, use até 30 linhas úteis de corpo após a formatação normal. Conte continuações de expressões e condições. Ignore assinatura, linhas vazias, comentários isolados e delimitadores de bloco isolados. Exclua código gerado e dependências de terceiros. Se o projeto já tem um verificador, use-o e explique diferenças de critério relevantes.

Extraia responsabilidades com nomes claros. Não compacte instruções, apague explicações ou crie partes arbitrárias para atingir a métrica. Se um contrato ou padrão obrigatório impedir a adequação, identifique a função, a contagem e o impedimento. Informe o método usado ou marque a contagem como não verificada.

## Verificação

Execute as verificações pertinentes disponíveis, da unidade modificada ao fluxo afetado. Confira o resultado pelo ponto de entrada real quando possível. Se uma execução não estiver disponível, teste a parte acessível e descreva o que ficou pendente. Revise as diferenças, corrija desvios e repita os testes relevantes. Não enfraqueça testes para encobrir falhas.

Resuma o que mudou, como usar, evidências, maior função verificada e limites restantes. Diferencie simulação, inspeção e execução real.
