# Painel de Gestão para Escritório de Advocacia

Projeto autoral de Business Intelligence desenvolvido do zero para analisar a gestão de um escritório de advocacia. Construí o relatório no **Power BI**, abrangendo preparação dos dados, modelagem, medidas DAX e apresentação visual em quatro páginas.

O objetivo é reunir informações financeiras, jurídicas e de atendimento para apoiar a leitura do desempenho e identificar pontos que merecem investigação pela gestão. O período analisado vai de janeiro de 2023 a dezembro de 2024.

**Ferramentas utilizadas:** Python, Excel, Power BI, Power Query e DAX.

> Projeto de portfólio com dados inteiramente fictícios, gerados por mim com Python. Nomes, valores e resultados representam um cenário simulado.

![Painel executivo com receita, resultado após custos, processos ativos, taxa de sucesso e NPS](painel-executivo.png)

[Ver o relatório completo em PDF](relatorio-advocacia.pdf)

## Perguntas de negócio

- Qual é o resultado após os custos diretos e a folha salarial estimada?
- Quais clientes e áreas jurídicas concentram a receita?
- Como receitas e despesas evoluem ao longo dos meses?
- Como a carteira de processos e seus desfechos variam entre os períodos?
- Como os clientes avaliam o atendimento e quantas respostas sustentam essa avaliação?

## Visões do relatório

| Página | Foco da análise | Uso na gestão |
| --- | --- | --- |
| Executiva | Indicadores financeiros, carteira de processos e satisfação | Acompanhar o panorama do negócio e direcionar análises |
| Financeira | Receita, custos, valores em atraso e participação por cliente e área | Investigar concentração de receita e pendências financeiras |
| Jurídica | Volume de processos, carteira ativa e desfechos | Acompanhar a movimentação da carteira e comparar períodos |
| Atendimento | Satisfação por cliente, distribuição de notas e NPS mensal | Identificar sinais de insatisfação e contextualizar as avaliações |

## Resultados e interpretação

Os resultados abaixo descrevem a base fictícia e ilustram o uso gerencial dos indicadores.

- **Financeiro.** O resultado do período após custos diretos e salários estimados foi de **R$ 207.941,06**, equivalente a **12,01% da receita**. O cálculo assume salários constantes para os seis advogados entre 2023 e 2024.
- **Jurídico.** A taxa de acordos foi de **28,57%** nos dois anos, com **2 acordos em 7 casos encerrados** em 2023 e **12 em 42** em 2024. O volume junto da taxa dá contexto à comparação.
- **Atendimento.** O NPS do período foi de **21,25 pontos**, com **80 respostas**. A evolução mensal inclui a quantidade de respostas ao passar o mouse sobre cada ponto, o que ajuda a interpretar oscilações em meses de baixo volume.

O resultado financeiro considera apenas os componentes descritos no modelo e não equivale a uma apuração contábil completa de lucro líquido. Na análise jurídica, o percentual de acordos permaneceu igual enquanto o volume de encerramentos aumentou. Essa comparação mostra a importância de apresentar quantidades junto às taxas. Já as oscilações mensais do NPS devem ser interpretadas considerando o tamanho da amostra.

## Desenvolvimento do projeto

### Preparação dos dados

Gerei os dados fictícios com **Python** para compor o cenário do escritório de advocacia. Utilizei tabelas em **Excel** como fonte do Power BI e o **Power Query** para importar os dados, promover cabeçalhos e definir os tipos das colunas. A base reúne clientes, advogados, áreas jurídicas, processos, lançamentos financeiros, atendimentos, satisfação e registros de horas.

### Modelagem e análise temporal

Estruturei o modelo com tabelas de fatos e dimensões, relacionando os registros operacionais aos cadastros e ao calendário para permitir análises por período e pelas dimensões do negócio.

A análise temporal considera o significado de cada evento. A data de abertura orienta a contagem de novos processos, a data de encerramento orienta a avaliação dos desfechos e o fim do período selecionado serve de referência para medir a carteira ativa.

### Indicadores em DAX

Desenvolvi medidas para receita, custos, resultado, margem, movimentação de processos e satisfação. Entre as regras de cálculo estão:

- **Resultado após custos diretos e folha estimada** — receita menos custos diretos e salários estimados para os meses selecionados.
- **Margem sobre a receita** — proporção desse resultado em relação à receita do período.
- **Taxa de acordos** — proporção de acordos entre os casos encerrados, acompanhada das quantidades que compõem o indicador.
- **NPS** — diferença entre promotores e detratores dividida pelo total de respostas, convertida para pontos na escala de −100 a 100.

Exemplo da medida que calcula a proporção usada no NPS:

```dax
NPS (Score) =
    DIVIDE(
        [NPS (Promotores)] - [NPS (Detratores)],
        [Total Respostas NPS]
    )
```

Essa medida retorna uma proporção entre −1 e 1. A conversão para pontos corresponde à multiplicação por 100.

### Visualização e validação

Organizei as quatro páginas com cartões de indicadores, gráficos, tabelas e filtros de período. Incluí a quantidade de respostas nas dicas de ferramentas da evolução do NPS para contextualizar as oscilações mensais.

Durante o desenvolvimento, conferi os totais por ano com a fonte, a composição do resultado financeiro e o comportamento das medidas com os filtros aplicados.

## Aprendizados

O projeto reuniu preparação de dados, modelagem, cálculo de indicadores e comunicação visual. As principais decisões analíticas envolveram a escolha da data adequada para cada indicador, a consideração dos meses na estimativa salarial e a apresentação de volumes junto às taxas.

Esse trabalho demonstra a aplicação de BI ao acompanhamento administrativo, financeiro e operacional, com indicadores que ajudam a formular perguntas e orientar investigações da gestão.

## Como consultar

- **[Relatório completo em PDF](relatorio-advocacia.pdf)** — apresentação das quatro páginas, acessível sem Power BI.
- **[Imagem do painel executivo](painel-executivo.png)** — prévia da visão geral.
- **[Arquivo Power BI (.pbix)](Painel_Gestao_Advocacia.pbix)** — baixe e abra no Power BI Desktop para explorar o painel interativo e o modelo.
- **[Geração dos dados com Python (.ipynb)](base_advogados.ipynb)** — notebook original da geração da base fictícia, utilizando pandas, NumPy, random e openpyxl.

O PDF é uma versão estática. Filtros, navegação e dicas de ferramentas do Power BI não são interativos nessa exportação.

Para gerar a planilha de origem, execute o notebook em um ambiente Python com pandas, NumPy e openpyxl instalados. Ele cria o arquivo `Dados_Advocacia_Modelo.xlsx` na pasta de execução. Para atualizar os dados do PBIX em outro computador, ajuste o caminho da fonte Excel no Power Query para a localização dessa planilha. O notebook preserva o código original de geração e usa a semente 42.

## Autor

Projeto desenvolvido por [Marc0sAntonio](https://github.com/Marc0sAntonio).
