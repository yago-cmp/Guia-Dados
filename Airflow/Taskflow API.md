
### Variáveis de Contexto em Taskflow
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

### Xcom Args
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