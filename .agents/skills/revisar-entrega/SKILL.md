---
name: revisar-entrega
description: "Use para revisão defensiva de uma entrega, alteração ou projeto antes de compartilhar, integrar ou publicar. Avalie qualidade, privacidade e riscos no uso pretendido sem editar ou publicar."
---

# Revisar qualidade e segurança

Delimite a finalidade, os consumidores, os dados envolvidos e as condições de uso. Se faltar contexto, separe o que vale para o estado atual do que depende de outra condição. Não infira configurações de produção a partir de uma cópia local.

## Revisão proporcional ao risco

1. Examine o pedido, os contratos e as mudanças disponíveis, incluindo novos arquivos e consumidores afetados. Sem histórico, delimite a análise ao estado acessível. Priorize o que pode mudar uma decisão, expor dados ou causar perda de trabalho.
2. Siga a entrada até a saída e os efeitos persistentes. Procure validações ausentes, falhas silenciosas, incompatibilidades, duplicidade em novas tentativas e recuperação incompleta. Para fluxos interativos, confira mensagens, acessibilidade e recuperação de erros.
3. Identifique quais dados entram, ficam armazenados, saem ou aparecem em registros. Verifique minimização, exposição acidental de segredos e permissões relevantes. Se houver serviço compartilhado, procure evidência de autorização no componente responsável. Se não houver tal serviço, não exija um por rotina.
4. Examine se falhas relevantes podem ser diagnosticadas sem revelar dados privados. Considere compatibilidade, disponibilidade de testes e possibilidade de retorno à versão anterior quando pertinentes.
5. Confira a manutenção. Observe responsabilidades misturadas, dependências sem justificativa, regras repetidas que podem divergir (DRY) e complexidade antecipada (KISS e YAGNI). Prefira uma correção local que preserve controles e contratos.

Faça inspeção defensiva sem editar, publicar, consultar sistemas externos ou testar acessos reais. Não reproduza valores sensíveis no relatório. Se encontrar um segredo exposto, identifique a localização de forma segura e recomende substituição ao responsável. Diferencie evidência ausente de falha confirmada.

## Limite de 30 linhas

Para funções, métodos e funções anônimas novos ou alterados, use até 30 linhas úteis de corpo após a formatação normal. Conte continuações de expressões e condições. Ignore assinatura, linhas vazias, comentários isolados e delimitadores de bloco isolados. Exclua código gerado e dependências de terceiros. Se o projeto já tem um verificador, use-o e explique diferenças de critério relevantes.

Extraia responsabilidades com nomes claros. Não compacte instruções, apague explicações ou crie partes arbitrárias para atingir a métrica. Se um contrato ou padrão obrigatório impedir a adequação, identifique a função, a contagem e o impedimento. Informe o método usado ou marque a contagem como não verificada.

## Parecer

Ordene achados por impacto concreto. Para cada um, apresente local, evidência, consequência, correção mínima e forma de verificar. Separe desvios de manutenção de vulnerabilidades. Exceder 30 linhas isoladamente não demonstra insegurança.

Conclua com **bloqueia o uso indicado**, **precisa de verificação** ou **sem bloqueio identificado no escopo**. Delimite a cobertura e as verificações que dependem de responsáveis técnicos. Não prometa segurança absoluta.
