# Projeto_Engenharia_de_Dados_MBAPUCSP
Projeto final da aula de Engenharia de Dados do MBA-PUCSP

# Lakehouse de e-commerce com Neon (PostgreSQL)

Trabalho acadêmico: análise de vendas, entregas e avaliações com o dataset público da Olist (Kaggle).

## Arquitetura
CSV → Bronze (Parquet no Google Drive) → Silver (Neon) → Gold (Neon) → Gráficos

## Tecnologias
Google Colab, Python, DuckDB, Neon PostgreSQL, Matplotlib

## Como executar
1. Baixe o dataset da Olist e coloque os CSVs em `lakehouse-olist/raw` no Drive.
2. Crie os schemas no Neon: `CREATE SCHEMA silver; CREATE SCHEMA gold;`
3. Crie o segredo `NEON_URL` no Colab.
4. Execute o notebook de cima para baixo.

## Principais resultados
- SP lidera as vendas.
- O prazo médio de entrega vai de cerca de 9 dias (SP) a 29 (RR).
- Nota média: cerca de 4,3 no prazo e 2,3 com atraso.

## Limitações
Dados históricos; geolocalização, pagamentos e tradução de categorias
não foram usados na análise; a relação entre atraso e nota não prova causa.
