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
7. Return the code only, no other text or comments

Your guidance will be used to implement the conversion process.`
    } as ChatRequestUserMessage
  ];
```

## Schema Standardization Prompt

This prompt is used for the second phase of conversion, which focuses on standardizing the schema:

```
function createStructuredConversionPrompt(sample: string, format: string, inputPath: string, outputPath: string): (ChatRequestSystemMessage | ChatRequestUserMessage)[] {
  // Define the exact schemas as specified
  const gnssSchema = `{"gnss_data":{"type":"array","items":{"type":"object","properties":{"time_unix":{"type":"number"},"position_lla":{"type":"object","properties":{"latitude_deg":{"type":"number","minimum":-90,"maximum":90},"longitude_deg":{"type":"number","minimum":-180,"maximum":180},"altitude_m":{"type":"number"}},"required":["latitude_deg","longitude_deg","altitude_m"]},"clock_error_estimate":{"type":"number"},"dop":{"type":"number"}},"required":["time_unix","position_lla"]}}}`;
  
  const imuSchema = `{"imu_data":{"type":"array","items":{"type":"object","properties":{"time_unix":{"type":"number"},"linear_acceleration":{"type":"object","properties":{"x":{"type":"number"},"y":{"type":"number"},"z":{"type":"number"}},"required":["x","y","z"]},"angular_velocity":{"type":"object","properties":{"x":{"type":"number"},"y":{"type":"number"},"z":{"type":"number"}},"required":["x","y","z"]},"orientation":{"type":"object","properties":{"w":{"type":"number"},"x":{"type":"number"},"y":{"type":"number"},"z":{"type":"number"}},"required":["w","x","y","z"]}},"required":["time_unix","linear_acceleration","angular_velocity","orientation"]}}}`;
  
  // Select the appropriate schema based on format
  const schemaToUse = format.toLowerCase().includes('imu') ? imuSchema : gnssSchema;
  const dataType = format.toLowerCase().includes('imu') ? 'IMU' : 'GNSS';
  
  return [
    { 
      role: 'system', 
      content: `You are an expert in data format conversion and standardization.
Your task is to convert the input data to a precisely structured JSON format that follows the provided schema.
You must ensure that all output data conforms exactly to the schema requirements.
Do not deviate from the specified schema structure under any circumstances.`
    } as ChatRequestSystemMessage,
    {
      role: 'user',
      content: `I need you to convert a ${dataType} data file to a structured JSONL format that strictly adheres to this exact schema:

${schemaToUse}

Here's a sample of the input file content:
\`\`\`
${sample}
\`\`\`

CRITICAL REQUIREMENTS:
1. The full input file is located at: ${inputPath}
2. The converted output file should be written to: ${outputPath}
3. You MUST follow the schema EXACTLY as specified - do not add, remove, or rename any fields
4. For GNSS data, ensure that:
   - time_unix is a number representing the Unix timestamp in milliseconds
   - position_lla contains latitude_deg, longitude_deg, and altitude_m fields exactly as specified
   - Fill clock_error_estimate and dop with appropriate values from the source or reasonable defaults
5. For IMU data, ensure that:
   - time_unix is a number representing the Unix timestamp in milliseconds
   - linear_acceleration, angular_velocity, and orientation objects have the exact structure specified
6. Process the ENTIRE file at the input path
7. Provide ONLY the conversion code needed - no additional text or comments

The output must be a single JSON object that strictly follows the provided schema with no deviations.`
    } as ChatRequestUserMessage
  ];
```