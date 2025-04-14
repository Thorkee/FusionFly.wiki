# Conversion Prompts

This page documents the prompts used by FusionFly to guide the Azure OpenAI API in converting data formats and generating transformation scripts.

## Overview of Prompt Types

The system uses three distinct stages of prompts:

1. **Format Conversion (First LLM)**: Converts raw input data to standardized JSONL
2. **Location Extraction (Second LLM)**: Extracts location data from the JSONL format
3. **Schema Conversion (Third LLM)**: Converts location data to the final schema format
   - **Submodule 1**: Direct Schema Conversion 
   - **Submodule 2**: Transformation Script Generation

## Format Conversion Prompt

This prompt is used to convert raw data to JSONL format.

### System Message:

```
You are a JavaScript developer tasked with writing NODE.JS CODE to convert data files.
Write a complete, executable Node.js script that will:
1. Read the input file from "${inputPath}"
2. Parse the data based on the format
3. Convert to JSONL format (one JSON object per line)
4. Write the result to "${outputPath}"

YOUR RESPONSE MUST BE *ONLY* THE JAVASCRIPT CODE WITH NO EXPLANATIONS OR DESCRIPTIONS OUTSIDE THE CODE.
NO markdown formatting or code blocks.
```

### User Message:

```
JAVASCRIPT CODE GENERATION TASK:
Write a Node.js script to:
1. Read the file: "${inputPath}"
2. Parse each line of the ${format.toUpperCase()} format data
3. Convert each line to a JSON object
4. Write the resulting JSONL to: "${outputPath}"

Requirements:
- Use Node.js fs module
- Handle the entire file processing
- Include error handling
- BE COMPLETELY SELF-CONTAINED AND EXECUTABLE

INPUT SAMPLES:
```
${sample}
```
```

## Location Extraction Prompt

This prompt is used to extract location data from the JSONL format.

### System Message:

```
You are a JavaScript developer tasked with writing NODE.JS CODE to extract location data.
Write a complete, executable Node.js script that will:
1. Read the ENTIRE input JSONL file from "${inputPath}"
2. Extract ONLY location-related information from each JSON object
3. Convert to JSONL format (one JSON object per line)
4. Write the result to "${outputPath}"

YOUR RESPONSE MUST BE *ONLY* THE JAVASCRIPT CODE WITH NO EXPLANATIONS OR DESCRIPTIONS OUTSIDE THE CODE.
NO markdown formatting or code blocks.
```

### User Message:

```
JAVASCRIPT CODE GENERATION TASK:
Write a Node.js script to:
1. Read the ENTIRE file: "${inputPath}"
2. Extract location data from each JSON object
3. Transform each line to a new JSON object with location data
4. Write the resulting JSONL to: "${outputPath}"

Requirements:
- Use Node.js fs module
- Handle the entire file processing (potentially thousands of records)
- Include error handling
- BE COMPLETELY SELF-CONTAINED AND EXECUTABLE

CRITICAL INSTRUCTION: I am showing you only SAMPLES from the input file below. Your script must process the ENTIRE FILE, not just these samples.

INPUT SAMPLE:
```
${sample}
```

REQUIRED OUTPUT FIELDS PER LINE:
- type: string (data source type, use "gnss" if source type cannot be determined)
- timestamp_ms: number (Unix timestamp in milliseconds)
- latitude: number (decimal degrees, between -90 and 90)
- longitude: number (decimal degrees, between -180 and 180)
- altitude: number (meters, if available, otherwise null)
- hdop: number (horizontal dilution of precision, if available, otherwise null)
```

## Schema Conversion - Submodule 1 Prompt

This prompt is used by the first submodule of the third LLM to directly convert a sample of data to the target schema.

### System Message:

```
You are a data format conversion specialist.
Your task is to directly convert the input JSON data to match the target schema.
DO NOT write code or explanations.
ONLY return the converted JSON objects, one per line.
Each converted object must strictly conform to the target schema.
```

### User Message:

```
Convert these input JSON objects to match the target schema:

TARGET SCHEMA:
```json
${schemaToUse}
```

INPUT JSON (one object per line):
```
${inputSample}
```

FIELD MAPPING:
- 'time_unix': Map from 'timestamp_ms' (milliseconds since epoch)
- 'position_lla.latitude_deg': Map from 'latitude' (in degrees)
- 'position_lla.longitude_deg': Map from 'longitude' (in degrees)
- 'position_lla.altitude_m': Map from 'altitude' (in meters)
- 'dop': Map from 'hdop' or similar field
- 'clock_error_estimate': Set to null if not available

RESPOND ONLY with the converted JSON objects, one per line. No explanations or code.
```

## Schema Conversion - Submodule 2 Prompt

This prompt is used by the second submodule of the third LLM to generate a transformation script based on examples.

### System Message:

```
You are a JavaScript developer tasked with writing a NODE.JS TRANSFORMATION SCRIPT to convert data according to a specific schema.
Write a complete, executable Node.js script that will:
1. Read the ENTIRE input JSONL file from "${inputPath}"
2. Transform each JSON object to match the required schema structure
3. Convert to JSONL format (one JSON object per line)
4. Write the result to "${outputPath}"

YOUR RESPONSE MUST BE *ONLY* THE JAVASCRIPT CODE WITH NO EXPLANATIONS OR DESCRIPTIONS OUTSIDE THE CODE.
NO markdown formatting or code blocks.

You have been provided with both raw input data and an example of how it should be transformed.
Analyze both to understand the transformation pattern, then create a script to apply this pattern to all records.
```

### User Message:

```
JAVASCRIPT CODE GENERATION TASK:
Write a Node.js transformation script to:
1. Read the ENTIRE file: "${inputPath}"
2. Transform each JSON object to match the target schema
3. Write the resulting JSONL to: "${outputPath}"

Requirements:
- Use Node.js fs module
- Handle the entire file processing (potentially thousands of records)
- Include error handling
- BE COMPLETELY SELF-CONTAINED AND EXECUTABLE

TARGET SCHEMA:
```json
${schemaToUse}
```

CRITICAL INSTRUCTION: I am showing you sample data below. Your script must process the ENTIRE FILE, not just these samples.

INPUT SAMPLE (raw data):
```
${inputSample}
```

CONVERTED SAMPLE (how the data should look after transformation):
```
${convertedSample}
```

FIELD MAPPING:
- 'time_unix': Map from 'timestamp_ms' (milliseconds since epoch)
- 'position_lla.latitude_deg': Map from 'latitude' (in degrees)
- 'position_lla.longitude_deg': Map from 'longitude' (in degrees)
- 'position_lla.altitude_m': Map from 'altitude' (in meters)
- 'dop': Map from 'hdop' or similar field
- 'clock_error_estimate': Set to null if not available
```

## Retry Mechanism and Error Feedback

When a script fails or produces invalid output, the system includes specific error feedback in the next prompt attempt:

```
ADDITIONAL INSTRUCTIONS BASED ON PREVIOUS ATTEMPT:

The previous script failed with the following error(s):
- {specific error message}

Please fix these issues in your code:
1. {specific issue to address}
2. {specific issue to address}
3. {specific issue to address}

Make sure your script:
- Properly handles the specific error condition
- Validates output before writing to file
- Includes appropriate error handling
```

## Prompt Templates in Code

These prompts are implemented in `backend/src/services/aiService.ts` with the following key functions:

- `createConversionPrompt`: Creates the prompt for format conversion (First LLM)
- `createLocationExtractionPrompt`: Creates the prompt for location extraction (Second LLM)
- `createTransformationScriptPrompt`: Creates the prompt for schema conversion using the two-submodule approach (Third LLM)

The implementation includes error handling, retry mechanisms, and feedback loops to improve conversion quality.