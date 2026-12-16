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

### Método do Script

Usamos uma DAG de template, com alguns parâmetros em caixa alta. Eles serão substituídos por valores de forma dinâmica pelo Script de geração de DAGs. Esse valores estão dentro da pasta  `include/data` e possuem os 3 valores necessários: no caso, parte do id da dag, o intervalo e o input.

**Template**
```python
with DAG(
    f"process_DAG_ID_HOLDER",
    start_date=datetime(2022, 1, 1),
    schedule_interval="SCHEDULE_INTERVAL_HOLDER",
    catchup=False,
) as dag:

    @task
    def extract(filename):
        return filename

    @task
    def process(filename):
        return filename

    @task
    def send_email(filename):
        print(filename)
        return filename

    send_email(process(extract("INPUT_HOLDER")))
```

**Script**
```python
import json
import os
import shutil
import fileinput

TEMPLATE_FILE = 'include/templates/process_file.py'

for filename in os.listdir('include/data/'):
    if filename.endswith('.json'):
        config = json.load(open(f"include/data/{filename}"))
        new_dagfile = f"dags/process_{config['dag_id']}.py"
        shutil.copyfile(TEMPLATE_FILE, new_dagfile)
        for line in fileinput.input(new_dagfile, inplace=True):
            line = line.replace("DAG_ID_HOLDER", config['dag_id'])
            line = line.replace("SCHEDULE_INTERVAL_HOLDER", config['schedule_interval'])
            line = line.replace("INPUT_HOLDER", config['input'])
            print(line, end="")
```

**Input File**
```json
{
    "dag_id": "file_a",
    "schedule_interval": "@hourly",
    "input": "file_a.csv"
}
```

Basta rodar o script em python, que as DAGs dinâmicas são geradas com os parâmetros desejados.