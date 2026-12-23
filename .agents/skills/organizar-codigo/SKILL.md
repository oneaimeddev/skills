---
name: organizar-codigo
description: "Use para discutir arquitetura, responsabilidades, duplicação de regras, manutenção ou uma reorganização que preserve o comportamento. Para corrigir um defeito funcional ou entregar uma função nova, prefira criar-em-etapas."
---

# Organizar o código

Explique as escolhas pelo impacto na próxima mudança. Se o pedido é análise, mantenha o projeto intacto. Se a pessoa pediu reorganização, execute a melhoria delimitada e demonstre que o comportamento se manteve.

## Localize o problema real

1. Leia as convenções do projeto. Acompanhe uma ação concreta da entrada à saída. Localize onde se guarda o estado, onde se decide o resultado e onde a tela ou uma integração o apresenta. Para projeto novo, descreva a estrutura mínima compatível com o ambiente pedido.
2. Simule mentalmente uma mudança provável, como trocar o preço. Quantos pontos precisam mudar? O que ficaria inconsistente? Aponte os locais reais, sem inventar arquivos. Distinga o mesmo número com significados diferentes de uma regra repetida.
3. Compare manter como está com a menor melhoria útil. Se não houver problema concreto, diga por que manter. Prefira nomes que revelem unidade e intenção, cálculo verificável sem tela e uma origem por regra. Um arquivo pode comportar essas separações. Só sugira camadas, bibliotecas ou serviços quando resolverem uma necessidade identificada.

## Quando houver autorização para editar

- Registre exemplos do resultado atual antes de mover lógica. Preserve nomes públicos, formatos gravados, acessibilidade, mensagens relevantes e modo de abrir. Inclua estados de erro no comparativo quando existirem.
- Faça uma alteração coesa por vez. Se encontrar um erro de negócio, reporte-o separadamente para evitar confundir uma correção com a reorganização. Respeite mudanças em andamento de outras pessoas.
- Execute as mesmas verificações antes e depois. Confira também se o texto mostrado e a conta usam a mesma regra. Se algo mudou sem intenção, corrija apenas sua alteração e teste novamente. Se faltar evidência, indique o que permanece incerto.

Mostre primeiro a consequência para o usuário. Depois dê a evidência, a recomendação e o custo. Se editou, resuma as alterações e as verificações. Em análise, deixe uma instrução de implementação que preserve o comportamento combinado.

## Critérios para reorganizar

**Limite de 30 linhas por função.** Em código novo ou alterado, conte as linhas físicas do corpo após a formatação normal do projeto. Inclua condições, retornos e continuações de expressões. Ignore assinatura, linhas vazias, comentários isolados e linhas só com delimitadores de bloco. Conte também métodos e funções anônimas. Exclua arquivos gerados automaticamente e bibliotecas de terceiros. Se houver ferramenta de contagem configurada, use o critério dela e informe divergências relevantes. Nunca compacte instruções ou remova explicações para caber no limite.

- **Responsabilidade única.** Mesmo em funções curtas, procure mudanças que têm motivos diferentes. Se uma rotina lê campos, calcula saldo e desenha assentos, separe o cálculo puro e mantenha o controle da tela em uma sequência legível. Para funções acima do limite, extraia tarefas com nomes que expliquem seu propósito. Evite dividir por fatias como parte1 e parte2.
- **DRY.** Pergunte se os trechos precisam mudar juntos pela mesma razão. Centralize a mesma regra e derive dela os textos dependentes. Mantenha independentes regras apenas coincidentes e os valores esperados dos testes.
- **KISS e YAGNI.** Prefira a solução com menos conceitos que preserve o comportamento. Compare o custo de acompanhar chamadas e parâmetros. Remova abstrações sem benefício apenas dentro do escopo. Evite criar uma classe por função, uma interface para cada arquivo ou uma biblioteca para uma necessidade hipotética.
- **Coesão e acoplamento.** Mantenha dados e operações relacionados próximos. Passe apenas entradas necessárias. Evite que uma função de cálculo leia a tela, grave dados ou altere variáveis globais. Prefira condições de saída claras a vários níveis de decisões aninhadas.

Ao analisar, indique função, contagem e motivo da divisão sugerida. Ao editar, reconte e compare o comportamento com os exemplos anteriores. Se um contrato externo ou uma restrição do projeto impedir a divisão, identifique a exceção, seu tamanho e o motivo. Não declare o limite atendido nesse caso.
