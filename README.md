# Skills de engenharia para o Codex

**Cinco procedimentos em português para planejar, implementar e conferir mudanças de software.**

[Instalação](docs/instalacao.md) · [Critérios de engenharia](docs/engenharia.md) · [Oficina interativa](examples/noite-neon/README.md)

Uma skill guarda instruções que o Codex pode reutilizar. Escolha a que corresponde ao trabalho de agora. Cada pasta funciona de forma independente, sem exigir uma linguagem, um framework ou uma interface gráfica.

## Por onde começar

1. Abra esta pasta no Codex ou copie as skills desejadas para `.agents/skills/` no seu projeto.
2. Escolha uma tarefa na tabela e cole um dos pedidos abaixo. Substitua os exemplos pelas regras do seu projeto.
3. Confira as evidências antes de aceitar uma alteração. Você pode pedir apenas uma análise.

| Tenho uma dúvida | Skill | Resultado esperado |
|---|---|---|
| O que vale construir primeiro? | [`$planejar-produto`](.agents/skills/planejar-produto/SKILL.md) | Escopo e exemplos de aceitação |
| Por que é tão difícil mudar esta regra? | [`$organizar-codigo`](.agents/skills/organizar-codigo/SKILL.md) | Diagnóstico ou refatoração autorizada |
| Como implementar a mudança? | [`$criar-em-etapas`](.agents/skills/criar-em-etapas/SKILL.md) | Alteração, instruções de uso e verificações |
| O que deixou de funcionar? | [`$conferir-resultado`](.agents/skills/conferir-resultado/SKILL.md) | Esperado, observado e método de teste |
| O que falta antes da entrega? | [`$revisar-entrega`](.agents/skills/revisar-entrega/SKILL.md) | Parecer com prioridades e limites da análise |

## Como usar as cinco skills

### 1. Planejar uma mudança

Identifica o consumidor, o resultado pretendido e as decisões ainda em aberto. Quando duas interpretações são plausíveis, mostra uma entrada em que elas produzem respostas diferentes. A entrega inclui um pedido reutilizável para a implementação.

```text
Use $planejar-produto. Quero consolidar relatórios de várias filiais.
Se duas linhas tiverem o mesmo identificador, quais decisões preciso tomar?
Proponha uma primeira versão com exemplos. Não edite arquivos.
```

**Confira** se o plano distingue identificador único por filial de identificador único em toda a empresa. Essa escolha muda quais registros sobrevivem à consolidação.

### 2. Organizar o código

Acompanha uma operação real, identifica dependências e procura regras que podem divergir. Se o pedido for de análise, preserva os arquivos. Para uma refatoração autorizada, orienta o agente a comparar os mesmos cenários antes e depois.

```text
Use $organizar-codigo. A API e o processamento em lote validam o mesmo campo.
Compare as duas políticas e identifique o que seria seguro compartilhar.
Apenas analise.
```

**Confira** se a recomendação explica quais decisões devem mudar juntas. Semelhança entre dois trechos pode ser coincidência.

### 3. Construir em etapas

Orienta o Codex a localizar o fluxo afetado, preservar trabalho existente e implementar uma alteração verificável. Para um defeito, tenta reproduzir a falha antes da correção e repetir o caso depois.

```text
Use $criar-em-etapas. Adicione a opção --dry-run ao comando de importação.
Mostre quantos registros seriam inseridos sem gravar nada. Preserve o
comportamento atual quando a opção estiver ausente. Use dados fictícios.
```

**Confira** se há evidência de que nenhuma gravação ocorreu no modo de simulação. Uma mensagem de sucesso sozinha não demonstra isso.

### 4. Testar o resultado

Compara a saída com uma referência independente e registra o método de verificação. O teste muda conforme o projeto. Um comando pode exigir conferir arquivos e código de término. Uma interface pode exigir cliques reais. Um processo assíncrono pode exigir aguardar um estado final.

```text
Use $conferir-resultado. Em ambiente isolado, processe duas vezes o mesmo
evento fictício. Esperamos um único registro final. Explique o que conseguiu
executar e o que ficou pendente. Não corrija nada ainda.
```

**Confira** se a resposta separa resultado observado, inspeção do código e cenário não executado. Para reproduzir uma falha, peça o estado inicial e os passos mínimos.

### 5. Revisar qualidade e segurança

Avalia a entrega no contexto informado. Considera possíveis perdas, exposição de dados, compatibilidade e recuperação de erros. A revisão é defensiva e não inclui publicação nem alterações nos arquivos.

```text
Use $revisar-entrega. Vamos compartilhar internamente uma ferramenta
que exporta registros de clientes. Revise o código local e diferencie
problemas comprovados de configurações que ainda precisamos verificar.
```

**Confira** se os achados trazem impacto, evidência, prioridade e a menor correção útil. Uma revisão local não comprova a segurança de um ambiente publicado.

## Convenções do kit

A orientação padrão é manter **até 30 linhas úteis por função nova ou alterada**, evitar regras duplicadas e escolher a solução mais simples que preserve os requisitos. Os [critérios de engenharia](docs/engenharia.md) explicam DRY, KISS, YAGNI, SOLID e como contar linhas.

> [!NOTE]
> Uma skill descreve o procedimento. O ambiente do agente, também chamado de *harness*, fornece ferramentas, permissões e verificações. O kit não instala verificadores automáticos nem modifica permissões.

## Para praticar

A [oficina Noite Neon](examples/noite-neon/README.md) inclui um simulador local, pedidos para copiar e um gabarito. Todos os materiais da oficina ficam em `examples/noite-neon/`. Para adotar as skills em outro projeto, basta copiar as pastas desejadas de [`.agents/skills/`](.agents/skills/).

## Como personalizar

Cada `SKILL.md` define quando usar a skill e como agir. O arquivo `agents/openai.yaml` contém o nome de exibição e uma sugestão de pedido. Ao mudar uma convenção, confira também as instruções de implementação, teste e revisão. Mantenha regras exclusivas de um projeto nas [instruções do repositório](https://developers.openai.com/codex/guides/agents-md/).
