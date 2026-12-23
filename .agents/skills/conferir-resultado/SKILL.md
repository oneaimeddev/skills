---
name: conferir-resultado
description: "Use para verificar comportamento, reproduzir falhas, detectar regressões ou preparar cenários de teste. Durante uma conferência não modifique o produto. Criar testes requer pedido correspondente."
---

# Testar o resultado

Se a pessoa pedir apenas um plano, apresente cenários não executados. Em uma conferência, preserve arquivos do produto e testes existentes. Se também houver pedido de correção, registre a falha antes de proceder à mudança.

## Construa uma referência independente

1. Leia critérios, contratos e mudanças intencionais. Determine o resultado esperado antes de consultar a saída. Use uma referência independente, uma propriedade verificável ou um exemplo confirmado. Não chame a própria rotina em teste para prever seu resultado.
2. Se a regra for ambígua, marque a pendência e avance nos casos definidos. Escolha os cenários pelo risco. Priorize o caminho principal, o limite que pode alterar a resposta e um comportamento antigo próximo. Só chame uma falha de regressão se houver evidência de que o comportamento anterior funcionava.
3. Aplique apenas as técnicas relevantes. Para limites ordenados, teste antes, no limite e depois. Para estado, volte à configuração inicial. Para ações repetidas, confira efeitos duplicados. Para transformação de dados, confira perdas, duplicatas e entradas ausentes. Para regras concorrentes, faça cada uma prevalecer em um caso.

## Escolha a evidência conforme o projeto

- **Biblioteca ou API.** Compare resultados e erros com o contrato, incluindo compatibilidade dos consumidores afetados.
- **Comando, script ou automação.** Confira entradas, saídas, código de término, artefatos e efeitos após repetição ou falha parcial.
- **Interface humana.** Percorra os controles reais quando disponíveis. Verifique coerência entre a ação, o estado e a informação exibida.
- **Processamento assíncrono.** Observe o estado final com limite de espera razoável. Separe atraso, falha e resultado ainda desconhecido.

Use dados fictícios e ambiente isolado para efeitos persistentes. Não realize operações reais sem autorização. Após refatorar, compare os mesmos cenários antes e depois. Se criar testes, mantenha cada um focado em um comportamento, independente da ordem e com até 30 linhas úteis por função. Compartilhe apenas preparações que melhorem a leitura (DRY e KISS).

Relate cenário, esperado, observado, método e estado (passou, falhou, não executado ou regra pendente). Não registre inspeção como execução. Para falhas, dê o estado inicial e os passos mínimos de reprodução. Para lacunas, indique como conferir e qual sinal observar. Separe avaliação estrutural de resultado funcional.
