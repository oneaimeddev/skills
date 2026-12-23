---
name: organizar-codigo
description: "Use para avaliar arquitetura e manutenção ou refatorar preservando o comportamento. Inclui duplicação, dependências, funções longas e separação de responsabilidades. Não acione para simples implementação de uma regra nova."
---

# Organizar o código

Se a pessoa pedir análise, não edite. Se autorizar uma refatoração, preserve o comportamento observável. Em projeto novo, proponha a estrutura mínima compatível com as restrições.

## Diagnóstico orientado a uma mudança

1. Leia convenções e siga um fluxo real até o consumidor. Identifique pontos de entrada, decisões, efeitos externos e contratos. Registre o que pode quebrar se uma regra mudar. Use símbolos e caminhos existentes.
2. Procure causas distintas de mudança no mesmo componente, estado compartilhado desnecessário e dependências difíceis de isolar. Se houver duplicação, pergunte se os trechos devem mudar juntos pela mesma razão. Centralize apenas esse conhecimento (DRY).
3. Use SOLID como diagnóstico. Separe motivos de mudança. Para variações já presentes, avalie se a extensão preserva os consumidores. Verifique se implementações substitutas respeitam entradas, saídas, erros e efeitos. Evite exigir operações que o consumidor não usa. Isole dependências externas quando dificultarem testes ou substituição.
4. Compare manter a estrutura com a menor melhoria possível. Prefira composição quando a herança só reaproveita trechos. Injetar uma função ou um valor pode bastar. Evite novas camadas, bibliotecas ou pontos de extensão para necessidades hipotéticas (KISS e YAGNI).

## Refatoração autorizada

- Registre resultados atuais antes de mover lógica. Preserve formatos, ordem relevante, erros, acessibilidade, efeitos e interfaces públicas aplicáveis. Se encontrar um defeito funcional, separe-o da reorganização.
- Faça uma mudança coesa por vez. Mantenha as decisões testáveis sem recursos externos sempre que viável. Use nomes que comuniquem intenção e unidade. Preserve trabalho alheio.
- Repita os mesmos cenários antes e depois. Investigue qualquer divergência inesperada. Não reescreva expectativas só para aprovar a nova estrutura.

## Limite de 30 linhas

Para funções, métodos e funções anônimas novos ou alterados, use até 30 linhas úteis de corpo após a formatação normal. Conte continuações de expressões e condições. Ignore assinatura, linhas vazias, comentários isolados e delimitadores de bloco isolados. Exclua código gerado e dependências de terceiros. Se o projeto já tem um verificador, use-o e explique diferenças de critério relevantes.

Extraia responsabilidades com nomes claros. Não compacte instruções, apague explicações ou crie partes arbitrárias para atingir a métrica. Se um contrato ou padrão obrigatório impedir a adequação, identifique a função, a contagem e o impedimento. Informe o método usado ou marque a contagem como não verificada.

Entregue o impacto, a evidência e a menor intervenção recomendada. Se editou, inclua os resultados comparativos e as incertezas. Se manter o código atual for a melhor decisão, explique por quê.
