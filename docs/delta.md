# Delta Lake

## Introducao

**Delta Lake** adiciona semantica transacional ao Data Lake por meio de log de transacoes, controle de versoes e confiabilidade para cargas de dados analiticas.

## DDL da tabela Delta

No cenario deste trabalho, a tabela de pedidos em Delta foi criada da seguinte forma:

```sql
CREATE TABLE IF NOT EXISTS pedidos_delta (
  id_pedido INT,
  id_cliente INT,
  valor_total DOUBLE,
  status STRING,
  dt_pedido DATE
) USING DELTA
LOCATION 'data/warehouse/pedidos_delta';
```

## Evidencia dos comandos DML

### INSERT

```sql
INSERT INTO pedidos_delta VALUES
  (1, 10, 150.0, 'ABERTO', DATE '2026-04-01'),
  (2, 11, 320.0, 'ABERTO', DATE '2026-04-02');
```

Insere novos registros de pedidos na tabela Delta.

### UPDATE

```sql
UPDATE pedidos_delta
SET status = 'FATURADO'
WHERE id_pedido = 1;
```

Atualiza o status de um pedido existente sem regravar toda a tabela.

### DELETE

```sql
DELETE FROM pedidos_delta
WHERE id_pedido = 2;
```

Remove linhas de forma transacional e auditavel.

## Validacao e auditoria

Para verificar o estado final dos dados e o historico de operacoes:

```sql
SELECT * FROM pedidos_delta ORDER BY id_pedido;
DESCRIBE HISTORY pedidos_delta;
```

## Analise

Os resultados mostram que o Delta Lake oferece:

- consistencia ACID em operacoes de escrita;
- rastreabilidade por historico de transacoes;
- praticidade para cenarios de manutencao incremental em Data Lake.

## Conclusao

No contexto do trabalho, o Delta Lake demonstrou uma abordagem robusta para manutencao de dados com SQL padrao no Apache Spark.

