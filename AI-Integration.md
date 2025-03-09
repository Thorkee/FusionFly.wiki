# AI Integration

FusionFly uses Azure OpenAI to enhance data processing capabilities.

## AI Service Architecture

The AI service integrates with Azure OpenAI API to provide intelligent file format conversion. The service follows these steps:

1. Extract a sample from the input file (first 10 lines or 2KB)
2. Determine file type (GNSS or IMU) based on filename and content heuristics
3. Create a conversion prompt specific to the format
4. Send prompt to Azure OpenAI API with the file sample
5. Receive and process AI guidance for conversion
6. Apply conversion to generate standardized JSONL output
7. Store results in Azure Blob Storage

## Implementation Details

The AI service implementation is in `backend/src/services/aiService.ts` and provides:

- Sample extraction from input files
- Format detection heuristics
- Azure OpenAI API integration
- Response processing
- Output validation

The core function is `aiAssistedConversion()`:

```typescript
export async function aiAssistedConversion(
  inputPath: string, 
  outputPath: string, 
  format: string
): Promise<{ success: boolean, output_path?: string, error?: string }> {
  console.log(`Attempting AI-assisted conversion for ${format} format`);
  
  // First conversion will focus only on format conversion
  console.log('First conversion stage: Format conversion only');
  
  try {
    // Read a sample of the input file
    const sample = await readFileSample(inputPath, 10, 2048);
    if (!sample) {
      return { success: false, error: 'Failed to read input file' };
    }

    // Create the prompt for AI conversion
    const messages = createConversionPrompt(sample, format);

    // Call Azure OpenAI API
    const result = await client.getChatCompletions(deploymentName, messages, {
      temperature: 0.3,
      maxTokens: 800
    });

    // Extract and process the AI response
    const conversionLogic = result.choices[0].message?.content || '';
    
    // Store the guidance and create JSONL output
    // [Implementation details...]
    
    return { success: true, output_path: tempOutputPath };
  } catch (error) {
    return { success: false, error: error instanceof Error ? error.message : String(error) };
  }
}
```

## Integration with Processing Pipeline

The AI service is integrated with the file processing pipeline in `fileProcessingService.ts`:

1. AI-assisted conversion is attempted first before standard conversion
2. Success or failure determines whether to use fallback methods
3. Results from AI processing are validated before returning

## Performance Considerations

- AI processing adds latency but improves accuracy
- Samples are limited to reduce API costs
- Caching of similar formats improves performance
- Graceful fallback maintains system reliability