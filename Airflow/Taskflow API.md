
## Variáveis de Contexto em Taskflow
Para acessar variáveis de contexto, como ds ou ti, em DAGs Taskflow, temos duas opções:
#### Context/None
Podemos passar `**context` como parâmetro para a task, garantindo acesso a todas elas. Também é possível fazer isso instanciando como parâmetro None.

```python
from airflow.decorators import task

@task
def my_task(my_input: str, ds=None, ti=None, **context): # <<<<<<<<<<<<
    print(f"Input: {my_input}")
    print(f"Logical date (ds): {ds}")
    print(f"Task instance: {ti.task_id}")
    print(f"Run ID: {context['run_id']}")

# Only pass your own arguments; Airflow injects ds, ti, and context
my_task("hello")
```

#### Função get_current_context()
Também é possível acessar o contexto o chamando via função. Ela retorna o contexto como dicionário, e o salvando, podemos acessar qualquer um de seus valores disponíveis.

```python
from airflow.decorators import task
from airflow.operators.python import get_current_context

@task
def my_task():
    context = get_current_context() # <<<<<<<<<<<<<<
    print(context["ds"])
```

## Xcom Args

### Non-Taskflow
XCom Args são referências à XCom Values vindos de um Operator. Como os valores e os dados em Airflow só existem em tempo de execução, para estruturar um código com dependências de dados é necessário fazer referências. Essas referências são os XCom Args. A forma mais simples de usar eles é usando o .output.
**Exemplo com .output:**
```python
from datetime import datetime
from airflow import DAG
from airflow.providers.standard.operators.python import PythonOperator
from airflow.providers.standard.operators.bash import BashOperator

def multiplicar(valor):
    return valor * 2

with DAG(
    dag_id="xcom_arg_tradicional",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
) as dag:

    # 1. Produz o valor 42 no XCom (chave 'return_value')
    gerar_numero = PythonOperator(
        task_id="gerar_numero",
        python_callable=lambda: 42,
    )

    # 2. Passa .output diretamente -> mantém tipo int e cria dependência automática
    dobrar_numero = PythonOperator(
        task_id="dobrar_numero",
        python_callable=multiplicar,
        op_args=[gerar_numero.output], # <<<<<<<<<<<<<<<<<
    )

    # 3. Interpolado em f-string -> vira template Jinja (exige >> manual)
    exibir = BashOperator(
        task_id="exibir",
        bash_command=f"echo 'Resultado final: {dobrar_numero.output}'",
    )

    # Dependência obrigatória aqui por causa da f-string em `exibir`
    dobrar_numero >> exibir
```

Ao usar Task.output, o que é passado é uma referência que contém o id da Task e também a chave do valor XCom. Quando ele é passado como argumento (como em op_args), é criada uma dependência automática entre duas Tasks, como quando usamos a Taskflow API.
No exemplo apresentado, é passado o valor 42 como `return_value` da task gerar_numero.
Ao fazermos print(task.output), temos: `{{ task_instance.xcom_pull(task_ids='task', dag_id='dag', key='return_value') }}`. 

### Taskflow

Em operadores e DAGS Taskflow, os returns e parâmetros normais de funções já funcionam como XCOMs embutidos. Ao declarar a estrutura da DAG nas últimas linhas, encaixar uma task como parâmetro de outra já deixa implícita a relação e transferência de XCOMs.

```python
from datetime import datetime
from airflow.decorators import dag, task

@dag(start_date=datetime(2026, 1, 1), schedule=None, catchup=False)
def exemplo_taskflow_xcom():

    @task
    def gerar_numero() -> int:
        return 42

    @task
    def dobrar(valor: int) -> int:
        return valor * 2

    # `num` NÃO é o inteiro 42 agora — é um XComArg!
    num = gerar_numero()

    # Passa o XComArg para a próxima task (cria dependência e resolve como int)
    dobro = dobrar(num)

exemplo_taskflow_xcom()
```

Para passar **diversos valores como XCom Args**, fazemos da seguinte forma:
```python
 @task
   def t1():
       return 42

   @task(do_xcom_push=False)
   def t2(value: int) -> dict[str, int]:
       print(value)
       return {'my_val': 42, 'my_second_val': 56}
    
   @task
   def t3(first_value: int, second_value: int):
       print(first_value)
       print(second_value)

   values = t2(t1())

   t3(values['my_val'], values['my_second_val'])
```

### Taskflow & Non-Taskflow

```python
from airflow import DAG
from airflow.decorators import task
from airflow.providers.http.operators.http import SimpleHttpOperator

from datetime import datetime
import json

with DAG(
    "sharing_dag",
    start_date=datetime(2022, 1, 1),
    schedule="@daily",
    catchup=False,
) as dag:

    # Create a connection https://api.publicapis.org/
    get_api_results_task = SimpleHttpOperator(
        task_id="get_api",
        endpoint="/entries",
        do_xcom_push=True,
        http_conn_id="api",
        method="GET",
    )

    @task
    def parse_results(api_results):
        print(json.loads(api_results))

    parse_results(api_results=get_api_results_task.output)
```

### .map() Function

A função .map() utiliza de um XCom Args (o retorno de uma função ou task) e mapeia esses resultados com alguma outra função. Ou seja, ele aplica essa função em todos os itens retornados de forma igual, sem retrabalho/código copiado.

```python
from airflow import DAG
from airflow.providers.standard.operators.python import PythonOperator
from datetime import datetime

with DAG("map_dag", start_date=datetime(2022, 1, 1), schedule='@once'):

    start = PythonOperator(
        task_id='start',
        python_callable=lambda:['/usr/folder_a/','/usr/folder_b/','/usr/folder_c/']
    )

    new_list = start.output.map(lambda path: path + 'data/')

    end = PythonOperator(
        task_id='end',
        python_callable=lambda new_list: print([path for path in new_list]),
    )
```

### .zip() Function
A Função .zip() atua sobre os XCom Args (retornos de funções/tasks) e "conecta" ou "interlaça" as duas listas de retorno. No exemplo abaixo, são retornadas 3 tuplas: a primeira com os primeiros valores das listas (file_a, usr/local e .txt), e assim sucessivamente.

```python
from airflow.sdk import DAG, task
from airflow.providers.standard.operators.python import PythonOperator
from datetime import datetime

with DAG('dag', start_date=datetime(2022, 1, 1), schedule='@once', catchup=False):

    @task
    def get_path():
        return ['/usr/local/', '/bin/test/', '/home/me/']

    get_filenames = PythonOperator(
        task_id='get_filenames',
        python_callable=lambda: ['file_a', 'file_b', 'file_c']
    )

    @task
    def get_extensions():
        return ['.txt', '.zip', '.parquet']

    download = PythonOperator(
        task_id='download',
        python_callable=lambda file_a, file_b, file_c: print(f'{file_a} {file_b} {file_c}'),
        op_args=get_path().zip(get_filenames.output, get_extensions())
    )
```

