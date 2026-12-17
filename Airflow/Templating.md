Templating é a técnica de passar informações para Tasks de forma dinâmica em tempo de execução. Em Airflow, é usado o método dos Jinja Templates. Basta usar:

```python
{{ runtime variables / functions }}
```

Por exemplo, a variável `{{ ds }}` insere dinâmicamente a data atual.

Quando, em execução, ocorre uma substituição, os valores ficam salvos no Airflow, na aba de **Rendered Templates** de cada DAG.

[Documentação Completa sobre Templates](https://airflow.apache.org/docs/apache-airflow/stable/templates-ref.html), com lista das **Runtime Variables** mais utilizadas.

Cada operador tem, em sua declaração, os campos **template_fields** e **template_ext**. Eles definem quais campos do operador podem receber valores via templates Jinja, e quais extensões de arquivos podem conter templates dentro de si.

**Exemplo com arquivo .sh e BashOperator**
```python
from airflow import DAG
from airflow.operators.bash import BashOperator

from datetime import datetime

with DAG ('template_dag', schedule_interval='@daily', start_date=datetime(2022,1,1), catchup=False) as dag:
	run_this = BashOperator(
	task_id="run_this"
	bash_command="scripts/script.sh"
	)
```

```bash
echo "Hoje é {{ data_interval_start.format('dddd') }}"
```

### User Defined Macros
São funções, variáveis ou objetos que, quando cadastrados dentro do parâmetro user_defined_macros, podem ser utilizados dentro de Jinja Templates.

**Exemplo utilizando uma função**
```python
from airflow import DAG
from airflow.operators.bash import BashOperator

from datetime import datetime

def days_to_now(data_interval_start, starting_date):
    return (data_interval_start - starting_date).days

with DAG ('template_dag', schedule_interval='@daily', start_date=datetime(2022,1,1), catchup=False, user_defined_macros={'days_to_now': days_to_now}) as dag:
	run_this = BashOperator(
	task_id="run_this"
	bash_command="echo dias desde {{ dag.start_date }}: {{ days_to_now(data_interval_start, dag.start_date)}}"
	)
```

Por padrão, Jinja Templates tem seu **resultado em Strings**. Isso pode ser problemático quando, por exemplo, a intenção é receber listas. para isso, usamos o `render_template_as_native_obj = True` como parâmetro na DAG. Dessa forma, código/objetos padrão python são aceitos e retornam normalmente. 