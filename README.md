# Vibe Coding Skills

**Cinco skills em português para criar aplicativos com o Codex e conferir se eles fazem o que você pediu.**

[Primeiros passos](#primeiros-passos) · [Escolher uma skill](#qual-skill-usar) · [Exercício guiado](#oficina-noite-neon) · [Boas práticas](#boas-práticas-de-engenharia) · [Dúvidas](#dúvidas-frequentes)

Imagine que você pediu um simulador de eventos à IA. O dinheiro paga 110 convidados, mas o salão tem 100 lugares. **Quantos convites o aplicativo deveria recomendar?** O resultado depende de duas regras que precisam aparecer no pedido e sobreviver às próximas mudanças.

Uma *skill* é um conjunto de instruções que o Codex pode reutilizar. Neste kit, cada uma ensina um jeito de trabalhar, desde esclarecer uma ideia até reunir evidências de que a entrega funciona. Você pode escolher só a que resolve o problema de hoje.

> [!TIP]
> Se é sua primeira vez, comece pelo [simulador Noite Neon](Noite-Neon.html). Depois de baixar e extrair o projeto, abra o arquivo no navegador. O [guia interativo](Guia-Skills.html) traz pedidos para copiar e respostas para conferir.

## Primeiros passos

### Experimentar no Windows

1. Na página do repositório no GitHub, escolha **Code** e depois **Download ZIP**.
2. No Explorador de Arquivos, clique com o botão direito no ZIP e escolha **Extrair tudo**.
3. Abra a pasta que contém `.agents`, `Guia-Skills.html` e `Noite-Neon.html`. Guarde uma cópia do simulador original para repetir os exercícios.
4. Abra essa mesma pasta como projeto local no Codex. Em uma conversa, digite `$` e procure a skill ou cole o pedido abaixo.
5. Abra `Noite-Neon.html` com dois cliques e compare o que você vê com a resposta do Codex.

```text
Use $conferir-resultado. No Noite Neon, confira 79, 80 e 81 convidados sem patrocínio.
Explique como chegou ao resultado esperado e o que conseguiu testar de verdade.
Não altere arquivos.
```

Os dois arquivos HTML funcionam localmente, sem servidor ou instalação de pacotes. Para usar as skills, você precisa ter acesso ao Codex. No GitHub, o link de um arquivo HTML pode exibir o código. Abra a cópia extraída para usar os controles.

### Usar em outro projeto

Copie somente a pasta `.agents` para a raiz do seu projeto. O caminho final de uma das skills deve ser [`.agents/skills/planejar-produto/SKILL.md`](.agents/skills/planejar-produto/SKILL.md).

Se você já tem `.agents/skills`, copie apenas as pastas das skills desejadas. Compare versões de mesmo nome antes de substituir suas personalizações. O simulador e o guia são opcionais.

## Qual skill usar?

| O que você quer fazer? | Skill | O que esperar |
|---|---|---|
| Tirar uma ideia do papel | [`$planejar-produto`](.agents/skills/planejar-produto/SKILL.md) | Regras, exemplos e um pedido pronto para a primeira versão |
| Entender por que uma mudança ficou difícil | [`$organizar-codigo`](.agents/skills/organizar-codigo/SKILL.md) | Diagnóstico e uma melhoria que preserve o comportamento |
| Criar, ajustar ou corrigir uma funcionalidade | [`$criar-em-etapas`](.agents/skills/criar-em-etapas/SKILL.md) | Alteração implementada com instruções para conferir |
| Descobrir se algo que funcionava quebrou | [`$conferir-resultado`](.agents/skills/conferir-resultado/SKILL.md) | Comparação entre resultados esperados e observados |
| Avaliar se dá para compartilhar | [`$revisar-entrega`](.agents/skills/revisar-entrega/SKILL.md) | Riscos por prioridade, evidências e próximos passos |

### 1. Planejar a primeira versão

**Use quando** você conhece a rotina, mas ainda tem dúvidas sobre o que pedir à IA.

A skill identifica quem usará o aplicativo e qual decisão ele deve ajudar a tomar. Se duas regras levarem a respostas diferentes, ela pede que o Codex mostre um exemplo concreto antes de escolher. Separa o que precisa entrar agora das ideias que podem esperar.

```text
Use $planejar-produto. Quero controlar inscrições em uma oficina com 25 vagas.
Quem cancelar libera uma vaga. Ainda não decidi como tratar a lista de espera.
Mostre as opções com exemplos e planeje a primeira versão sem criar arquivos.
```

**Confira na resposta** se a 26ª inscrição tem um tratamento claro e se a IA deixou a política da fila para você decidir. O plano deve incluir um pedido reutilizável e exemplos de como reconhecer uma entrega correta.

### 2. Organizar o código

**Use quando** uma regra aparece em vários lugares ou uma mudança simples exige mexer em muita coisa.

A skill acompanha uma ação da entrada até a tela, procura responsabilidades misturadas e compara manter a estrutura atual com a menor melhoria útil. Se você pedir apenas análise, ela orienta o Codex a preservar os arquivos. Se pedir uma reorganização, orienta a comparar o comportamento antes e depois.

```text
Use $organizar-codigo. Se eu mudar o aluguel do Noite Neon, onde a conta e
o texto podem divergir? Aponte os trechos e proponha a solução mais simples.
Quero manter um único arquivo HTML. Por enquanto, só analise.
```

**Confira na resposta** se aparece o risco de alterar o preço usado no cálculo e esquecer o texto fixo no rodapé. Uma boa proposta explica como ambos podem consultar o mesmo valor.

### 3. Construir em etapas

**Use quando** você já sabe qual mudança espera e quer que o Codex edite o projeto.

A skill orienta o agente a observar o funcionamento atual, preservar alterações existentes e entregar uma mudança que você consiga experimentar. Ao corrigir um erro, tenta reproduzi-lo primeiro. Ao terminar, indica o que mudou, como abrir e o que ainda falta testar.

```text
Use $criar-em-etapas. Adicione ao Noite Neon o botão “Preencher até o limite”.
Ao clicar, ajuste a lista ao menor valor entre o limite financeiro e a lotação.
Trocar o patrocínio sozinho deve preservar a quantidade escolhida.
Mantenha o botão Reiniciar e a abertura com dois cliques.
```

**Confira na resposta** quais arquivos mudaram, o que foi executado e qual exemplo você pode repetir. Se a IA não conseguiu abrir o navegador, peça passos para conferir o botão manualmente.

### 4. Testar o resultado

**Use quando** precisa verificar uma entrega ou investigar uma regressão, que é quando algo que funcionava deixa de funcionar.

A skill pede uma referência independente da conta do próprio aplicativo. Ela orienta o Codex a testar limites, repetir ações e voltar à opção inicial. Durante uma conferência, o produto fica intacto. Você pode pedir a correção em seguida.

```text
Use $conferir-resultado. Com 100 convidados, mude o apoio de R$ 0 para
R$ 1.500 e volte a R$ 0. Confira o saldo, a quantidade e o limite.
Separe cliques reais de cálculos isolados. Não corrija nada ainda.
```

**Confira na resposta** se cada caso tem resultado esperado, observado, método e estado. Um cálculo isolado pode confirmar a fórmula enquanto o clique no botão continua sem teste.

### 5. Revisar qualidade e segurança

**Use quando** pretende demonstrar, compartilhar ou publicar o que criou.

A skill considera o público e os dados envolvidos. Examina os arquivos disponíveis em busca de problemas de acesso, exposição de informações, efeitos indesejados, barreiras de uso e riscos de manutenção. Separa problemas observados de hipóteses e orienta o Codex a fazer a revisão sem publicar ou alterar arquivos.

```text
Use $revisar-entrega. Vou apresentar o simulador localmente com dados
fictícios. O que pode atrapalhar a demonstração? Separe os cuidados extras
que eu teria se passasse a coletar nomes e e-mails. Não edite nem publique.
```

**Confira na resposta** se cada problema traz evidência, impacto, prioridade e uma maneira de verificar a correção. A conclusão deve deixar claro o que ficou fora da análise.

> [!IMPORTANT]
> Uma revisão local não certifica a segurança de um serviço publicado. Para lidar com dados pessoais, pagamentos ou ações irreversíveis, envolva uma pessoa responsável pela revisão técnica antes do uso real.

## Oficina Noite Neon

O salão tem **100 lugares**. A verba inicial é de **R$ 6.000**, o aluguel custa **R$ 2.000** e cada convidado custa **R$ 50**. Sem apoio, sobram R$ 4.000 para pagar 80 pessoas. A tela permite simular um déficit para mostrar quanto faltaria.

### Faça o teste antes de mudar o aplicativo

Abra o simulador original. Sem patrocínio, selecione 79, 80 e 81 pessoas. Você deve ver, nessa ordem, sobra de R$ 50, saldo zero e falta de R$ 50. Depois selecione 100 pessoas e alterne os valores de apoio.

| Patrocínio | Pessoas que a verba paga | Máximo recomendado | Saldo com 100 pessoas |
|---:|---:|---:|---:|
| R$ 0 | 80 | 80 | −R$ 1.000 |
| R$ 500 | 90 | 90 | −R$ 500 |
| R$ 1.000 | 100 | 100 | R$ 0 |
| R$ 1.500 | 110 | 100 | +R$ 500 |

### Experimente uma mudança

Use o pedido da terceira skill para criar o botão **Preencher até o limite**. Atualize a página, escolha R$ 500 de apoio e clique no botão. Troque o apoio para R$ 1.500. Antes de clicar novamente, tente prever a quantidade de convidados.

<details>
<summary><strong>Ver o gabarito e um exemplo de correção</strong></summary>

1. Com R$ 500, o primeiro clique ajusta a lista para 90 convidados.
2. Ao trocar para R$ 1.500, a quantidade continua em 90 até o próximo clique.
3. O segundo clique ajusta a lista para 100. Sobram R$ 500.
4. Outro clique mantém os mesmos valores.
5. Retirar o apoio mantém 100 pessoas e deixa um déficit de R$ 1.000. Reiniciar volta a 80 pessoas e saldo zero.

Se a quantidade mudou cedo demais, descreva o erro com os passos exatos.

```text
Use $criar-em-etapas. Com 90 convidados, troquei o apoio de R$ 500 para
R$ 1.500 e a lista pulou para 100 antes do clique. Reproduza o problema,
corrija apenas esse comportamento e verifique se o botão continua funcionando.
```

</details>

## Boas práticas de engenharia

| Princípio | Como aparece no projeto |
|---|---|
| **DRY** | O cálculo e o rodapé leem o mesmo aluguel. Os testes usam uma resposta calculada de forma independente. |
| **KISS** | Um cálculo simples e uma tela local podem resolver o problema sem adicionar serviços. |
| **YAGNI** | Um botão para preencher a lista dispensa um sistema de cadastro de convidados. |
| **Responsabilidade única** | Mudar a cor de um assento deve deixar a fórmula do orçamento intacta. |
| **Nomes e unidades** | Um nome como `valorCentavos` deixa a unidade explícita para quem vai alterar a conta. |
| **Regressão** | Testar novamente o botão Reiniciar depois de adicionar o patrocínio protege o comportamento anterior. |

### Como funciona o limite de 30 linhas?

O kit adota **até 30 linhas úteis por função nova ou alterada**. A contagem considera o corpo após a formatação e ignora assinatura, linhas vazias, comentários isolados e linhas apenas com delimitadores de bloco. Métodos e funções anônimas também entram. Código gerado automaticamente e bibliotecas de terceiros ficam de fora.

Quando uma função cresce, procure tarefas com nomes claros. Por exemplo, separar o cálculo de saldo da atualização dos assentos permite testar a conta sozinha. Espremer várias instruções na mesma linha só dificulta a leitura. Se houver uma restrição que impeça a divisão, a orientação é registrar a função, o tamanho e a justificativa.

**Skill e harness.** A skill explica o procedimento. O *harness* é o ambiente que permite ao agente agir e conferir o resultado, incluindo permissões, ferramentas e testes. Este kit fornece instruções. Para bloquear automaticamente uma função acima do limite, configure um verificador compatível com a linguagem do seu projeto.

## Dúvidas frequentes

<details>
<summary><strong>Preciso usar as cinco skills em sequência?</strong></summary>

Escolha a que corresponde à tarefa. Para uma ideia nova, comece pelo planejamento. Para um erro já conhecido, descreva como reproduzi-lo e use a implementação. Para uma segunda conferência, peça os testes separadamente.

</details>

<details>
<summary><strong>O Codex não encontrou a skill. O que eu verifico?</strong></summary>

Confira se extraiu o ZIP e abriu a pasta correta. Verifique se existe uma única pasta de cada skill dentro de `.agents/skills` e se o arquivo se chama `SKILL.md`. Reinicie o Codex se a mudança não aparecer. Para conferir uma instrução diretamente, peça que ele leia o caminho do arquivo no projeto.

</details>

<details>
<summary><strong>Posso adaptar as regras ao meu time?</strong></summary>

Sim. Cada pasta contém um arquivo `SKILL.md` com o procedimento e um arquivo `agents/openai.yaml` com o nome de exibição e um pedido inicial. Se mudar uma convenção, como a contagem de linhas, ajuste também os critérios correspondentes de implementação, testes e revisão. Experimente em uma cópia do projeto.

</details>

<details>
<summary><strong>Como evito compartilhar informações pessoais?</strong></summary>

Use dados fictícios nos exercícios. Antes de compartilhar seu projeto, revise os arquivos incluídos, as configurações e os exemplos. As instruções de uma skill não mudam as permissões reais do Codex.

</details>

## Para saber mais

- [Documentação de skills do Codex](https://developers.openai.com/codex/skills/)
- [Instruções do projeto com AGENTS.md](https://developers.openai.com/codex/guides/agents-md/)
- [Como a OpenAI utiliza harness engineering](https://openai.com/index/harness-engineering/)
