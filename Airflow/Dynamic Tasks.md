Com as Dynamic DAGs, é possível criar cópias de cada DAG com a passagem de parâmetros. É possível, por exemplo, criar tipos diferentes de DAGs para tipos diferentes de arquivos, alterando a forma como eles são tratados através de parâmetros, mas mantendo a arquitetura geral da solução da DAG. É preciso saber de antemão os valores dinâmicos, como tipos de arquivos ou nomes de tabelas.

### Método do Único Arquivo
Como demonstrado abaixo, são criadas DAGs que possuem um set dinâmico de parâmetros (tanto dados quanto configs). Isso fica fácil utilizando os dicionários do Python, como foi definido em PIPELINES. Todos os 3 parâmetros são recebidos por uma função de criação de dag (create_etl_dag), que utiliza esses valores. Ao fim do arquivo é declarado um Loop que itera sobre os conjuntos de PIPELINES e que passa os parâmetros para a função criadora. O uso de na linha da declaração é obrigatório para que o Airflow reconheça cada DAG criada como discreta no arquivo, ou seja, como se elas tivessem sido declaradas de forma global no arquivo.

``` python
from datetime import datetime
from airflow.decorators import dag, task

# Configuration driving the dynamic DAGs
PIPELINES = [
    {"name": "sales", "schedule": "@daily", "source": "s3://bucket/sales"},
    {"name": "inventory", "schedule": "@hourly", "source": "s3://bucket/inventory"},
    {"name": "customers", "schedule": "@weekly", "source": "s3://bucket/customers"},
]


def create_etl_dag(dag_id: str, schedule: str, source: str):
    @dag(
        dag_id=dag_id,
        schedule=schedule,
        start_date=datetime(2026, 1, 1),
        catchup=False,
        tags=["dynamic", "etl"],
    )
    def dynamic_etl():
        @task
        def extract(src: str) -> dict:
            print(f"Extracting data from {src}")
            return {"source": src, "rows": 100}

        @task
        def transform(raw_data: dict) -> dict:
            print(f"Transforming {raw_data['rows']} rows from {raw_data['source']}")
            raw_data["rows"] = raw_data["rows"] * 2
            return raw_data

        @task
        def load(clean_data: dict):
            print(f"Loading {clean_data['rows']} rows into warehouse")

        # Wire the 3 tasks together
        raw = extract(source)
        clean = transform(raw)
        load(clean)

    return dynamic_etl()

# Loop to generate and register each DAG in the module's global scope
for config in PIPELINES:
    dag_id = f"etl_{config['name']}"
    globals()[dag_id] = create_etl_dag(
        dag_id=dag_id,
        schedule=config["schedule"],
        source=config["source"],
    )
```

