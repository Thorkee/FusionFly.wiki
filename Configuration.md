# Configuration Guide

## Environment Variables

The system requires the following environment variables:

```
# Server configuration
PORT=8001
NODE_ENV=development|production

# Azure Storage
AZURE_STORAGE_CONNECTION_STRING="DefaultEndpointsProtocol=https;AccountName=fusionfly;AccountKey=xxxxx;EndpointSuffix=core.windows.net"
AZURE_STORAGE_CONTAINER_UPLOADS="uploads"
AZURE_STORAGE_CONTAINER_PROCESSED="processed"
AZURE_STORAGE_CONTAINER_RESULTS="results"

# Azure CosmosDB
COSMOS_ENDPOINT="https://fusionfly.documents.azure.com:443/"
COSMOS_KEY="xxxxx"
COSMOS_DATABASE="fusionfly-db"
USE_LOCAL_DB_FALLBACK=false

# Azure OpenAI
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_ENGINE=
AZURE_OPENAI_API_VERSION=
AI_ENABLED=true

# Authentication
JWT_SECRET=
JWT_EXPIRES_IN=

# Redis Queue
REDIS_HOST=
REDIS_PORT=
```