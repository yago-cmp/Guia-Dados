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