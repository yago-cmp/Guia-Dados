
```bash
$PROJECT_ID = "lab-da-academy"
$REGION = "us-central1"
$BUCKET_NAME = "$PROJECT_ID-bucket-yago"

$BQ_DATASET = "yago_bronze"
$BQ_TABLE = "yellow_taxi"
$CLOUDBUILD_BUCKET = "${PROJECT_ID}-yago-build"

$REPO_NAME = "repo-yago"
$JOB_NAME = "ingestao-yago"
$WORKFLOW_NAME = "workflow-yago"
$SCHEDULER_NAME = "ingestao-yago-trigger"

$IMAGE_URI = "$REGION-docker.pkg.dev/$PROJECT_ID/$REPO_NAME/${JOB_NAME}:latest"

$JOB_SA_EMAIL = "serv-acc-ingestao-yago@$PROJECT_ID.iam.gserviceaccount.com"
$WORKFLOW_SA_EMAIL = "serv-acc-workflows-yago@$PROJECT_ID.iam.gserviceaccount.com"
$SCHEDULER_SA_EMAIL = "serv-acc-scheduler-yago@$PROJECT_ID.iam.gserviceaccount.com"

gcloud config set project $PROJECT_ID

# 1. Build e envio da imagem Docker para o repositorio criado pelo dono
# (rode na pasta que contem main.py, Dockerfile e requirements.txt)
gcloud builds submit `
  --tag $IMAGE_URI ` # NAO USEI ASSIM!!!!!!!!
  --gcs-source-staging-dir="gs://$CLOUDBUILD_BUCKET/source" .
  
# 1. compilando pelo docker localmente e fazendo push
 gcloud auth configure-docker "$REGION-docker.pkg.dev"                          
 docker build -t $IMAGE_URI .
 docker push $IMAGE_URI                                                                                                                                             
# 2. Criacao do Cloud Run Job (8Gi de memoria para evitar OOM no DuckDB)
gcloud run jobs create $JOB_NAME `
  --image=$IMAGE_URI `
  --region=$REGION `
  --service-account=$JOB_SA_EMAIL `
  --memory=8Gi `
  --cpu=2 `
  --max-retries=1 `
  --task-timeout=900s `
  --set-env-vars="GCP_PROJECT_ID=$PROJECT_ID,GCS_BUCKET_NAME=$BUCKET_NAME,BQ_DATASET=$BQ_DATASET,BQ_TABLE=$BQ_TABLE,DEFAULT_FIRST_MONTH=2021-01,MAX_MONTHS_PER_RUN=12"

# 3. Deploy do Cloud Workflows (arquivo workflow.yaml na pasta atual)
gcloud workflows deploy $WORKFLOW_NAME `
  --source=workflow.yaml `
  --location=$REGION `
  --service-account=$WORKFLOW_SA_EMAIL

# 4. Criacao do agendamento quinzenal no Cloud Scheduler
gcloud scheduler jobs create http $SCHEDULER_NAME `
  --location=$REGION `
  --schedule="0 6 1,16 * *" `
  --time-zone="America/Sao_Paulo" `
  --uri="https://workflowexecutions.googleapis.com/v1/projects/$PROJECT_ID/locations/$REGION/workflows/$WORKFLOW_NAME/executions" `
  --http-method=POST `
  --headers="Content-Type=application/json" `
  --message-body='{\"argument\": \"{}\"}' `
  --oauth-service-account-email=$SCHEDULER_SA_EMAIL
```


```bash
# 1. Primeiro teste recomendado: ingerir apenas 1 mes sem chamar o Dataform
gcloud workflows run $WORKFLOW_NAME `
  --location=$REGION `
  --data='{\"start_month\": \"2024-01\", \"end_month\": \"2024-01\", \"run_dataform\": false}'

# 2. Backfill em lotes de ate 12 meses (apos publicar os modelos SQLX na branch main)
gcloud workflows run $WORKFLOW_NAME `
  --location=$REGION `
  --data='{\"start_month\": \"2021-01\", \"end_month\": \"2021-12\", \"run_dataform\": true, \"full_refresh\": true}'

# 3. Teste manual do agendamento quinzenal (apos backfill e branch main pronta)
gcloud scheduler jobs run $SCHEDULER_NAME --location=$REGION
```