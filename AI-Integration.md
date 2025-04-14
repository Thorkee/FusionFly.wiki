# AI Integration

FusionFly uses AI-assisted processing to handle complex or non-standard data formats. This page describes how AI is integrated into the data processing pipeline.

## Overview

The system uses three LLM (Large Language Model) stages for data processing:

![FusionFly LLM Pipeline](/wiki/public/assets/FYP_LLM_Pipeline_000.png)

1. **Format Conversion (First LLM)**: Converts raw data to JSONL format
2. **Location Extraction (Second LLM)**: Extracts location data from the JSONL format
3. **Schema Conversion (Third LLM)**: Converts location data to the standardized schema

Each stage includes validation and feedback mechanisms to improve conversion quality.

## Azure OpenAI Integration

The system uses Azure OpenAI API for the AI-assisted processing:

```javascript
// Environment variables in .env file
AZURE_OPENAI_ENDPOINT=https://<your-instance>.openai.azure.com
AZURE_OPENAI_API_KEY=<your-api-key>
AZURE_OPENAI_DEPLOYMENT_ID=<your-deployment-id>
AZURE_OPENAI_API_VERSION=2025-01-01-preview
```

## Implementation Status

### Format Conversion (First LLM)
- ✅ Script generation
- ✅ Validation
- ✅ Fallback mechanism
- ✅ Error feedback loop

### Location Extraction (Second LLM)
- ✅ Script generation
- ✅ Validation
- ✅ Fallback mechanism
- ✅ Error feedback loop

### Schema Conversion (Third LLM) - Enhanced Two-Submodule Approach
- ✅ **Submodule 1: Direct Schema Conversion**
  - ✅ Sample data extraction
  - ✅ Direct conversion to target schema format
  - ✅ Validation against schema requirements
  - ✅ Example generation for Submodule 2

- ✅ **Submodule 2: Transformation Script Generation**
  - ✅ Integration with Submodule 1 output
  - ✅ Script generation using converted examples
  - ✅ Full dataset transformation
  - ✅ Schema validation
  - ✅ Error handling and feedback loop

The two-submodule approach in the third LLM has been **fully implemented** in the codebase. The implementation can be found in:
- `backend/src/services/aiService.ts`: Functions `directSchemaConversion()` and `generateTransformationScript()`
- `backend/src/services/fileProcessingService.ts`: Integration of the submodules in the processing pipeline

## How the AI Pipeline Works

1. **Input Analysis**: The system analyzes the input file format
2. **Sample Extraction**: A small sample of data is extracted for AI processing
3. **Conversion Script Generation**: 
   - First LLM generates a script to convert the file to JSONL
   - Second LLM generates a script to extract location data
   - Third LLM's two submodules work together to convert to the final schema
4. **Execution**: The generated scripts are executed against the full dataset
5. **Validation**: Output is validated against expected format and structure
6. **Feedback Loop**: If validation fails, errors are fed back to the AI for improved retry

## AI Prompt Structure

For each LLM stage, a structured prompt is used to guide the AI:

1. **System Message**: Defines the task and constraints
2. **User Message**: Provides specific data and requirements
3. **Examples**: Shows expected input/output pairs
4. **Error Feedback**: Includes previous errors when retrying

See [Conversion Prompts](Conversion-Prompt) for detailed prompt examples.

## Error Handling

The system implements a robust error handling approach:

1. **Validation Errors**: Captured and categorized
2. **Structured Feedback**: Sent back to the LLM for retry
3. **Progressive Improvement**: Each retry includes more detailed guidance
4. **Max Retry Limits**: Prevents infinite loops (typically 3 attempts)

## Performance Considerations

- **Sample Size**: Limited to ~5 entries to stay within token limits
- **Script Caching**: Generated scripts are cached for similar inputs
- **Timeout Handling**: Maximum execution time for generated scripts
- **Resource Limits**: Memory and CPU constraints for script execution