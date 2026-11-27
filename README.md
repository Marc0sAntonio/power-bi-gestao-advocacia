# Painel de Gestão para Escritório de Advocacia

Relatório em **Power BI** para acompanhar a carteira de processos, o resultado financeiro e a qualidade do atendimento. O painel reúne indicadores de janeiro de 2023 a dezembro de 2024, com visões executiva, jurídica, financeira e de atendimento.

![Painel executivo com receita, resultado após custos, processos ativos, taxa de sucesso e NPS](painel-executivo.png)

[Ver o relatório completo em PDF](relatorio-advocacia.pdf)

## O que o painel mostra

- **Financeiro.** O resultado do período após custos diretos e salários estimados foi de **R$ 207.941,06**, equivalente a **12,01% da receita**. O cálculo assume salários constantes para os seis advogados entre 2023 e 2024.
- **Jurídico.** A taxa de acordos foi de **28,57%** nos dois anos, com **2 acordos em 7 casos encerrados** em 2023 e **12 em 42** em 2024. O volume junto da taxa dá contexto à comparação.
- **Atendimento.** O NPS do período foi de **21,25 pontos**, com **80 respostas**. A evolução mensal inclui a quantidade de respostas ao passar o mouse sobre cada ponto, o que ajuda a interpretar oscilações em meses de baixo volume.

## Modelagem e validação

Usei **Excel** como fonte, **Power Query** para importar e tipar as tabelas e **DAX** para calcular os indicadores. O modelo separa os lançamentos financeiros, os processos, os atendimentos e as respostas de satisfação.

- Ajustei o custo salarial para considerar os meses selecionados e reconciliei receita, custos, folha e resultado com a base.
- Usei a data de abertura para contar novos processos, a data de encerramento para avaliar desfechos e o fim do período para medir a carteira ativa.
- Validei os totais por ano com os registros da planilha de origem e acrescentei o volume de respostas à análise de NPS.
