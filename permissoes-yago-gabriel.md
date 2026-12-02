ola gabriel espero que esteja bem

rode esses comandos para me dar as permissoes necessarias pro meu pipeline!!!!
esse carlão simulator deve ser cansativo então tentei deixar tudo em um lugar só com passo a passo..!

adendos: 
- vou te pedir pra criar meu bucket e meu repositorio do artifact registry, porque não tem jeito, senão te pedir admin para esses recursos. não sei se isso é comum, se não for me avisa que eu peço admin, não tem problema..
- o scheduler não teve jeito, para criar o agendamento é necessário o admin


ENV, DEFINICOES E CRIACOES
```bash
$PROJECT_ID = "lab-da-academy"
$REGION = "us-central1"
$DEV_USER_EMAIL = "yago.campello@ipnet.cloud"

# Nomes dos datasets que JA EXISTEM no projeto
$BQ_DATASET = "yago_bronze"
$BQ_SILVER_DATASET = "yago_silver"
$BQ_GOLD_DATASET = "yago_gold"

# Recursos de infraestrutura que o dono cria uma unica vez
$BUCKET_NAME = "$PROJECT_ID-bucket-yago"
$CLOUDBUILD_BUCKET = "${PROJECT_ID}-yago-build"
$REPO_NAME = "repo-yago"

# Service Accounts do pipeline
$JOB_SA_NAME = "serv-acc-ingestao-yago"
$WORKFLOW_SA_NAME = "serv-acc-workflows-yago"
$DATAFORM_SA_NAME = "serv-acc-dataform-yago"
$SCHEDULER_SA_NAME = "serv-acc-scheduler-yago"

$JOB_SA_EMAIL = "$JOB_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"
$WORKFLOW_SA_EMAIL = "$WORKFLOW_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"
$DATAFORM_SA_EMAIL = "$DATAFORM_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"
$SCHEDULER_SA_EMAIL = "$SCHEDULER_SA_NAME@$PROJECT_ID.iam.gserviceaccount.com"

gcloud config set project $PROJECT_ID

# Habilita apenas as APIs necessarias para a arquitetura Medallion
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

# Cria o bucket de landing zone (raw) do pipeline no Cloud Storage

gcloud storage buckets create "gs://$BUCKET_NAME" --location=$REGION

# Garante a existencia do bucket de staging usado pelo 'gcloud builds submit'
# (evita precisar dar storage.admin ao desenvolvedor)

gcloud storage buckets create "gs://$CLOUDBUILD_BUCKET" --location=$REGION

# Cria o repositorio Docker no Artifact Registry
# (evita precisar dar artifactregistry.admin ao desenvolvedor)

gcloud artifacts repositories create $REPO_NAME `
  --repository-format=docker `
  --location=$REGION `
  --description="Imagens Docker dos pipelines de dados"
```

SERVICE ACCOUNTS E PERMISSOES
```bash
# ------------------------------------------------------------------------------
# 1. Service Account de Ingestao (Cloud Run Job)
# ------------------------------------------------------------------------------
gcloud iam service-accounts create $JOB_SA_NAME --display-name="Service Account Ingestao Yago"

# Justificativa: permite ao job salvar e sobrescrever os arquivos Parquet originais na pasta raw/ do bucket.
gcloud storage buckets add-iam-policy-binding "gs://$BUCKET_NAME" `
  --member="serviceAccount:$JOB_SA_EMAIL" `
  --role="roles/storage.objectAdmin"

# Justificativa: permite ao job executar Load Jobs e consultar o Watermark (SELECT MAX) no BigQuery.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$JOB_SA_EMAIL" `
  --role="roles/bigquery.jobUser"

# Justificativa: restringe a criacao/escrita de tabelas e particoes apenas ao dataset Bronze ja existente.
bq --location=$REGION query --use_legacy_sql=false `
  "GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_DATASET`` TO 'serviceAccount:$JOB_SA_EMAIL';"

# ------------------------------------------------------------------------------
# 2. Service Account do Dataform (Transformacoes Bronze -> Silver -> Gold)
# ------------------------------------------------------------------------------
gcloud iam service-accounts create $DATAFORM_SA_NAME --display-name="Service Account Dataform Yago"

# Justificativa: permite ao Dataform executar queries SQL de transformacao no BigQuery.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$DATAFORM_SA_EMAIL" `
  --role="roles/bigquery.jobUser"

# Justificativa: menor privilegio por camada — le apenas da Bronze e escreve apenas na Silver e na Gold.
bq --location=$REGION query --use_legacy_sql=false `
  "GRANT ``roles/bigquery.dataViewer`` ON SCHEMA ``$PROJECT_ID.$BQ_DATASET`` TO 'serviceAccount:$DATAFORM_SA_EMAIL'; GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_SILVER_DATASET`` TO 'serviceAccount:$DATAFORM_SA_EMAIL'; GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_GOLD_DATASET`` TO 'serviceAccount:$DATAFORM_SA_EMAIL';"

# Garante a criacao do Service Agent interno gerenciado pelo Dataform no projeto
$PROJECT_NUMBER = (gcloud projects describe $PROJECT_ID --format="value(projectNumber)")
gcloud beta services identity create --service=dataform.googleapis.com --project=$PROJECT_ID

# Justificativa: autoriza o servico gerenciado do Dataform a atuar como a SA dedicada (serv-acc-dataform-yago).
gcloud iam service-accounts add-iam-policy-binding $DATAFORM_SA_EMAIL `
  --member="serviceAccount:service-$PROJECT_NUMBER@gcp-sa-dataform.iam.gserviceaccount.com" `
  --role="roles/iam.serviceAccountUser"

# Justificativa: autoriza o servico gerenciado do Dataform a gerar tokens OAuth em nome da SA dedicada.
gcloud iam service-accounts add-iam-policy-binding $DATAFORM_SA_EMAIL `
  --member="serviceAccount:service-$PROJECT_NUMBER@gcp-sa-dataform.iam.gserviceaccount.com" `
  --role="roles/iam.serviceAccountTokenCreator"

# ------------------------------------------------------------------------------
# 3. Service Account do Cloud Workflows (Orquestrador)
# ------------------------------------------------------------------------------
gcloud iam service-accounts create $WORKFLOW_SA_NAME --display-name="Service Account Workflows Yago"

# Justificativa: obrigatoria para o Workflow disparar o Cloud Run Job passando a SA de ingestao com overrides.
gcloud iam service-accounts add-iam-policy-binding $JOB_SA_EMAIL `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/iam.serviceAccountUser"

# Justificativa: obrigatoria para o Workflow disparar o Dataform usando a SA dedicada do Dataform.
gcloud iam service-accounts add-iam-policy-binding $DATAFORM_SA_EMAIL `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/iam.serviceAccountUser"

# Justificativa: permite ao Workflow executar o Cloud Run Job passando overrides (START_MONTH, END_MONTH e timeout)
# e acompanhar o status ate a conclusao (roles/run.invoker nao suporta overrides).
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/run.developer"

# Justificativa: permite ao Workflow compilar o repositorio do Dataform e invocar as transformacoes SQL.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/dataform.editor"

# Justificativa: permite gravar os logs de execucao do proprio Workflow no Cloud Logging.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$WORKFLOW_SA_EMAIL" `
  --role="roles/logging.logWriter"

# ------------------------------------------------------------------------------
# 4. Service Account do Cloud Scheduler (Gatilho Quinzenal)
# ------------------------------------------------------------------------------
gcloud iam service-accounts create $SCHEDULER_SA_NAME --display-name="Service Account Scheduler Yago"

# Justificativa: permissao minima para o Scheduler apenas disparar execucoes do Cloud Workflows.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="serviceAccount:$SCHEDULER_SA_EMAIL" `
  --role="roles/workflows.invoker"
```

PERMISSOES PARA MIM
```BASH
# Justificativa: permite usar a CLI (gcloud/bq) consumindo a cota das APIs habilitadas no projeto.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/serviceusage.serviceUsageConsumer"

# Justificativa: permite rodar consultas de validacao no BigQuery e executar as queries do Looker Studio
# usando Credenciais do Proprietario (exigido no nivel do projeto).
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/bigquery.jobUser"

# Justificativa: permite inspecionar/ajustar tabelas na Bronze/Silver durante o desenvolvimento e ler a
# camada Gold no Looker Studio, sem acesso a outros datasets nem a gestao de IAM.
bq --location=$REGION query --use_legacy_sql=false `
  "GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_DATASET`` TO 'user:$DEV_USER_EMAIL'; GRANT ``roles/bigquery.dataEditor`` ON SCHEMA ``$PROJECT_ID.$BQ_SILVER_DATASET`` TO 'user:$DEV_USER_EMAIL'; GRANT ``roles/bigquery.dataViewer`` ON SCHEMA ``$PROJECT_ID.$BQ_GOLD_DATASET`` TO 'user:$DEV_USER_EMAIL';"

# Justificativa (Storage - Leitor de bucket): permite listar o bucket do pipeline e consultar metadados.
gcloud storage buckets add-iam-policy-binding "gs://$BUCKET_NAME" `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/storage.legacyBucketReader"

# Justificativa (Storage - Alterar/adicionar arquivos): permite criar, ler, sobrescrever e remover arquivos
# dentro do bucket do pipeline sem permissao para apagar o bucket ou alterar IAM.
gcloud storage buckets add-iam-policy-binding "gs://$BUCKET_NAME" `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/storage.objectUser"

# Justificativa (Storage - Staging do Cloud Build): necessarias para 'gcloud builds submit' enviar o codigo
# temporario ao bucket de build sem dar storage.admin no projeto inteiro.
gcloud storage buckets add-iam-policy-binding "gs://$CLOUDBUILD_BUCKET" `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/storage.legacyBucketReader"

gcloud storage buckets add-iam-policy-binding "gs://$CLOUDBUILD_BUCKET" `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/storage.objectUser"

# Justificativa (Artifact Registry): permite enviar e atualizar imagens Docker apenas no repositorio repo-yago,
# sem permissao para criar/apagar repositorios ou alterar IAM.
gcloud artifacts repositories add-iam-policy-binding $REPO_NAME `
  --location=$REGION `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/artifactregistry.writer"

# Justificativa (Cloud Build): permite disparar builds remotos do Dockerfile ('gcloud builds submit').
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/cloudbuild.builds.editor"

# Justificativa (Cloud Run): permite criar, atualizar e executar o Cloud Run Job sem poder alterar IAM.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/run.developer"

# Justificativa (Cloud Workflows): permite fazer deploy, atualizar e disparar testes/backfills no Workflow,
# sem poder alterar IAM.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/workflows.editor"

# Justificativa (Dataform): permite criar e gerenciar o repositorio, inicializar workspaces e desenvolver
# modelos SQLX sem permissao de alterar politicas IAM do servico.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/dataform.editor"

# Justificativa (Cloud Scheduler): unico papel que permite criar e ajustar agendamentos (o servico nao possui
# papel 'editor'); restrito a gestao de crons e nao concede controle de IAM sobre outros servicos.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/cloudscheduler.admin"

# Justificativa (Logs): permite visualizar logs do Cloud Build, Cloud Run Jobs e Workflows para depuracao.
gcloud projects add-iam-policy-binding $PROJECT_ID `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/logging.viewer"

# ------------------------------------------------------------------------------
# Delegacao de uso das 4 Service Accounts (obrigatoria para vincular cada SA ao criar o recurso)
# ------------------------------------------------------------------------------
# Justificativa: obrigatoria para vincular serv-acc-ingestao-yago ao criar/atualizar o Cloud Run Job.
gcloud iam service-accounts add-iam-policy-binding $JOB_SA_EMAIL `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/iam.serviceAccountUser"

# Justificativa: obrigatoria para vincular serv-acc-workflows-yago ao fazer deploy do Cloud Workflows.
gcloud iam service-accounts add-iam-policy-binding $WORKFLOW_SA_EMAIL `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/iam.serviceAccountUser"

# Justificativa: obrigatoria para vincular serv-acc-dataform-yago no repositorio e nas execucoes do Dataform.
gcloud iam service-accounts add-iam-policy-binding $DATAFORM_SA_EMAIL `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/iam.serviceAccountUser"

# Justificativa: obrigatoria para vincular serv-acc-scheduler-yago ao criar/editar o agendamento no Cloud Scheduler.
gcloud iam service-accounts add-iam-policy-binding $SCHEDULER_SA_EMAIL `
  --member="user:$DEV_USER_EMAIL" `
  --role="roles/iam.serviceAccountUser"
```

qualquer mudança te aviso!!! qualquer questionamento te respondo em ate 10 minutos uteis!! abracos