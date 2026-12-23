---
name: criar-em-etapas
description: "Use para implementar um aplicativo, adicionar uma funcionalidade ou corrigir um defeito com verificação da mudança. Não acione para pedidos exclusivos de planejamento, diagnóstico ou revisão."
---

# Construir em etapas

Execute o trabalho pedido até obter uma versão utilizável ou identificar um bloqueio concreto. Explique em linguagem comum o que a pessoa conseguirá fazer. Se ela pedir uma pausa após certa etapa, respeite-a.

## Antes de editar

- Leia as instruções aplicáveis e examine os arquivos relevantes, inclusive alterações locais. Reconheça o modo atual de abrir e testar. Não sobrescreva trabalho alheio. Evite mostrar conteúdo confidencial na resposta.
- Identifique o resultado esperado e um comportamento anterior que deve sobreviver à mudança. Use as regras e exemplos já fornecidos. Se uma dúvida alterar uma decisão de negócio importante, mostre o impacto e pergunte. Continue o que for independente.
- Em uma correção, reproduza o defeito primeiro, quando possível. Registre entrada, esperado e observado. Diferencie falha do ambiente de falha do produto. Se o projeto já tem testes adequados, acrescente um caso que revele o defeito e confira a causa da falha.

## Faça uma mudança que possa ser conferida

1. Escolha a menor parte que a pessoa consegue usar de ponta a ponta. Mantenha os padrões existentes. Separe as regras da apresentação e reutilize o que já existe. Evite novas dependências e alterações de configuração sem necessidade.
2. Trate entradas ausentes e limites pertinentes. Se houver interface, inclua rótulos claros, uso por teclado e mensagens que façam sentido sem distinguir cores. Ao mudar opções, recalcule a partir do estado atual para evitar acumular efeitos.
3. Execute os testes relevantes, confira o caminho que o usuário percorre e reveja o que mudou. Preserve testes válidos. Quando uma regra mudar de propósito, explique a mudança de expectativa. Não enfraqueça um teste para esconder uma falha.
4. Se falhar, investigue a causa, corrija e repita. Se não puder executar a tela, teste a parte acessível e entregue uma conferência manual objetiva. Não confunda uma simulação com uso real.
5. Mantenha dados fictícios nos ensaios. Publicação, envio de mensagens, exclusão de dados e operações reais exigem autorização correspondente. Não use uma entrega local como permissão para essas ações.

Termine com o que mudou, como abrir, um exemplo para testar, resultados efetivamente observados e limites restantes. Se a entrega ficou parcial, diga exatamente o que falta.

## Padrão de implementação

**Limite de 30 linhas por função.** Em código novo ou alterado, conte as linhas físicas do corpo após a formatação normal do projeto. Inclua condições, retornos e continuações de expressões. Ignore assinatura, linhas vazias, comentários isolados e linhas só com delimitadores de bloco. Conte também métodos e funções anônimas. Exclua arquivos gerados automaticamente e bibliotecas de terceiros. Se houver ferramenta de contagem configurada, use o critério dela e informe divergências relevantes. Nunca compacte instruções ou remova explicações para caber no limite.

1. **Responsabilidade única.** Dê à função uma tarefa que caiba em uma frase. Separe decisões de negócio de leitura, gravação e apresentação. Use nomes que expressem a operação e unidades como valorCentavos ou duracaoMinutos. Substitua números repetidos com significado de negócio por constantes ou configurações já existentes.
2. **DRY.** Antes de escrever uma regra, procure a implementação existente. Reutilize decisões que precisam mudar juntas. Calcule o saldo uma vez e use o mesmo resultado no texto e no alerta. Preserve valores de referência independentes nos testes.
3. **KISS e YAGNI.** Implemente o caso atual com a estrutura mais simples que satisfaça os requisitos. Evite generalizações antecipadas. Prefira fluxo direto, retornos antecipados para entradas inválidas e erros compreensíveis. Não esconda falhas com blocos de tratamento vazios.
4. **Revisão antes da entrega.** Confira o tamanho das funções tocadas, inclusive as auxiliares. Se alguma exceder 30 linhas, extraia uma responsabilidade com nome claro, reconte e rode novamente os testes afetados. Evite atalhos como várias instruções por linha. Preserve o comportamento das áreas vizinhas. Se uma restrição incontornável impedir a adequação, informe função, contagem, motivo e alternativa antes de afirmar conformidade.

Use os comandos de formatação e análise já adotados pelo projeto quando disponíveis. Informe a maior função verificada e como contou. Não alegue validação automática quando fez apenas uma leitura.
