# AI Conversion Prompts

The system uses carefully crafted prompts to guide the Azure OpenAI model in converting data formats.

## Format Conversion Prompt

This prompt is used for the initial format conversion from source formats to JSONL:

```
function createConversionPrompt(sample: string, format: string, inputPath: string, outputPath: string): (ChatRequestSystemMessage | ChatRequestUserMessage)[] {
  return [
    { 
      role: 'system', 
      content: `You are an expert in data format conversion.
Your task is to convert data from the specified format to JSONL format.
Focus on practical implementation details that can be directly used in JavaScript/TypeScript code.
Provide only the necessary code for the conversion with appropriate error handling.`
    } as ChatRequestSystemMessage,
    {
      role: 'user',
      content: `I need you to convert a ${format.toUpperCase()} format file to JSONL format.

IMPORTANT: This is the only task - convert the source format to JSONL using the original data entries.

Here's a sample of the file content (first few lines only):
\`\`\`
${sample}
\`\`\`

IMPORTANT INSTRUCTIONS:
1. The above is only a SAMPLE. The full file that needs to be converted is located at: ${inputPath}
2. The converted JSONL output should be written to: ${outputPath}
3. Your solution should process the ENTIRE file at the input path, not just the sample provided
4. Each line of the original file should be converted to a valid JSON object on a single line in the output file
5. Preserve all original data fields in their appropriate formats
6. DO NOT include any sample data in your response

Please provide a comprehensive explanation of:
1. The ${format.toUpperCase()} format structure based on the sample
2. How to extract and convert the data to JSONL format
3. Any format-specific nuances or edge cases that need special handling

Your guidance will be used to implement the conversion process.`
    } as ChatRequestUserMessage
  ];
```

## Schema Standardization Prompt

This prompt is used for the second phase of conversion, which focuses on standardizing the schema:

```
System: You are a specialized AI assistant for GNSS and IMU data processing and standardization.
User: I have a partially processed [DATA_TYPE] data file in JSONL format that needs to be standardized according to our schema.
Here's a sample of the current JSONL content:
[JSONL_SAMPLE]

Please convert this to a standardized schema with the following requirements:
For GNSS data:
timestamp: ISO 8601 format (required)
latitude: decimal degrees (required)
longitude: decimal degrees (required)
altitude: meters above sea level (if available)
accuracy: horizontal accuracy in meters (if available)
satellites: number of satellites used (if available)
fix_type: GPS fix type (if available, e.g., "3d", "2d", "no_fix")
speed: ground speed in m/s (if available)
heading: direction in degrees from north (if available)

For IMU data:
timestamp: ISO 8601 format (required)
acceleration_x: acceleration in x-axis (m/s²)
acceleration_y: acceleration in y-axis (m/s²)
acceleration_z: acceleration in z-axis (m/s²)
gyroscope_x: angular velocity x-axis (rad/s)
gyroscope_y: angular velocity y-axis (rad/s)
gyroscope_z: angular velocity z-axis (rad/s)
magnetometer_x: magnetic field strength x-axis (if available)
magnetometer_y: magnetic field strength y-axis (if available)
magnetometer_z: magnetic field strength z-axis (if available)

Analyze the source data structure and map fields appropriately. If fields are missing or need conversion, handle that gracefully.
```

## Implementation in Code

These prompts are implemented in `aiService.ts`:

```typescript
function createConversionPrompt(sample: string, format: string): (ChatRequestSystemMessage | ChatRequestUserMessage)[] {
  return [
    { 
      role: 'system', 
      content: 'You are an expert in parsing and converting GNSS and IMU data formats.'
    } as ChatRequestSystemMessage,
    {
      role: 'user',
      content: `I need help converting a ${format} format file to JSONL format.
Here's a sample of the file content:
\`\`\`
${sample}
\`\`\`
Please analyze this data and provide a step-by-step explanation of how to convert it to JSONL format.
The output JSONL should have consistent field names and include any timestamp, position, and sensor data present in the original.
For GNSS data, extract latitude, longitude, altitude, timestamp, and any quality indicators.
For IMU data, extract acceleration, angular velocity, and timestamp information.
Format values appropriately (e.g., decimal coordinates, ISO timestamps).`
    } as ChatRequestUserMessage
  ];
}
```

## Prompt Optimization Techniques

The prompts are optimized for:

1. **Clarity**: Clear instructions reduce ambiguity
2. **Specificity**: Detailed field requirements improve accuracy
3. **Format Guidance**: Examples of expected output format
4. **Context Limitation**: Sample size is constrained to avoid token limits
5. **Temperature Control**: Low temperature (0.3) for consistency