# Medidas DAX

## Convenções

- **Medidas com prefixo `_`** são auxiliares (cálculo interno).
- **Variação positiva significa sempre resultado melhor** que o comparativo, inclusive nas despesas (que são negativas na base).
- **Índices da DRE** usados nas medidas:

| `dEstruturaDRE[index]` | Linha da DRE |
|---|---|
| 1 | Receita Operacional Bruta |
| 5 | = Margem de Contribuição |
| 6 | (-) Despesas Operacionais |
| 13 | = Resultado Líquido do Exercício |

## Tabelas usadas

| Tabela | Função |
|---|---|
| `auxComparativo` | Alimenta o filtro "Comparar com" (Orçado, Previsto, Mês anterior e Mesmo mês do ano anterior) |
| `auxAnoGrafico` | Fornece os anos exibidos no gráfico "Lucro Líquido por Ano" |

---

## 1. Base (cálculo interno)

### `_Base`
Soma os valores de `fValores` pelo tipo de lançamento correspondente e multiplica pelo sinal correto, retornando o total do cenário filtrado pelo usuário.

```dax
_Base =
SUMX(
    VALUES( dPlanoConta[tipoLancamento] ),
    CALCULATE( SUM( fValores[valor] ) ) * dPlanoConta[tipoLancamento]
)
```

### `_Monta DRE`
Calcula o valor de cada linha da DRE. Para os subtotais, soma as linhas que estão acima, ignorando o filtro da linha atual e mantendo as localidades escolhidas.

```dax
_Monta DRE =
VAR vEhSubtotal = ( SELECTEDVALUE( dEstruturaDRE[subtotal] ) = 1 )
VAR vIndex = SELECTEDVALUE( dEstruturaDRE[index] )
VAR vDetalharN2 = SELECTEDVALUE( dPlanoConta[detalharN2] )
VAR vOcultar =
    ( vEhSubtotal && ISINSCOPE( dPlanoConta[descricaoN1] ) )
    || ( vDetalharN2 = 0 && ISINSCOPE( dPlanoConta[descricaoN2] ) )

RETURN
    IF(
        vOcultar,
        BLANK(), // se for para ocultar, a célula fica vazia
        IF(
            vEhSubtotal,
            CALCULATE(
                [_Base],
                ALL( dEstruturaDRE ),
                VALUES( dEstruturaDRE[empresa] ),
                dEstruturaDRE[index] < vIndex
            ),
            [_Base]
        )
    )
```

### `_Último Mês Realizado`
Retorna a data mais recente com valores realizados na base (no dataset fornecido, o último mês realizado é maio de 2023).

```dax
_Último Mês Realizado =
CALCULATE(
    MAX( fValores[competencia_data] ),
    REMOVEFILTERS(),
    fValores[Cenario] = "Realizado"
)
```

---

## 2. Valores por cenário

### `Valor Realizado`
Busca os valores realizados para a DRE.

```dax
Valor Realizado =
CALCULATE(
    [_Monta DRE],
    fValores[Cenario] = "Realizado"
)
```

### `Valor Orçado`
Busca os valores orçados para a DRE.

```dax
Valor Orçado =
CALCULATE(
    [_Monta DRE],
    fValores[Cenario] = "Orçado"
)
```

### `Valor Previsto`
Busca os valores previstos para a DRE.

```dax
Valor Previsto =
CALCULATE(
    [_Monta DRE],
    fValores[Cenario] = "Previsto"
)
```

### `Valor Comparativo`
Busca os dados para a DRE conforme o comparativo escolhido pelo usuário. Por padrão, retorna o valor previsto.

```dax
Valor Comparativo =
SWITCH(
    SELECTEDVALUE( auxComparativo[Comparar com], "Previsto" ),
    "Orçado", [Valor Orçado],
    "Previsto", [Valor Previsto],
    "Mês anterior",
        CALCULATE(
            [Valor Realizado],
            DATEADD( dCalendario[Data], -1, MONTH )
        ),
    "Mesmo mês do ano anterior",
        CALCULATE(
            [Valor Realizado],
            DATEADD( dCalendario[Data], -1, YEAR )
        )
)
```

---

## 3. Variação contra o comparativo

### `DRE Variação % Realizado vs Comparativo`
Calcula o quanto o realizado ficou acima (+) ou abaixo (-) do comparativo selecionado, em percentual, facilitando a leitura da DRE.

```dax
DRE Variação % Realizado vs Comparativo =
VAR vRealizado = [Valor Realizado]
VAR vComparativo = [Valor Comparativo]
RETURN
    IF(
        NOT ISBLANK( vRealizado ), // se não houver realizado, retorna vazio
        DIVIDE( vRealizado - vComparativo, ABS( vComparativo ) )
    )
```

---

## 4. Acumulado do ano (YTD)

### `Valor Realizado YTD`
Calcula o realizado acumulado de 1º de janeiro até o fim do mês selecionado. Devolve vazio em meses sem realizado.

```dax
Valor Realizado YTD =
VAR vUltimo = [_Último Mês Realizado]
RETURN
    IF(
        MIN( dCalendario[Data] ) <= vUltimo,
        CALCULATE(
            [Valor Realizado],
            DATESYTD( dCalendario[Data] ),
            dCalendario[Data] <= vUltimo
        )
    )
```

### `Valor Comparativo YTD`
Calcula o comparativo acumulado do ano até o mês selecionado pelo usuário. Devolve vazio para "Mês anterior", pois não existe acumulado equivalente.

```dax
Valor Comparativo YTD =
IF(
    SELECTEDVALUE( auxComparativo[Comparar com], "Previsto" ) = "Mês anterior",
    BLANK(),
    CALCULATE(
        [Valor Comparativo],
        DATESYTD( dCalendario[Data] )
    )
)
```

### `% Realizado vs Comparativo YTD`
Calcula o quanto o realizado ficou acima (+) ou abaixo (-) do comparativo selecionado, considerando YTD. Devolve vazio quando não há realizado.

```dax
% Realizado vs Comparativo YTD =
VAR vRealizado = [Valor Realizado YTD]
VAR vComparativo = [Valor Comparativo YTD]
RETURN
    IF(
        NOT ISBLANK( vRealizado ),
        DIVIDE( vRealizado - vComparativo, ABS( vComparativo ) )
    )
```

---

## 5. Cartões de KPI

### Valores

#### `Receita Bruta`
Calcula o valor realizado da linha de index 1 da DRE.

```dax
Receita Bruta =
CALCULATE( [Valor Realizado], dEstruturaDRE[index] = 1 )
```

#### `Margem de Contribuição`
Calcula o valor realizado da linha de index 5 da DRE.

```dax
Margem de Contribuição =
CALCULATE( [Valor Realizado], dEstruturaDRE[index] = 5 )
```

#### `Despesas Operacionais`
Calcula o valor realizado da linha de index 6 da DRE. Foi adicionado um sinal negativo, para que o valor calculado apareça como número positivo.

```dax
Despesas Operacionais =
-CALCULATE( [Valor Realizado], dEstruturaDRE[index] = 6 )
```

#### `Lucro Líquido`
Calcula o valor realizado da linha de index 13 da DRE.

```dax
Lucro Líquido =
CALCULATE( [Valor Realizado], dEstruturaDRE[index] = 13 )
```

### Variações

Cada medida aponta a variação % entre valor realizado e o comparativo selecionado, conforme a KPI exibida no cartão.

```dax
% Realizado vs Comparativo (RB) =
CALCULATE( [DRE Variação % Realizado vs Comparativo], dEstruturaDRE[index] = 1 )
```

```dax
% Realizado vs Comparativo (MC) =
CALCULATE( [DRE Variação % Realizado vs Comparativo], dEstruturaDRE[index] = 5 )
```

```dax
% Realizado vs Comparativo (DO) =
CALCULATE( [DRE Variação % Realizado vs Comparativo], dEstruturaDRE[index] = 6 )
```

```dax
% Realizado vs Comparativo (LL) =
CALCULATE( [DRE Variação % Realizado vs Comparativo], dEstruturaDRE[index] = 13 )
```

---

## 6. Gráficos

### `Lucro Líquido Comparativo`
Retorna o lucro líquido do comparativo escolhido para alimentar a linha de comparativo do gráfico "Lucro Líquido Real vs Comparativo".

```dax
Lucro Líquido Comparativo =
CALCULATE( [Valor Comparativo], dEstruturaDRE[index] = 13 )
```

### `_Lucro Líquido por Ano`
Retorna o lucro líquido de cada ano, ignorando o ano filtrado pelo usuário, para alimentar o gráfico "Lucro Líquido por Ano".

```dax
_Lucro Líquido por Ano =
CALCULATE(
    [Lucro Líquido],
    REMOVEFILTERS( dCalendario[Ano] ),
    TREATAS( VALUES( auxAnoGrafico[Ano] ), dCalendario[Ano] )
)
```

### `_Cor do Ano`
Altera a cor de cada barra do gráfico "Lucro Líquido por Ano", para que o ano filtrado pelo usuário se destaque dos demais.

```dax
_Cor do Ano =
VAR vSelecionado = SELECTEDVALUE( dCalendario[Ano] )
VAR vBarra = SELECTEDVALUE( auxAnoGrafico[Ano] )
RETURN
    IF( ISBLANK( vSelecionado ) || vBarra = vSelecionado, "#1E90FF", "#333333" )
```

---

## 7. Título

### `_Título Dinâmico da Página`
Aplica dinamicidade ao título do dashboard, refletindo os filtros selecionados pelo usuário.

```dax
_Título Dinâmico da Página =
VAR vComparativo = SELECTEDVALUE( auxComparativo[Comparar com], "Previsto" )
VAR vLocalidades = CONCATENATEX( VALUES( dEstruturaDRE[empresa] ), dEstruturaDRE[empresa], ", " )
VAR vPeriodo     = SELECTEDVALUE( dCalendario[MesAno] )
RETURN
    "Realizado vs " & vComparativo & " para " & vLocalidades
        & IF( ISBLANK( vPeriodo ), "", " em " & vPeriodo )
```
