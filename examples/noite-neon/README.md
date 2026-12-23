# Oficina Noite Neon

Abra a raiz do repositório no Codex. Abra [Noite-Neon.html](Noite-Neon.html) e o [guia de exercícios](Guia-Skills.html) no navegador a partir da cópia local. Trabalhe em uma cópia do exemplo.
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

Envie este pedido no Codex.

```text
Use $criar-em-etapas em examples/noite-neon/Noite-Neon.html. Adicione o botão “Preencher até o limite”. Ao clicar, ajuste a quantidade ao menor limite entre verba e lotação. Trocar o apoio sozinho deve manter a quantidade. Preserve Reiniciar e a abertura local.
```

Atualize a página, escolha R$ 500 de apoio e clique no botão. Troque o apoio para R$ 1.500. Antes de clicar novamente, tente prever a quantidade de convidados.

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
