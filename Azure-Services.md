# Azure Services Integration

FusionFly exclusively uses Azure cloud services for storage, processing, and AI capabilities.

## Azure Blob Storage

The system exclusively uses Azure Blob Storage for file storage, with no local fallback. The implementation includes:

- Three containers: `uploads` (raw files), `processed` (conversion results), and `results` (analysis outputs)
- Direct uploads from memory for small files and streaming for large files
- Proper content type detection and metadata handling
- Secure URLs for file access

Key configuration:
```
AZURE_STORAGE_CONNECTION_STRING="DefaultEndpointsProtocol=https;AccountName=fusionfly;AccountKey=xxxxx;EndpointSuffix=core.windows.net"
AZURE_STORAGE_CONTAINER_UPLOADS="uploads"
AZURE_STORAGE_CONTAINER_PROCESSED="processed"
AZURE_STORAGE_CONTAINER_RESULTS="results"
```

Implementation in `blobStorageService.ts`:

```typescript
export async function uploadFile(
  filePath: string, 
  blobName: string, 
  containerName: string = uploadsContainer
): Promise<string> {
  if (!blobServiceClient) {
    throw new Error('BlobServiceClient is not initialized. Cannot upload file.');
  }

  try {
    const containerClient = blobServiceClient.getContainerClient(containerName);
    const blockBlobClient = containerClient.getBlockBlobClient(blobName);
    
    // Create a readable stream from the file
    const fileStream = fs.createReadStream(filePath);
    
    // Upload the file
    await blockBlobClient.uploadStream(
      fileStream,
      undefined, // Default buffer size
      undefined, // Default concurrency
      {
        blobHTTPHeaders: {
          blobContentType: getContentType(filePath)
        }
      }
    );
    
    console.log(`File ${blobName} uploaded to ${containerName} container`);
    
    // Return the URL of the blob
    return blockBlobClient.url;
  } catch (error) {
    console.error(`Error uploading file ${blobName} to ${containerName}:`, error);
    throw error;
  }
}
```

## Azure CosmosDB

User authentication and management relies on Azure CosmosDB:

- Database: `fusionfly-db`
- Container: `users` (with `/email` partition key)
- Schema includes: id, email, name, password (hashed), role, timestamps
- JWT token-based authentication

Key configuration:
```
COSMOS_ENDPOINT="https://fusionfly.documents.azure.com:443/"
COSMOS_KEY="xxxxx"
COSMOS_DATABASE="fusionfly-db"
USE_LOCAL_DB_FALLBACK=false
```

## Azure OpenAI

Azure OpenAI services provide AI processing capabilities:

Key configuration:
```
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_ENGINE=
AZURE_OPENAI_API_VERSION=
AI_ENABLED=true
```

Implementation:
```typescript
// Create OpenAI client
const client = new OpenAIClient(
  endpoint,
  new AzureKeyCredential(apiKey)
);

// Call Azure OpenAI API
const result = await client.getChatCompletions(deploymentName, messages, {
  temperature: 0.3,
  maxTokens: 800
});
```