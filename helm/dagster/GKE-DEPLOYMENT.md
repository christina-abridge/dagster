# Dagster GKE Deployment Guide with Cloud SQL

This guide walks you through deploying Dagster on Google Kubernetes Engine (GKE) with Cloud SQL.

## Prerequisites

1. **GKE Cluster**: An existing GKE cluster with Workload Identity enabled
2. **Cloud SQL Instance**: A Cloud SQL PostgreSQL instance
3. **GCS Bucket**: For compute logs (optional but recommended)
4. **Tools**:
   - `gcloud` CLI configured
   - `kubectl` configured to access your cluster
   - `helm` v3+

## Architecture

This deployment uses:
- **Cloud SQL Proxy** as a sidecar container for secure database connections
- **Workload Identity** for secure, keyless authentication to GCP services
- **GCS** for compute log storage
- **K8sRunLauncher** for running jobs (no Celery/Redis needed)

## Step 1: Set Up Cloud SQL

### 1.1 Create Cloud SQL Instance (if not exists)

### 1.2 Get Connection Name

```bash
gcloud sql instances describe $INSTANCE_NAME --format="value(connectionName)"
# Output format: PROJECT_ID:REGION:INSTANCE_NAME
```

## Step 2: Set Up Workload Identity

### 2.1 Create GCP Service Account

```bash
export GSA_NAME="dagster-sa"
export NAMESPACE="dagster"

# Create GCP service account
gcloud iam service-accounts create $GSA_NAME \
  --display-name="Dagster Service Account" \
  --project=$PROJECT_ID

# Grant Cloud SQL Client role
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${GSA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"

# Grant Storage Object Admin for GCS logs (optional)
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${GSA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"
```

### 2.2 Bind Kubernetes Service Account to GCP Service Account

```bash
# Get your GKE cluster name
export CLUSTER_NAME="your-cluster-name"

# Create namespace
kubectl create namespace $NAMESPACE

# Allow Kubernetes service account to impersonate GCP service account
gcloud iam service-accounts add-iam-policy-binding \
  ${GSA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:${PROJECT_ID}.svc.id.goog[${NAMESPACE}/dagster]"
```

## Step 3: Create GCS Bucket (Optional)

## Step 4: Configure Helm Values

Edit `values-gke.yaml` and replace the following placeholders:

1. **Workload Identity Service Account**:
   ```yaml
   serviceAccount:
     annotations:
       iam.gke.io/gcp-service-account: "dagster-sa@YOUR_PROJECT_ID.iam.gserviceaccount.com"
   ```

2. **Cloud SQL Connection Name** (in all sidecar containers):
   ```yaml
   - "YOUR_PROJECT_ID:YOUR_REGION:YOUR_INSTANCE_NAME"
   ```

3. **PostgreSQL Password**:
   ```yaml
   postgresql:
     postgresqlPassword: "YOUR_DB_PASSWORD"
   ```

4. **GCS Bucket** (if using GCS for logs):
   ```yaml
   computeLogManager:
     config:
       gcsComputeLogManager:
         bucket: "YOUR_GCS_BUCKET_NAME"
   ```

## Step 5: Create Secrets

### Option A: Direct Kubernetes Secret

```bash
# Create secret with your database password
kubectl apply -f secrets.yaml -n marquez
```

### Option B: External Secrets Operator (Recommended for Production)

```bash
# Install External Secrets Operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets \
  external-secrets/external-secrets \
  -n external-secrets-system \
  --create-namespace

# Create secret in GCP Secret Manager
echo -n 'YOUR_DB_PASSWORD' | gcloud secrets create dagster-postgres-password \
  --data-file=- \
  --replication-policy="automatic"

# Grant access to the service account
gcloud secrets add-iam-policy-binding dagster-postgres-password \
  --member="serviceAccount:${GSA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

# Uncomment the ExternalSecret section in secrets.yaml and apply
```

## Step 6: Deploy Dagster

```bash
# Add Dagster Helm repository
helm repo add dagster https://dagster-io.github.io/helm
helm repo update

# Install or upgrade Dagster
helm upgrade --install dagster . \
  -f values-gke.yaml \
  --namespace $NAMESPACE \

# Check deployment status
kubectl get pods -n $NAMESPACE

# Get webserver service
kubectl get svc -n $NAMESPACE
```

## Step 7: Access Dagster UI

### Port Forward (for testing)

```bash
kubectl port-forward -n $NAMESPACE svc/dagster-dagster-webserver 8080:80
```

Then access at: http://localhost:8080

### Load Balancer (for production)

```bash
# Get external IP
kubectl get svc dagster-dagster-webserver -n $NAMESPACE
```

## Troubleshooting

### Check Cloud SQL Proxy Logs

```bash
# Check webserver logs
kubectl logs -n $NAMESPACE deployment/dagster-dagster-webserver -c cloud-sql-proxy

# Check daemon logs  
kubectl logs -n $NAMESPACE deployment/dagster-dagster-daemon -c cloud-sql-proxy
```

### Test Database Connection

```bash
# Exec into a pod
kubectl exec -it -n $NAMESPACE deployment/dagster-dagster-webserver -- /bin/bash

# Test connection (once inside)
psql -h 127.0.0.1 -U dagster -d dagster
```

### Verify Workload Identity

```bash
# Check service account annotation
kubectl get sa dagster -n $NAMESPACE -o yaml

# Should show: iam.gke.io/gcp-service-account annotation
```

## Upgrading

```bash
helm upgrade --install dagster . -f values-gke.yaml --namespace marquez
kubectl rollout restart deployment/dagster-dagster-user-deployments-<name> -n marquez
```

## Uninstalling

```bash
helm uninstall dagster -n $NAMESPACE
kubectl delete namespace $NAMESPACE
```

## Next Steps

1. Configure your user code deployments
2. Set up monitoring with GCP Cloud Monitoring
3. Configure alerting
4. Set up CI/CD for deployments
5. Configure backup strategy for Cloud SQL
6. Set up log aggregation with Cloud Logging

## Additional Resources

- [Dagster Kubernetes Documentation](https://docs.dagster.io/deployment/guides/kubernetes)
- [Cloud SQL Proxy Documentation](https://cloud.google.com/sql/docs/mysql/sql-proxy)
- [GKE Workload Identity](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)
- [External Secrets Operator](https://external-secrets.io/)

