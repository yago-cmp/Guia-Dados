Task Groups são a melhor forma de organizar DAGs grandes e confusas. É possível agrupar as Tasks conforme o seu tipo, ou papel ao longo do processo da DAG, como por exemplo "Extração dos Dados" e "Transformação dos Dados". As Tasks continam existindo normalmente com todas as suas dependências, mas na UI do Airflow elas aparecem como grupos, podendo ser expandidos ou colapsados. Isso facilita a leitura de DAGs confusas.

### @task_group decorator

Basta declarar com um decorator, dentro da DAG, qual o id do grupo.
```python
@task_group(group_id="processamento")
def process_data():
	task1 = EmptyOperator()
	task2 = EmptyOperator()
	task1 >> task2
	
process_data()
```
É obrigatório instanciar o Task Group dentro da DAG.
### TaskGroup Context Manager

Essa abordagem funciona um pouco melhor com operadores tradicionais, e usa blocos With.
```python
with TaskGroup(group_id="processamento") as process_data:
	task1 = EmptyOperator()
	task2 = EmptyOperator()
	task1 >> task2
```
Não é necessário instanciar o grupo manualmente, pois isso já é feito de forma automática.

### Parâmetros
- ``group_id`` define o id do grupo;
- ``default_args`` passa argumentos gerais, para todas as tasks do grupo;
- ``tooltip`` é uma pequena documentação, um "about" para a UI do Airflow;
- ``prefix_group_id`` é uma flag que define que os task_ids terão um prefixo ´grupo.task´

### Dependências

Quase todos os tipos de dependências podem ser definidos, inclusive de grupos com grupos.
```python
from airflow.sdk import DAG, task_group
from airflow.providers.standard.operators.empty import EmptyOperator


@task_group(group_id="etl_pipeline")
def etl_group():
    extract = EmptyOperator(task_id="extract_data")
    transform = EmptyOperator(task_id="transform_data")
    load = EmptyOperator(task_id="load_data")

    extract >> transform >> load


with DAG("my_dag") as dag:
    start = EmptyOperator(task_id="start")
    end = EmptyOperator(task_id="end")

    start >> etl_group() >> end
```

#### Task -> TaskGroup
A Task se conecta a todas as Tasks root do grupo.
#### TaskGroup -> Task
Todas as Tasks finais do grupo se conectam à Task.

### Fluxo de dados e dependências
É possível passar parâmetros de entrada e de saída através de TaskGroups usando o decorator.
```python
@task
def get_file_path():
	return "/data/input.csv"

@task_group
def processamento (file_path: str):
	@task
	def read_file(path: str):
		return dados
	
	@task
	def tratar_dados(dados):
		return dados_limpos
	
	return tratar_dados(read_file(file_path)) # <<< group usa o path recebido
	
processamento(get_file_path()) # <<< passa o path como parametro para um group
```

É possível, também, passar diversos parâmetros de saída, como por exemplo resultados de várias DAGs, como um dicionário. Isso permite às tasks de fora decidir exatamente qual dessas saídas usar. No exemplo abaixo, duas Tasks retornam dados diferentes através de um Group.
```python
@task_group
def analytics_pipeline(data):
    @task
    def calculate_metrics(data):
        return {"avg": 42.5, "count": 1000}

    @task
    def generate_summary(data):
        return "Processing completed successfully"

    # Return multiple outputs as dictionary
    metrics = calculate_metrics(data)
    summary = generate_summary(data)

    return {
        "metrics": metrics,
        "summary": summary
    }

@task
def create_report(results):
    metrics = results["metrics"]
```