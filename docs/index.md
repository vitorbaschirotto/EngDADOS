# Contextualizacao do Trabalho

## Introducao

Este trabalho apresenta a implementacao de um ambiente unico com **PySpark + JupyterLab** para estudo de arquiteturas Lakehouse com dois formatos de tabela amplamente utilizados:

- **Delta Lake**
- **Apache Iceberg**

O foco principal e demonstrar, de forma pratica e comparativa, como executar operacoes de manipulacao de dados (`INSERT`, `UPDATE` e `DELETE`) dentro do Apache Spark com garantias ACID.

## Objetivo

O objetivo geral e consolidar uma base pratica para engenharia de dados em Data Lake moderno, cobrindo:

1. configuracao de ambiente reproduzivel;
2. modelagem de um cenario de negocio simplificado;
3. implementacao de DDL e DML em Delta e Iceberg;
4. documentacao tecnica no formato MkDocs.

## Cenario de dados

Foi modelado um contexto de vendas com duas entidades relacionais:

- `clientes(id_cliente, nome, cidade)`
- `pedidos(id_pedido, id_cliente, valor_total, status, dt_pedido)`

No recorte do trabalho, a tabela `pedidos` foi materializada em dois formatos (Delta e Iceberg) para evidenciar comportamento de escrita e manutencao historica.

## Fonte de dados utilizada

A fonte inicial utilizada e **sintetica**, gerada em notebook com registros de pedidos (simulacao de sistema transacional).  
Essa abordagem permite reproducao simples e controle dos cenarios de `INSERT`, `UPDATE` e `DELETE`.

## Materiais de apoio

- Canal DataWay BR no YouTube
- Repositorios de referencia:
  - [spark-delta](https://github.com/jlsilva01/spark-delta)
  - [spark-iceberg](https://github.com/jlsilva01/spark-iceberg)

## Entregaveis

- Notebooks:
  - `notebooks/00_cenario_dados.ipynb`
  - `notebooks/01_delta_lake.ipynb`
  - `notebooks/02_apache_iceberg.ipynb`
- Site MkDocs com 4 paginas:
  - contextualizacao;
  - Apache Spark (PySpark);
  - Apache Iceberg;
  - Delta Lake.
- Guia de reproducao completo em `README.md`.
