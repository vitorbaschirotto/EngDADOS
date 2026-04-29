# Trabalho: Apache Spark com Delta Lake e Apache Iceberg

Projeto academico com um unico ambiente **PySpark + JupyterLab**, cobrindo Delta Lake e Apache Iceberg com operacoes `INSERT`, `UPDATE` e `DELETE`.

## 1) Requisitos

- Python `3.11.x`
- Java `17` (obrigatorio para Spark 3.5)
- [Poetry](https://python-poetry.org/docs/#installation) `>=1.8`
- Git
- (Opcional) VS Code com extensoes:
  - Jupyter
  - Python

## 2) Estrutura do projeto

```text
spark-delta-iceberg-lab/
├─ docs/
│  ├─ index.md
│  ├─ pyspark.md
│  ├─ delta.md
│  └─ iceberg.md
├─ notebooks/
│  ├─ 00_cenario_dados.ipynb
│  ├─ 01_delta_lake.ipynb
│  └─ 02_apache_iceberg.ipynb
├─ data/
│  ├─ raw/
│  └─ warehouse/
├─ mkdocs.yml
└─ pyproject.toml
```

## 3) Setup do ambiente (Poetry)

```bash
# 1. entrar na pasta
cd spark-delta-iceberg-lab

# 2. instalar dependencias
poetry install

# 3. ativar shell virtual
poetry shell
```

## 4) Iniciar JupyterLab

```bash
poetry run jupyter lab
```

No VS Code, abra os notebooks em `notebooks/` e selecione o kernel Python do ambiente Poetry.

## 5) Bibliotecas e versoes

Principais versoes usadas:

- `pyspark==3.5.1`
- `delta-spark==3.2.0`
- `jupyterlab==4.2.5`
- `notebook==7.2.2`
- `mkdocs==1.6.1`
- `mkdocs-material==9.5.39`

## 6) Execucao dos notebooks

Ordem recomendada:

1. `notebooks/00_cenario_dados.ipynb` (contexto, ER e DDL)
2. `notebooks/01_delta_lake.ipynb` (Delta: INSERT/UPDATE/DELETE)
3. `notebooks/02_apache_iceberg.ipynb` (Iceberg: INSERT/UPDATE/DELETE)

## 7) Rodar MkDocs local

```bash
poetry run mkdocs serve
```

Acesse [http://127.0.0.1:8000](http://127.0.0.1:8000).

## 8) Publicar no GitHub Pages

1. Crie o repositorio remoto no GitHub.
2. Faça push da branch principal.
3. Execute:

```bash
poetry run mkdocs gh-deploy
```

URL esperada:

```text
https://<seu-usuario>.github.io/spark-delta-iceberg-lab/
```

## 9) Referencias

- DataWay BR (YouTube)
- [Repositorio spark-delta](https://github.com/jlsilva01/spark-delta)
- [Repositorio spark-iceberg](https://github.com/jlsilva01/spark-iceberg)
