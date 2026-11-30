<div align="center">

# Dashboard para Controladoria | XPBucks

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-217346)
![DAX](https://img.shields.io/badge/DAX-23_medidas-0F4C81)
![Dados](https://img.shields.io/badge/Dados-fict%C3%ADcios-lightgrey)

![Dashboard XPBucks](imagens/dashboard.png)

[Assista à demonstração](https://www.youtube.com/watch?v=XtNdaAQkpDY)

</div>

## Contexto

A **XPBucks** é uma rede de cafeterias com unidades em São Paulo, Florianópolis e Rio de Janeiro. Ela se destaca na venda de cafés premium em grãos e oferece serviços corporativos, como estações de café personalizadas para eventos e escritórios. Atualmente, todas os relatórios são feitos em Excel, tornando as análises mensais e apresentações à diretoria mais onerosas.

## O desafio

Atuar como Analista Jr. de Controladoria, atendendo ao pedido da Gerente da Controladoria de desenvolver um dashboard que mostrasse, de forma clara, como estavam a **receita bruta, a margem de contribuição, as despesas operacionais e o resultado líquido em relação ao forecast**. Além disso, era necessário:

- ser possível analisar o desempenho **por filial**;
- conter dados de jan/2021 a dez/2023 (o realizado vai de jan/2021 a mai/2023, e o orçado e o previsto vão até dez/2023); 
- ser fácil de usar na **Apresentação de Resultados mensal da Diretoria**.

## Como foi construído

1. **Power Query:** as abas do dataset em Excel foram limpas e transformadas. Todas as abas referentes a lançamentos, `fOrcamento` e `fPrevisao` foram transformados e unidos em uma única tabela fato (`fValores`), com uma coluna `Cenario`. A tabela calendário (`dCalendario`) foi gerada por código fornecido no curso, porém mantive somente as colunas usadas nos visuais.
2. **Modelagem:** uma tabela fato e três dimensões, ligadas por relacionamentos de um para muitos (conforme imagem abaixo).
3. **DAX:** Foram criadas 23 medidas, apoiadas por duas tabelas auxiliares `auxAnoGrafico` e `auxComparativo`. Você pode encontrá-las em [`medidas-dax.md`](power_bi/medidas_dax.md).
4. **Visuais:** filtros de comparativo, localidade e temporais; cartões para indicadores; matriz para DRE; gráficos de linha e de colunas para análises de desempenho do lucro líquido; bookmarks para alternar entre gráficos; e título dinâmico que reflete os filtros aplicados.

<div align="center">
  
![Modelo de dados](imagens/modelo_dados.png)

</div>

## Elementos do dashboard

| Visual | Conteúdo |
|---|---|
| **Cartões** | Receita bruta, margem de contribuição, despesas operacionais e lucro líquido do mês, cada um com a variação contra o comparativo selecionado |
| **Matriz** | Todas as linhas da demonstração de resultado, com o comparativo, o realizado e a variação percentual, no mês selecionado e acumulados no ano (YTD) |
| **Gráfico de colunas** | Resultado líquido do exercício por ano |
| **Gráfico de linhas** | Resultado líquido do exercício por mês, por localidade, conforme o ano selecionado |
| **Gráfico de linhas** | Mês a mês, ao longo do ano, conforme localidade(s) selecionada(s) |

### Detalhes

- É possível selecionar múltiplos meses. Porém, recomenda-se selecionar um único mês, uma vez que o dashboard foi elaborado visando facilitar análises mensais.
- A variação percentual positiva significa sempre um realizado melhor que o comparativo, inclusive nas despesas.
- Em meses sem realizado (após mai/2023), o realizado, as variações, o acumulado da DRE e os cartões ficam vazios.
- O comparativo "Mês anterior" não tem acumulado do ano, então as colunas YTD ficam vazias nessa opção.

## Principais insights

1. De janeiro a maio de 2023, o lucro líquido está 4,6% acima do previsto e 0,8% acima do orçado. Em contraste, nos anos anteriores o previsto ficava mais próximo do realizado. **Vale a pena decidir qual tipo de meta deve ser usada como referência para análises futuras.**

2. De janeiro a maio de 2023, o Rio de Janeiro lidera o resultado, cenário distinto dos demais anos nos quais São Paulo liderou. Isso ocorreu principalmente pela queda da receita de São Paulo (-10,5%), e em menor parte pelo aumento na receita do Rio de Janeiro (+12,7%). **No entanto, São Paulo costuma ser forte no fim do ano, então o ranking ainda pode mudar.**

3. O mês de maio de 2023, apesar de registrar receita bruta inferior a do ano anterior, apresentou um aumento de aproximadamente 21,8% no lucro líquido, aliado a uma redução geral nos custos e despesas.

4. O pagamento de horas extras em maio de 2023 ultrapassou em 11,68% a despesa prevista para a categoria, com o excesso concentrado em Florianópolis (+20,2%) e São Paulo (+13,7%). O Rio de Janeiro ficou abaixo do previsto. **Vale a pena acompanhar nos próximos meses para verificar se é uma tendência.**

5. Parece haver uma sazonalidade positiva nos dois últimos meses do ano, já que registram lucro líquido acima dos demais meses nos dois anos anteriores.

## Observações

Ao longo do projeto, tomei liberdade de realizar algumas alterações no exemplo de dashboard do curso, no que se refere principalmente ao seu visual, estrutura do modelo, organização e otimização das medidas, adequação e adição de visuais, e adição de comparativos. Os dados não foram alterados.

## Limitações e próximos passos

- A base é fictícia e o realizado termina em maio de 2023, então não é possível avaliar o ano completo para extrair insights mais robustos.
- O dashboard tem uma única página. Páginas de análise horizontal, vertical e de despesas seriam uma evolução natural.
- Foram realizadas apenas análises descritivas, mas seria interessante realizar também análises diagnóstica e prescritiva.

<div align="center">

### Autor

**Iago Gaiani** · Administrador de Empresas com foco em Análise de Dados

[LinkedIn](www.linkedin.com/in/iagogaiani) · [GitHub](https://github.com/iagogaiani)

</div>
