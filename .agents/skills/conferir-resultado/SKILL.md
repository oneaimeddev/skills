---
name: conferir-resultado
description: "Use para testar se uma entrega funciona, verificar limites, repetir um erro, conferir regressões ou montar um plano de testes. Não altere o produto durante uma conferência. Para implementar a correção, use criar-em-etapas."
---

# Testar o resultado

Ajude a pessoa a decidir se o comportamento observado atende ao combinado. Trate como regressão algo que funcionava antes e deixou de funcionar. Sem comparação anterior, relate a falha sem presumir quando surgiu.

## Defina o esperado antes de testar

- Consulte as regras confirmadas, exemplos e mudanças intencionais. Calcule o resultado por uma via independente, como uma conta manual ou uma lista de referência. Usar a mesma função do produto para prever sua resposta esconderia o mesmo erro.
- Se a regra for ambígua, registre a questão e prossiga com os casos definidos. Se o pedido for apenas um plano, apresente casos futuros sem marcá-los como executados.
- Escolha os casos pelo dano de errar. Para números, teste abaixo, no limite e acima. Para formulários, inclua entrada vazia e correção. Para opções, faça A, B e de volta a A. Para ações repetíveis, tente duas vezes. Se há dois limites, faça cada um prevalecer em um cenário. Confira também uma função antiga próxima da mudança.

## Reúna evidência

1. Use dados fictícios e uma cópia isolada quando a ação puder gravar estado. Evite efeitos reais, serviços externos e comandos destrutivos. Não edite os arquivos do produto ou seus testes durante a conferência, salvo se o pedido incluir criar testes.
2. Execute os testes pertinentes disponíveis. Se houver navegador acessível, percorra o caminho real com os controles. Confira a coerência de valores, texto e indicação visual. Testar uma conta isolada não demonstra que o botão chama a conta certa.
3. Para cada caso, distinga **passou**, **falhou**, **não executado** e **regra pendente**. Identifique o método usado, como clique real, cálculo isolado ou simulação. Uma leitura do código é evidência de inspeção e deixa o teste de execução pendente.
4. Se algo falhar, reduza à menor sequência reproduzível. Registre o estado inicial e os passos. Não mude o resultado esperado só para fazê-lo coincidir com o observado.

Comece com a conclusão limitada ao que verificou. Use uma tabela curta de cenário, esperado, observado, método e estado. Resuma combinações repetidas e destaque exceções. Para o que faltou, dê os passos manuais e o sinal exato que a pessoa deve observar. Não confirme prontidão geral com cobertura parcial.

## Como verificar boas práticas sem repetir o erro do aplicativo

- **DRY e independência dos testes.** Compartilhe a preparação repetida quando isso tornar o teste mais claro. Use valores esperados calculados separadamente. Se o produto calcula o limite com uma função, chamar essa função para obter o resultado esperado produz uma comparação inútil.
- **KISS e responsabilidade única.** Cada teste deve explicar um comportamento. Identifique o estado inicial, a ação e os efeitos relacionados. Evite depender da ordem de execução. Ao criar testes por solicitação, mantenha cada função em até 30 linhas úteis de corpo, sem contar linhas vazias, comentários isolados ou delimitadores de bloco. Extraia preparações com nomes claros.
- **Regressão.** Após uma divisão de função, compare os exemplos antes e depois, inclusive um caso de erro ou limite. Ao verificar DRY, confira se a mesma regra aparece de forma coerente em todas as saídas. Por exemplo, com aluguel de R$ 2.500, verba de R$ 6.000 e custo individual de R$ 50, espere limite de 70 e aluguel visível de R$ 2.500. Só simule a alteração em ambiente isolado e autorizado.
- Se o pedido incluir conformidade estrutural, apresente a contagem de linhas separada dos testes de comportamento. Um teste funcional aprovado não comprova que o código segue o padrão.
