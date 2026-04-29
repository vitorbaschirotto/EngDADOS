# Apache Spark (PySpark)

## Introducao

**Apache Spark** e um mecanismo de processamento distribuido orientado a desempenho.  
Com **PySpark**, e possivel desenvolver pipelines e consultas SQL usando Python, mantendo escalabilidade para grandes volumes de dados.

## Papel do PySpark neste trabalho

No projeto, o Spark atua como camada de execucao para:

- criar e gerenciar tabelas em formatos lakehouse;
- executar comandos DDL e DML;
- permitir comparacao pratica entre Delta Lake e Apache Iceberg;
- registrar resultados e validacoes nos notebooks.

## Metodologia aplicada

Foi adotado ambiente local com `SparkSession` em `local[*]`, extensoes de Delta e Iceberg habilitadas, e catalogo Iceberg configurado em modo Hadoop.  
Com essa configuracao unica, os dois formatos podem ser avaliados no mesmo fluxo de experimento.

## Sessao base de inicializacao

```python
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder
    .appName("spark-lakehouse-lab")
    .master("local[*]")
    .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension,org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions")
    .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
    .config("spark.sql.catalog.local", "org.apache.iceberg.spark.SparkCatalog")
    .config("spark.sql.catalog.local.type", "hadoop")
    .config("spark.sql.catalog.local.warehouse", "data/warehouse")
    .getOrCreate()
)
```

> Nos notebooks, as dependencias Java de Delta e Iceberg sao resolvidas por `spark.jars.packages`, facilitando reproducao sem setup manual de JARs.

## Resultado esperado

Ao final da execucao dos notebooks, o estudante consegue:

- criar tabelas de forma declarativa;
- realizar operacoes de escrita e manutencao (`INSERT`, `UPDATE`, `DELETE`);
- consultar estado atual e historico/snapshots de cada formato.
