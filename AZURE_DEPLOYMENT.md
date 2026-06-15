# Azure Deployment Guide

This guide explains how to deploy the Order REST API to Azure Container Apps.

## Prerequisites

- Azure CLI installed ([Install Guide](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli))
- Azure subscription
- Docker installed (for local testing)

## Deployment Options

### Option 1: Automated Deployment Script (Recommended)

The easiest way to deploy is using the provided deployment script:

```bash
./deploy-azure.sh
```

This script will:
1. Create an Azure Resource Group
2. Create an Azure Container Registry (ACR)
3. Build and push the Docker image to ACR
4. Create a Log Analytics workspace for monitoring
5. Create a Container Apps environment
6. Deploy the application as a Container App
7. Configure auto-scaling (1-3 replicas)
8. Set up health checks and monitoring

**After deployment completes**, the script will output:
- Application URL
- API documentation URL
- JWT secret (save this securely!)
- Commands for updating and monitoring

### Option 2: Manual Deployment

#### Step 1: Create Resource Group

```bash
az group create \
  --name order-api-rg \
  --location eastus
```

#### Step 2: Create Azure Container Registry

```bash
az acr create \
  --resource-group order-api-rg \
  --name orderapiregistry \
  --sku Basic \
  --admin-enabled true
```

#### Step 3: Build and Push Image

```bash
az acr build \
  --registry orderapiregistry \
  --image order-rest-api:latest \
  --file Dockerfile \
  .
```

#### Step 4: Create Container Apps Environment

```bash
# Create Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group order-api-rg \
  --workspace-name order-api-logs \
  --location eastus

# Get workspace credentials
WORKSPACE_ID=$(az monitor log-analytics workspace show \
  --resource-group order-api-rg \
  --workspace-name order-api-logs \
  --query customerId -o tsv)

WORKSPACE_KEY=$(az monitor log-analytics workspace get-shared-keys \
  --resource-group order-api-rg \
  --workspace-name order-api-logs \
  --query primarySharedKey -o tsv)

# Create Container Apps environment
az containerapp env create \
  --name order-api-env \
  --resource-group order-api-rg \
  --location eastus \
  --logs-workspace-id $WORKSPACE_ID \
  --logs-workspace-key $WORKSPACE_KEY
```

#### Step 5: Deploy Container App

```bash
# Get ACR credentials
ACR_USERNAME=$(az acr credential show --name orderapiregistry --query username -o tsv)
ACR_PASSWORD=$(az acr credential show --name orderapiregistry --query passwords[0].value -o tsv)
ACR_SERVER=$(az acr show --name orderapiregistry --query loginServer -o tsv)

# Generate JWT secret
JWT_SECRET=$(openssl rand -base64 32)

# Create Container App
az containerapp create \
  --name order-rest-api \
  --resource-group order-api-rg \
  --environment order-api-env \
  --image $ACR_SERVER/order-rest-api:latest \
  --target-port 8000 \
  --ingress external \
  --registry-server $ACR_SERVER \
  --registry-username $ACR_USERNAME \
  --registry-password $ACR_PASSWORD \
  --cpu 0.5 \
  --memory 1.0Gi \
  --min-replicas 1 \
  --max-replicas 3 \
  --env-vars \
    DATABASE_URL="sqlite:////app/data/orders.db" \
    SECRET_KEY="$JWT_SECRET"
```

### Option 3: CI/CD with Azure Pipelines

Use the provided `azure-pipelines.yml` file:

1. Create a new pipeline in Azure DevOps
2. Connect to your GitHub repository
3. Select the `azure-pipelines.yml` file
4. Update the variables:
   - `containerRegistry`: Your ACR name
   - `dockerRegistryServiceConnection`: Your service connection name
5. Create service connections for:
   - Azure Container Registry
   - Azure subscription
6. Run the pipeline

## Configuration

### Environment Variables

The application uses these environment variables:

- `DATABASE_URL`: SQLite database path (default: `sqlite:////app/data/orders.db`)
- `SECRET_KEY`: JWT secret key for token signing (MUST be set in production)

### Updating Environment Variables

```bash
az containerapp update \
  --name order-rest-api \
  --resource-group order-api-rg \
  --set-env-vars SECRET_KEY="your-new-secret-key"
```

## Monitoring and Logs

### View Application Logs

```bash
az containerapp logs show \
  --name order-rest-api \
  --resource-group order-api-rg \
  --follow
```

### View Metrics

```bash
az monitor metrics list \
  --resource /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/order-api-rg/providers/Microsoft.App/containerApps/order-rest-api \
  --metric-names Requests
```

### Health Check

The application exposes a health check endpoint at `/health`:

```bash
curl https://<your-app-url>/health
```

## Scaling

### Manual Scaling

```bash
az containerapp update \
  --name order-rest-api \
  --resource-group order-api-rg \
  --min-replicas 2 \
  --max-replicas 5
```

### Auto-scaling Rules

The default configuration scales between 1-3 replicas based on HTTP traffic.

## Updating the Application

### Update with New Image

```bash
# Build new image
az acr build \
  --registry orderapiregistry \
  --image order-rest-api:latest \
  .

# Update container app
az containerapp update \
  --name order-rest-api \
  --resource-group order-api-rg \
  --image orderapiregistry.azurecr.io/order-rest-api:latest
```

## Database Persistence

**IMPORTANT**: The current configuration uses SQLite with ephemeral storage. For production:

1. **Option A**: Use Azure Database for PostgreSQL
   - Update `DATABASE_URL` to PostgreSQL connection string
   - Update `requirements.txt` to include `psycopg2-binary`
   - Update `app/database.py` to remove SQLite-specific settings

2. **Option B**: Use Azure Storage for SQLite file
   - Mount Azure Files as a volume
   - Update volume configuration in deployment

## Security Considerations

1. **JWT Secret**: Always use a strong, randomly generated secret in production
2. **HTTPS**: Container Apps provides automatic HTTPS
3. **Authentication**: All endpoints except `/`, `/health`, `/register`, `/login` require authentication
4. **Database**: Consider migrating to PostgreSQL for production use

## Costs

Estimated monthly costs (as of 2024):
- Container Apps: ~$30-50/month (1-3 replicas, 0.5 CPU, 1GB RAM)
- Container Registry: ~$5/month (Basic tier)
- Log Analytics: ~$2-10/month (depending on log volume)

**Total**: ~$37-65/month

## Troubleshooting

### Application won't start

Check logs:
```bash
az containerapp logs show --name order-rest-api --resource-group order-api-rg --tail 100
```

### Can't access the application

Verify ingress is enabled:
```bash
az containerapp show --name order-rest-api --resource-group order-api-rg --query properties.configuration.ingress
```

### Database issues

The SQLite database is ephemeral. For persistent storage, migrate to PostgreSQL or use Azure Files.

## Cleanup

To delete all resources:

```bash
az group delete --name order-api-rg --yes --no-wait
```

## Support

For issues or questions:
- Check application logs
- Review Azure Container Apps documentation
- Open an issue in the GitHub repository