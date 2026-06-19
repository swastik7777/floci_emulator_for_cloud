Floci Setup Guide: Run AWS, Azure, and GCP Services Locally

Floci is a free, open-source local cloud emulator. It allows students and developers to practice cloud services locally without using a real cloud account for every experiment. This is useful for learning, testing, interview preparation, and building mini cloud projects without worrying about billing.

Floci currently provides separate emulators for AWS, Azure, and GCP. AWS runs on port 4566, Azure on 4577, and GCP on 4588. The official Floci website positions it as a local emulator suite for all three clouds.

Important Links
Official Floci Website:
AWS Floci Page:
Azure Floci Page:
GCP Floci Page:
Floci GitHub Organization:
AWS Services Supported by Floci:
Prerequisites

Before setting up Floci, install Docker because the easiest way to run Floci locally is through Docker containers.

Step 1: Install Docker Desktop

Download Docker Desktop:

After installing Docker Desktop:

Create a Docker account
Login inside Docker Desktop
Keep Docker Desktop running in the background

Check installation:

docker --version

Check Docker is running:

docker ps

If docker ps works without error, Docker is ready.

Part 1: Setup Floci for AWS
Description

Floci AWS is a local AWS emulator. It runs on port 4566 and acts as a drop-in replacement for AWS testing tools like AWS CLI, SDKs, Terraform, CDK, etc.

Endpoint:

http://localhost:4566
Step 1: Install AWS CLI

Install AWS CLI:

Check installation:

aws --version
Step 2: Configure Dummy AWS Credentials
aws configure

Use:

AWS Access Key ID: test
AWS Secret Access Key: test
Default region name: us-east-1
Default output format: json
Step 3: Run Floci AWS
docker run --rm -p 4566:4566 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  floci/floci:latest

Detached mode:

docker run -d --name floci-aws \
  -p 4566:4566 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  floci/floci:latest

Check:

docker ps
Step 4: Set AWS Endpoint
Mac/Linux
export AWS_ENDPOINT_URL=http://localhost:4566
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_DEFAULT_REGION=us-east-1
Windows PowerShell
$env:AWS_ENDPOINT_URL="http://localhost:4566"
$env:AWS_ACCESS_KEY_ID="test"
$env:AWS_SECRET_ACCESS_KEY="test"
$env:AWS_DEFAULT_REGION="us-east-1"
Step 5: Practice S3
aws s3 mb s3://my-data-bucket
aws s3 ls

Create file:

echo "order_id,amount" > orders.csv
echo "1,500" >> orders.csv
echo "2,900" >> orders.csv

Upload:

aws s3 cp orders.csv s3://my-data-bucket/raw/orders.csv

List:

aws s3 ls s3://my-data-bucket/raw/

Download:

aws s3 cp s3://my-data-bucket/raw/orders.csv downloaded_orders.csv
Step 6: Practice SQS

Create queue:

aws sqs create-queue --queue-name orders-queue

Get URL:

QUEUE_URL=$(aws sqs get-queue-url --queue-name orders-queue --query 'QueueUrl' --output text)

Send message:

aws sqs send-message \
  --queue-url $QUEUE_URL \
  --message-body '{"order_id":101,"amount":1500}'

Receive:

aws sqs receive-message --queue-url $QUEUE_URL
Step 7: Stop AWS Floci
docker stop floci-aws
docker rm floci-aws
Part 2: Setup Floci for Azure
Description

Floci Azure (floci-az) runs on port 4577 and emulates Azure-like services such as Storage, Cosmos DB, AKS, Functions, etc.

Step 1: Install Azure CLI
az version
Step 2: Run Azure Emulator
docker run -d --name floci-azure \
  -p 4577:4577 \
  floci/floci-az:latest
docker logs floci-azure
Step 3: Set Connection String
Mac/Linux
export AZURE_STORAGE_CONNECTION_STRING="DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=test;BlobEndpoint=http://127.0.0.1:4577/devstoreaccount1;"
Windows PowerShell
$env:AZURE_STORAGE_CONNECTION_STRING="DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=test;BlobEndpoint=http://127.0.0.1:4577/devstoreaccount1;"
Step 4: Install Extension
az extension add --name storage-preview
Step 5: Blob Storage Practice
az storage container create \
  --name raw-data \
  --connection-string "$AZURE_STORAGE_CONNECTION_STRING"

Upload:

az storage blob upload \
  --container-name raw-data \
  --name customers/customers.csv \
  --file customers.csv \
  --connection-string "$AZURE_STORAGE_CONNECTION_STRING"

List:

az storage blob list \
  --container-name raw-data \
  --connection-string "$AZURE_STORAGE_CONNECTION_STRING" \
  --output table

Download:

az storage blob download \
  --container-name raw-data \
  --name customers/customers.csv \
  --file downloaded_customers.csv \
  --connection-string "$AZURE_STORAGE_CONNECTION_STRING"
Step 6: Stop Azure Floci
docker stop floci-azure
docker rm floci-azure
Part 3: Setup Floci for GCP
Description

Floci GCP runs on port 4588 and supports Cloud Storage, Pub/Sub, Firestore, IAM, etc.

Step 1: Install GCP CLI
gcloud --version
Step 2: Run GCP Emulator
docker run -d --name floci-gcp \
  -p 4588:4588 \
  floci/floci-gcp:latest
docker logs floci-gcp
Step 3: Environment Variables
Mac/Linux
export STORAGE_EMULATOR_HOST=http://localhost:4588
export GOOGLE_CLOUD_PROJECT=floci-local
Windows PowerShell
$env:STORAGE_EMULATOR_HOST="http://localhost:4588"
$env:GOOGLE_CLOUD_PROJECT="floci-local"
Step 4: Python GCS Test
pip install google-cloud-storage
import os
from google.cloud import storage

os.environ["STORAGE_EMULATOR_HOST"] = "http://localhost:4588"

client = storage.Client(project="floci-local")
bucket = client.create_bucket("my-gcp-bucket")

blob = bucket.blob("raw/hello.txt")
blob.upload_from_string("Hello from Floci GCP Storage")

for item in bucket.list_blobs():
    print(item.name)

Run:

python gcp_storage_test.py
Step 5: Pub/Sub Test
pip install google-cloud-pubsub
import os
from google.cloud import pubsub_v1

os.environ["PUBSUB_EMULATOR_HOST"] = "localhost:4588"

project_id = "floci-local"
topic_id = "orders-topic"

publisher = pubsub_v1.PublisherClient()
topic_path = publisher.topic_path(project_id, topic_id)

publisher.create_topic(request={"name": topic_path})

future = publisher.publish(topic_path, b"Order received")
print(future.result())

Run:

python pubsub_test.py
Step 6: Stop GCP Floci
docker stop floci-gcp
docker rm floci-gcp
Optional: Floci CLI
curl -fsSL https://floci.io/install.sh | sh

Windows:

irm https://floci.io/install.ps1 | iex
