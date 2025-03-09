# Core dependencies
npm install react react-dom react-router-dom axios

# UI components
npm install @heroicons/react

# Development dependencies
npm install --save-dev tailwindcss postcss autoprefixer
```
Cannot find module '@azure/ms-rest-azure-js' or its corresponding type declarations
```

## Troubleshooting.md

```markdown
# Troubleshooting

## Common Issues

### Login Failure

**Symptoms:**
- Unable to login to the system
- Login fails without specific error message
- Frontend shows proxy error

**Possible Causes:**
- Port mismatch between frontend proxy and backend server
- CosmosDB connection issues
- JWT configuration problems

**Solutions:**
1. Verify the frontend proxy is correctly set to match the backend port:
   ```json
   // In frontend/package.json
   "proxy": "http://localhost:8001"
   ```

2. Ensure backend is running on the expected port:
   ```bash
   PORT=8001 node server.js
   ```

3. Check CosmosDB connection string and credentials
4. Verify JWT configuration in environment variables

### File Upload Errors

**Symptoms:**
- File uploads fail with 500 Internal Server Error
- Files are not visible in file list after upload
- Processing shows as "failed" status

**Possible Causes:**
- Azure Storage connection issues
- Container permissions or existence issues
- File format validation issues

**Solutions:**
1. Verify Azure Storage connection string
2. Ensure containers exist and have proper permissions
3. Check file size limits and validate format restrictions
4. Review server logs for specific error messages

### AI Conversion Failures

**Symptoms:**
- Processing completes but with poor quality conversion
- System falls back to standard conversion consistently
- Log shows "AI-assisted conversion failed"

**Possible Causes:**
- Azure OpenAI API credential issues
- Model deployment problems
- Prompt format issues
- Unsupported file formats

**Solutions:**
1. Validate Azure OpenAI API credentials
2. Check if the model deployment is active
3. Verify the prompt format and ensure it's not too complex
4. Review logs for specific AI service errors