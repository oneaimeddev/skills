# Instalação no Codex

## Usar neste projeto

1. No GitHub, selecione **Code** e **Download ZIP**. No Windows, clique com o botão direito no arquivo e escolha **Extrair tudo**. Se já clonou o projeto, use a cópia local.
2. Abra no Codex a pasta que contém o README e a pasta oculta `.agents`. Para testar as skills, basta o Codex. Cada projeto precisa das próprias ferramentas para executar seus testes.
3. Digite `$` e selecione uma skill. Experimente um pedido sem edição.

```text
Use $planejar-produto. Preciso juntar relatórios mensais. Identifique decisões
sobre arquivos duplicados e campos ausentes. Proponha um exemplo de aceitação.
```

## Copiar para outro repositório

Copie as pastas desejadas de `.agents/skills/` para o mesmo caminho no projeto de destino. Preserve as subpastas de cada skill e compare antes de substituir versões personalizadas. Não é necessário copiar docs ou examples.

No WSL, para instalar apenas a skill de testes em um projeto local, abra a raiz deste kit e ajuste o destino.

```bash
destino="$HOME/projetos/meu-projeto"
test -d "$destino" &&
  mkdir -p "$destino/.agents/skills" &&
  cp -Ri .agents/skills/conferir-resultado "$destino/.agents/skills/"
```

## Se a skill não aparecer

Confira se o projeto aberto inclui [o arquivo de instruções](../.agents/skills/conferir-resultado/SKILL.md) no caminho esperado. Evite uma pasta extra entre skills e o nome da skill. Reinicie o Codex e consulte a [documentação de skills](https://developers.openai.com/codex/skills/) se necessário.
