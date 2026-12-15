o Dynamic Task Mapping é uma ferramenta para criar e rodar tasks de forma dinâmica, muitas vezes produzindo cópias de um modelo pré-selecionado de task. O caso de uso principal é quando não se sabe exatamente a quantidade, nomes ou as especificidades das execuções.

### .expand( )
O expand é usado para multiplicar instâncias de dags. Na UI do Airflow, elas viram uma coletânea, que é indicada pelos colchetes [] logo após o seu nome. O expand aceita como parâmetro dicionários, listas e parâmetros XCom.

No exemplo abaixo, uma task simples é multiplicada por 3 ao passar a coleção de valores possíveis para o parâmetro ´File´.
```python
@dag(schedule=None, dag_id="exemplo_expand")
def exemplo_expand():
	@task
	def printar_arqs(file: str)
		print(file)
		
	arquivos = printar_arqs.expand(file=["ola", "fui", "expandido"])
```

Adicionando o código abaixo, agora não sabemos exatamente quantas ocorrências da task ocorrerão, pois elas dependem do tamanho da lista gerada pela task anterior.
```
	@task get_files():
		return ["arq_{n}" for n in range(random.randint(1,5))]
		
	# definição da ordem de precedencia implicita
	arquivos = printar_arqs.expand(file=get_files())
```

### .partial( )
É possível usar o .partial() para passar como parâmetro valores que não mudam, como chaves, nomes de projeto, constantes, etc. No exemplo abaixo, o valor parcial Y é passado para todas as taks na expansão `x=[1,2,3]`.
```python
added_values = add.partial(y=10).expand(x=[1, 2, 3])
# This results in add function being expanded to
# add(x=1, y=10)
# add(x=2, y=10)
# add(x=3, y=10)
```

É possível definir pelo partial a **quantidade máxima de execuções** paralelas via expand de uma task, cujo **default é 16**.
```python
Operator.partial(max_active_tis_per_dag=16).expand()
```

### Com Operadores Non-Taskflow
Ao utilizar Dynamic Task Mapping com operadores não taskflow (os tradicionais), é preciso passar os parâmetros de configuração da task via .partial(). Como ele envia de forma estática os parâmetros, ele é a forma ideal para passar para todas as intâncias as mesmas configurações. Com o Taskflow, isso já fica explícito na declaração da task.

No exemplo abaixo, temos um operador do Cloud Storage para o BQ (em formato tradicional), em que os parâmetros de configuração são passados via .partial. Isso só é necessário por conta do uso posterior do .expand().

Para utilizar os resultados, é necessário utilizar o sufixo .output ao chamar o operator.
```python
load_files = GCSToBigQueryOperator.partial(
    task_id="load_files",
    retries=2,
    bucket="my-bucket",
    destination_project_dataset_table="my_project.dataset.orders",
).expand(
    source_objects=[["a.csv"], ["b.csv"], ["c.csv"]]
)

# Must use .output to reference the mapped results downstream
summarize(load_files.output)
```
