Google Cloud (GCP) Setup Guide

A concise guide to set up Google Cloud for development and deployment.

⸻

1. Create a Google Cloud Project
	1.	Go to: https://console.cloud.google.com/
	2.	Click Select Project → New Project
	3.	Enter:
	•	Project Name
	•	Organization (optional)
	4.	Click Create

⸻

2. Install gcloud CLI

macOS

brew install --cask google-cloud-sdk

Ubuntu

sudo apt-get update && sudo apt-get install google-cloud-sdk -y

Verify

gcloud --version


⸻

3. Authenticate

gcloud auth login

Set default project:

gcloud config set project <PROJECT_ID>


⸻

4. Enable Required APIs

gcloud services enable \
  run.googleapis.com \
  iam.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  aiplatform.googleapis.com


⸻

5. Create Service Account

gcloud iam service-accounts create chatbot-sa \
  --display-name "Chatbot Service Account"

Grant roles:

gcloud projects add-iam-policy-binding <PROJECT_ID> \
  --member="serviceAccount:chatbot-sa@<PROJECT_ID>.iam.gserviceaccount.com" \
  --role="roles/aiplatform.user"


gcloud projects add-iam-policy-binding <PROJECT_ID> \
  --member="serviceAccount:chatbot-sa@<PROJECT_ID>.iam.gserviceaccount.com" \
  --role="roles/storage.admin"

⚠️ If key creation is disabled, use Workload Identity instead (recommended for Cloud Run).

⸻

6. Configure Docker & Artifact Registry

Create repository:

gcloud artifacts repositories create my-repo \
  --repository-format=docker \
  --location=us-central1

Authenticate Docker:

gcloud auth configure-docker us-central1-docker.pkg.dev


⸻

7. Build & Push Docker Image

docker build -t us-central1-docker.pkg.dev/<PROJECT_ID>/my-repo/app:latest .


docker push us-central1-docker.pkg.dev/<PROJECT_ID>/my-repo/app:latest


⸻

8. Deploy to Cloud Run

gcloud run deploy chatbot-service \
  --image us-central1-docker.pkg.dev/<PROJECT_ID>/my-repo/app:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated


⸻

9. Vertex AI Access (Gemini Models)

Ensure role:

roles/aiplatform.user

Test access (Python):

from google import genai

client = genai.Client(vertexai=True, project="<PROJECT_ID>", location="global")


⸻

10. Common Issues & Fixes

❌ Permission Denied
	•	Ensure API is enabled
	•	Check IAM roles

❌ Service Account Key Not Allowed
	•	Org policy blocks key creation
	•	Use Cloud Run default identity instead

❌ Docker Push Fails

gcloud auth configure-docker


⸻

11. Useful Commands

List projects:

gcloud projects list

List services:

gcloud services list

Check config:

gcloud config list


⸻

12. Cleanup Resources

Delete Cloud Run service:

gcloud run services delete chatbot-service --region us-central1

Delete Artifact Registry:

gcloud artifacts repositories delete my-repo --location=us-central1


⸻

Summary
	•	Create project
	•	Install & auth gcloud
	•	Enable APIs
	•	Setup service account
	•	Build & push Docker image
	•	Deploy to Cloud Run

⸻

Tip: Prefer IAM roles + Workload Identity over service account keys for production security.
