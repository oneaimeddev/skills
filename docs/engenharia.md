# Critérios de engenharia

Adapte a profundidade da análise à mudança. Uma convenção deve ajudar alguém a tomar uma decisão concreta.

## Simplicidade e manutenção

| Princípio | Pergunta de revisão |
|---|---|
| DRY | Se a regra mudar, quais trechos precisam mudar pelo mesmo motivo? |
| KISS | Uma solução com menos partes atenderia aos mesmos contratos e controles? |
| YAGNI | Existe uma necessidade atual para esta extensão? |
| Coesão | As operações que mudam juntas estão próximas? |
| Acoplamento | É possível testar a decisão sem depender de rede, disco ou interface? |

## SOLID na prática

- **Responsabilidade única.** Separe decisões que mudam por motivos diferentes. Alterar a apresentação de um resultado deve preservar seu cálculo.
- **Aberto e fechado.** Se há variações recorrentes, crie um ponto de extensão estável quando isso reduzir o risco de alterar casos já válidos.
- **Substituição de Liskov.** Confira se uma implementação alternativa respeita o contrato, inclusive erros e efeitos observáveis.
- **Segregação de interfaces.** Evite obrigar quem apenas lê dados a depender das operações de gravação.
- **Inversão de dependência.** Isole detalhes externos das decisões centrais quando o acoplamento impedir testes ou substituições. Passar uma função por parâmetro pode bastar.

## Até 30 linhas por função

Este é o limite padrão do kit para funções, métodos e funções anônimas novos ou modificados. Após a formatação normal, conte as linhas do corpo, inclusive condições e continuações. Ignore assinatura, linhas vazias, comentários isolados e delimitadores de bloco isolados. Exclua código gerado e dependências externas.

Se uma função tiver 38 linhas por misturar leitura, validação e escrita, extraia uma decisão que tenha nome e teste próprios. Mantenha o fluxo principal legível. Uma rotina de 12 linhas também pode misturar responsabilidades. Registre impedimentos e divergências do verificador existente. O kit não instala um bloqueio automático.

## Testes, erros e operação

- Teste regras isoladas quando possível. Cubra integrações nos limites entre componentes e use cenários completos para fluxos críticos. A proporção depende do risco.
- Use uma referência independente para o esperado. Reutilizar a fórmula da implementação no teste pode reproduzir o mesmo defeito.
- Valide entradas antes de efeitos irreversíveis. Preserve a causa das falhas e exponha apenas informações adequadas ao consumidor.
- Ao repetir uma operação, confira se ela pode duplicar dados. Quando pertinente, registre evidências suficientes para diagnóstico sem expor dados confidenciais.
- Considere formatos existentes, consumidores antigos e recuperação de falhas antes de mudar contratos.
