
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