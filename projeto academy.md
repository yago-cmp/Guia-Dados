# Pipeline de Dados
Completo para desafio da equipe de Data Analytics - Yago
## Ingestão
A ingestão será feita via Cloud Run Jobs, com datas de início e fim parametrizáveis. Um Backfill será inicialmente realizado para os anos de 2021, 2022, 2023, 2024, 2025 e 2026. A partir disso, as atualizações serão incrementais. 

Os links com os arquivos parquet, no site da TLC do governo de NYC, seguem um padrão bem definido, o que facilita a extração dos arquivos via script Python.

> `https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-09.parquet`
> `https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2023-08.parquet`

Eles são entregues via CloudFront, da AWS, o que possibilita verificar, a baixíssimo custo, se o conteúdo do link existe ou não via requisição **HEAD**. Isso é importante, pois os dados, que são mensais, **não possuem dia certo ou mês certo para serem lançados** (atraso de 2 ou 3 meses). É interessante **verificar**, por exemplo, a cada 15 dias **se os dados do próximo mês já foram adicionados**. Para saber exatamente qual o próximo mês, é possível fazer uma **requisição simples ao BQ para verificar qual o último mês ingerido** com sucesso, como **Watermark**. 

Os arquivos Parquet são salvos no **GCS** em um bucket em uma pasta "raw". Não é possível fazer o append simples para os dados do BQ pois **algumas colunas**, ao longo dos anos, **mudaram de nome** ou possuem algumas pequenas diferenças. Para resolver essa discrepância, forçamos um schema em cima desses arquivos raw, e os transformamos em arquivos "normal" (normalizados), usando DuckDB. Assim, fazemos um **Load Job** para a camada Bronze no BQ.

**As alterações no schema serão as seguintes:**
- Adição da coluna **cbd_congestion_fee** (FLOAT64), ela existe a partir de 2025, deve ser nula antes disso
- Adição da coluna **year_month** (DATE) para controle da origem do dado, para fácil acesso
- Fazer **lowercase** para todos os nomes de coluna
- passenger_count, RatecodeID, payment_type, VendorID, PULocationID e DOLocationID: **cast para INT64**

```
(Dica prática para quando for codar o BigQuery: se você criar `year_month` como `DATE` usando o primeiro dia do mês — ex.: `2026-09-01` — você consegue **particionar a tabela Bronze por mês** nessa coluna. Assim, a query de Watermark `SELECT MAX(year_month)` lê praticamente zero bytes por usar os metadados de partição, e reprocessar um mês inteiro vira um simples sobrescrever da partição `bronze_yellow_taxi$202609` no Load Job.)
```

**DEPLOY DO SCRIPT PARA O CLOUD RUN JOBS**
```
gcloud run jobs deploy pipeline-teste --source . --region us-east1 
```

trocar para o ambiente do projeto
```bash
gcloud config set project pipeline-teste
```
1. vars de ambiente, services e gcs/datasets
```bash
# Identificacao do projeto e regiao (altere para o projeto de destino na migracao)
$PROJECT_ID = "pipeline-teste-516323"
$REGION = "us-east1"
$BUCKET_NAME = "$PROJECT_ID-bucket-yago"

# E-mail do proprietario final do dashboard no Looker Studio (usado em projetos sem Organizacao)
$DASHBOARD_USER_EMAIL = "yago.campello@ipnet.cloud"

# Datasets Medallion (sem dataset separado de assertions; assertions ficam na silver/gold)
$BQ_DATASET = "yago_bronze"
$BQ_SILVER_DATASET = "yago_silver"
$BQ_GOLD_DATASET = "yago_gold"
$BQ_TABLE = "yellow_taxi"

# Nomes dos servicos
$REPO_NAME = "repo-yago"
$JOB_NAME = "ingestao-yago"
$WORKFLOW_NAME = "workflow-yago"
$DATAFORM_REPO = "dataform-yago"
$SCHEDULER_NAME = "ingestao-yago-trigger"

$IMAGE_URI = "$REGION-docker.pkg.dev/$PROJECT_ID/$REPO_NAME/${JOB_NAME}:latest"

# Nomes e e-mails das Service Accounts
$JOB_SA_NAME = "serv-acc-ingestao-yago"
$WORKFLOW_SA_NAME = "serv-acc-workflows-yago"
$DATAFORM_SA_NAME = "serv-acc-dataform-yago"
$SCHEDULER_SA_NAME = "serv-acc-scheduler-yago"

$JOB_SA_EMAIL = "$JOB_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"
$WORKFLOW_SA_EMAIL = "$WORKFLOW_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"
$DATAFORM_SA_EMAIL = "$DATAFORM_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"
$SCHEDULER_SA_EMAIL = "$SCHEDULER_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"

# Define o projeto ativo no gcloud
gcloud config set project $PROJECT_ID

# Habilita todas as APIs necessarias para o pipeline completo
gcloud services enable `
  run.googleapis.com `
  artifactregistry.googleapis.com `
  cloudbuild.googleapis.com `
  cloudscheduler.googleapis.com `
  workflows.googleapis.com `
  workflowexecutions.googleapis.com `
  dataform.googleapis.com `
  storage.googleapis.com `
  bigquery.googleapis.com

# Cria o bucket GCS (landing zone / raw) e os datasets no BigQuery na mesma regiao
gcloud storage buckets create "gs://$BUCKET_NAME" --location=$REGION
bq --location=$REGION mk --dataset "${PROJECT_ID}:${BQ_DATASET}"
bq --location=$REGION mk --dataset "${PROJECT_ID}:${BQ_SILVER_DATASET}"
bq --location=$REGION mk --dataset "${PROJECT_ID}:${BQ_GOLD_DATASET}"
```

2. service accounts
```bash
# ==============================================================================
# 2.1 Service Account de Ingestao (Cloud Run Job)
# ==============================================================================
gcloud iam service-accounts create $JOB_SA_NAME --display-name="Service Account Ingestao Yago"

# Permite ler, gravar e sobrescrever os arquivos Parquet brutos na pasta raw/ do bucket GCS
gcloud storage buckets add-iam-policy-binding "gs://$BUCKET_NAME" `
  --member="serviceAccount:$JOB_SA_EMAIL" `
  --role="roles/storage.objectAdmin"

# Permite executar Load Jobs e consultar o Watermark (SELECT MAX) no BigQuery
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$JOB_SA_EMAIL" `
  --role="roles/bigquery.jobUser"

# Restringe a criacao/escrita de tabelas e particoes apenas ao dataset yago_bronze
bq --location=$REGION query --use_legacy_sql=false `
  "GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_DATASET`` TO 'serviceAccount:$JOB_SA_EMAIL';"

# ==============================================================================
# 2.2 Service Account do Dataform (Transformacoes Bronze -> Silver -> Gold)
# ==============================================================================
gcloud iam service-accounts create $DATAFORM_SA_NAME --display-name="Service Account Dataform Yago"

# Permite ao Dataform executar queries e jobs de transformacao no BigQuery
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$DATAFORM_SA_EMAIL" `
  --role="roles/bigquery.jobUser"

# Leitura apenas na Bronze; escrita/edicao apenas na Silver e na Gold (menor privilegio)
bq --location=$REGION query --use_legacy_sql=false `
  "GRANT ``roles/bigquery.dataViewer`` ON SCHEMA ``$PROJECT_ID.$BQ_DATASET`` TO 'serviceAccount:$DATAFORM_SA_EMAIL'; GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_SILVER_DATASET`` TO 'serviceAccount:$DATAFORM_SA_EMAIL'; GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_GOLD_DATASET`` TO 'serviceAccount:$DATAFORM_SA_EMAIL';"

# Garante a criacao do Service Agent interno do Dataform no projeto
$PROJECT_NUMBER = (gcloud projects describe $PROJECT_ID --format="value(projectNumber)")
gcloud beta services identity create --service=dataform.googleapis.com --project=$PROJECT_ID

# Autoriza o Service Agent do Dataform a atuar como a SA customizada (serv-acc-dataform-yago)
gcloud iam service-accounts add-iam-policy-binding $DATAFORM_SA_EMAIL `
  --member="serviceAccount:service-$PROJECT_NUMBER@gcp-sa-dataform.iam.gserviceaccount.com" `
  --role="roles/iam.serviceAccountUser"

# Autoriza o Service Agent do Dataform a gerar tokens OAuth em nome da SA customizada
gcloud iam service-accounts add-iam-policy-binding $DATAFORM_SA_EMAIL `
  --member="serviceAccount:service-$PROJECT_NUMBER@gcp-sa-dataform.iam.gserviceaccount.com" `
  --role="roles/iam.serviceAccountTokenCreator"

# ==============================================================================
# 2.3 Service Account do Cloud Workflows (Orquestrador)
# ==============================================================================
gcloud iam service-accounts create $WORKFLOW_SA_NAME --display-name="Service Account Workflows Yago"

# Permite ao Workflow executar o Cloud Run Job passando a SA de ingestao com overrides
gcloud iam service-accounts add-iam-policy-binding $JOB_SA_EMAIL `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/iam.serviceAccountUser"

# Permite ao Workflow invocar o Dataform utilizando a SA dedicada do Dataform
gcloud iam service-accounts add-iam-policy-binding $DATAFORM_SA_EMAIL `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/iam.serviceAccountUser"

# Permite consultar o status e acompanhar a execucao do Cloud Run Job ate concluir
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/run.viewer"

# Permite compilar o repositorio do Dataform e disparar workflowInvocations
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/dataform.editor"

# Permite gravar logs de execucao do proprio Workflow no Cloud Logging
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/logging.logWriter"

# ==============================================================================
# 2.4 Service Account do Cloud Scheduler (Gatilho Quinzenal)
# ==============================================================================
gcloud iam service-accounts create $SCHEDULER_SA_NAME --display-name="Service Account Scheduler Yago"

# Permissao minima: permite apenas disparar execucoes do Cloud Workflows
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$SCHEDULER_SA_EMAIL" `
  --role="roles/workflows.invoker"

# ==============================================================================
# 2.5 Usuario Proprietario do Dashboard no Looker Studio (Projetos sem Organizacao)
# ==============================================================================
# Necessario no nivel do PROJETO para o Looker Studio rodar queries SQL no BigQuery
# (pule se o usuario ja for Owner/Editor do projeto)
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DASHBOARD_USER_EMAIL" `
  --role="roles/bigquery.jobUser"

# Restringe a leitura do usuario no dashboard apenas ao dataset yago_gold
# Ao criar a fonte de dados no Looker Studio, selecione "Credenciais do proprietario"
bq --location=$REGION query --use_legacy_sql=false `
  "GRANT ``roles/bigquery.dataViewer`` ON SCHEMA ``$PROJECT_ID.$BQ_GOLD_DATASET`` TO 'user:$DASHBOARD_USER_EMAIL';"
```

3. criar o repo no dataform
	- Acesse **BigQuery → Dataform** no projeto `$PROJECT_ID`.
	- Crie o repositório com **ID:** `dataform-yago` e **Região:** `us-east1`.
	- Crie um _Development workspace_ e clique em **Initialize workspace** para gerar o commit inicial na branch `main`.
	- Nas configurações do repositório / `workflow_settings.yaml`, aponte a execução para a Service Account `serv-acc-dataform-yago` e configure o dataset de _assertions_ para `yago_silver` (ou `yago_gold`).

4. criar o artifact registry e fazer build/enviar o script
```bash
gcloud artifacts repositories create $REPO_NAME `
  --repository-format=docker `
  --location=$REGION `
  --description="Imagens Docker dos pipelines de dados"

gcloud builds submit --tag $IMAGE_URI .
```

5. criar o cloud run job
```bash
# Cria o Job com 8Gi de memoria para evitar OOM no DuckDB em meses com maior volume de corridas
# MAX_MONTHS_PER_RUN=12 evita lotes muito longos em uma unica execucao dinamica
gcloud run jobs create $JOB_NAME `
  --image=$IMAGE_URI `
  --region=$REGION `
  --service-account=$JOB_SA_EMAIL `
  --memory=8Gi `
  --cpu=2 `
  --max-retries=1 `
  --task-timeout=900s `
  --set-env-vars="GCP_PROJECT_ID=$PROJECT_ID,GCS_BUCKET_NAME=$BUCKET_NAME,BQ_DATASET=$BQ_DATASET,BQ_TABLE=$BQ_TABLE,DEFAULT_FIRST_MONTH=2021-01,MAX_MONTHS_PER_RUN=12"

# Autoriza o Cloud Workflows a executar este Job com overrides (START_MONTH, END_MONTH e timeout)
# roles/run.developer e necessario pois roles/run.invoker nao inclui run.jobs.runWithOverrides
gcloud run jobs add-iam-policy-binding $JOB_NAME `
  --region=$REGION `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/run.developer"
```
6. fazer deploy do workflow
```bash
gcloud workflows deploy $WORKFLOW_NAME `
  --source=workflow.yaml `
  --location=$REGION `
  --service-account=$WORKFLOW_SA_EMAIL
```

6.
```bash
# Criar o agendamento quinzenal no Cloud Scheduler
gcloud scheduler jobs create http $SCHEDULER_NAME `
  --location=$REGION `
  --schedule="0 6 1,16 * *" `
  --time-zone="America/Sao_Paulo" `
  --uri="https://workflowexecutions.googleapis.com/v1/projects/$PROJECT_ID/locations/$REGION/workflows/$WORKFLOW_NAME/executions" `
  --http-method=POST `
  --headers="Content-Type=application/json" `
  --message-body='{\"argument\": \"{}\"}' `
  --oauth-service-account-email=$SCHEDULER_SA_EMAIL

# Disparar o Scheduler manualmente para testar
gcloud scheduler jobs run $SCHEDULER_NAME --location=$REGION
```

TESTES
```bash
# 1. Primeiro teste recomendado: ingerir apenas 1 mes sem acionar o Dataform
gcloud workflows run $WORKFLOW_NAME `
  --location=$REGION `
  --data='{\"start_month\": \"2024-01\", \"end_month\": \"2024-01\", \"run_dataform\": false}'

# 2. Exemplo de backfill em lote (ex.: 1 ano por vez, rodando Dataform ao final)
gcloud workflows run $WORKFLOW_NAME `
  --location=$REGION `
  --data='{\"start_month\": \"2021-01\", \"end_month\": \"2021-12\", \"run_dataform\": true, \"full_refresh\": true}'

# 3. Quando alterar o main.py no futuro, refaca o build e atualize o Job (e memoria, se precisar)
gcloud builds submit --tag $IMAGE_URI .
gcloud run jobs update $JOB_NAME `
  --image=$IMAGE_URI `
  --region=$REGION `
  --memory=8Gi

# 4. Somente apos concluir o backfill na Bronze e inicializar a branch 'main' no Dataform:
# Dispara o ciclo incremental completo via Scheduler manualmente
gcloud scheduler jobs run $SCHEDULER_NAME --location=$REGION
```

Carregar o arquivo csv estático no BigQuery que contém as zonas para referência como tabela taxi_zones na bronze.
```bash
bq load ` --source_format=CSV ` --skip_leading_rows=1 ` --replace ` --schema="LocationID:INTEGER,Borough:STRING,Zone:STRING,service_zone:STRING" ` "${PROJECT_ID}:yago_bronze.taxi_zones" ` .\taxi_zone_lookup.csv
```

## Carregamento



## Tratamento

### Bronze

### Silver

### Gold

**Q2** - O número de corridas, a soma de `total_amount` e a média de `trip_distance`. Todas as corridas desse dia, sem a regra de corrida válida.
``` SQL
select count(*) as num_corridas, sum(total_amount) as soma, avg(trip_distance) as media

from trips where cast(tpep_pickup_datetime as date) = '2022-01-15';
```

**Q3** - Para cada `payent_type` não nulo, número de corridas, a soma de  `total_amount` e ticket médio. Ordenado do maior número de corridas pro menor.
``` SQL
select payment_type, count(*) as num_corridas, sum(total_amount) as soma, avg(total_amount) as ticket_medio
from trips where payment_type is not null group by payment_type order by num_corridas DESC;
```

**Q4** - Qtd de corridas invalidas (geral) e individual para cada condição.
``` SQL
select

sum(case when
	not(trip_distance > 0) or
	not(total_amount > 0) or
	not(tpep_dropoff_datetime > tpep_pickup_datetime) or
	not(epoch(tpep_dropoff_datetime - tpep_pickup_datetime) > 60 and epoch(tpep_dropoff_datetime - tpep_pickup_datetime) < 10800) or
	not(PULocationID >= 1 and PULocationID <= 263) or
	not(DOLocationID >= 1 and DOLocationID <= 263)
then 1 else 0 end) as corridas_invalidas,

sum(case when
	not(trip_distance > 0)
then 1 else 0 end) as falha_distancia,

sum(case when
	not(total_amount > 0)
then 1 else 0 end) as falha_valor,

sum(case when
	not(tpep_dropoff_datetime > tpep_pickup_datetime)
then 1 else 0 end) as falha_ordem,

sum(case when
	not(epoch(tpep_dropoff_datetime - tpep_pickup_datetime) > 60 and epoch(tpep_dropoff_datetime - tpep_pickup_datetime) < 10800)
then 1 else 0 end) as falha_duracao,

sum(case when
	not(PULocationID >= 1 and PULocationID <= 263)
then 1 else 0 end ) as falha_origem,

sum(case when
	not(DOLocationID >= 1 and DOLocationID <= 263)
then 1 else 0 end) as falha_destino,

from trips;
```

**Q6** - 5 Zonas da cidade com mais corridas, corridas válidas e inválidas, com exceção aos destinos 264 e 265. Ordenado do maior para o menor.
``` SQL
select z.Zone, z.Borough, count(*) as qtd
from trips t
inner join zones z on z.LocationID = t.DOLocationID
where t.DOLocationID != 264 and t.DOLocationID != 265
group by z.Zone, z.Borough
order BY qtd desc
limit 5;
```

## Consumo
O Data Studio (Looker Studio) usa os dados do dataset Gold para montar um dashboard para visualização e exploração dos dados.

## Ideias Futuras
DAG no Airflow para substituir o schedule do Cloud Run e automatizar e agendar a ingestão, carregamento e tratamento. (???)