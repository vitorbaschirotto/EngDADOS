# Apache Iceberg

## Introducao

**Apache Iceberg** e um formato de tabela aberto para Data Lake com suporte a snapshots, evolucao de schema e operacoes ACID em engines como Apache Spark.

## DDL da tabela Iceberg

No trabalho, a tabela de pedidos em Iceberg foi criada com:

```sql
CREATE TABLE IF NOT EXISTS local.db.pedidos_iceberg (
  id_pedido INT,
  id_cliente INT,
  valor_total DOUBLE,
  status STRING,
  dt_pedido DATE
) USING iceberg;
```

## Evidencia dos comandos DML

### INSERT

```sql
INSERT INTO local.db.pedidos_iceberg VALUES
  (1, 20, 89.9, 'ABERTO', DATE '2026-04-01'),
  (2, 21, 249.9, 'ABERTO', DATE '2026-04-03');
```

Insere os registros iniciais de pedidos na tabela Iceberg.

### UPDATE

```sql
UPDATE local.db.pedidos_iceberg
SET status = 'PAGO'
WHERE id_pedido = 1;
```

Atualiza o status do pedido mantendo a consistencia transacional.

### DELETE

```sql
DELETE FROM local.db.pedidos_iceberg
WHERE id_pedido = 2;
```

Remove o pedido filtrado de forma segura e versionada.

## Validacao e snapshots

```sql
SELECT * FROM local.db.pedidos_iceberg ORDER BY id_pedido;
SELECT * FROM local.db.pedidos_iceberg.snapshots;
```

## Analise

No experimento, o Iceberg evidenciou:

- controle de versoes por snapshots;
- boa governanca para operacoes de alteracao de dados;
- interoperabilidade em ecossistemas de data lake abertos.

## Conclusao

Para o cenario proposto, o Apache Iceberg se mostrou adequado para manter historico de mudancas e garantir confiabilidade nas operacoes DML no Spark.
