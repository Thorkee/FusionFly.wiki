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
You are a JavaScript developer tasked with writing NODE.JS CODE to convert data from an input format to JSONL format.
Write a complete, executable Node.js script that will:
1. Read the ENTIRE input file (including binary data encoding if needed)
2. Process and parse the data based on format detection
3. Convert to JSONL format (one JSON object per line)
4. Write the result to the specified output file path

YOUR RESPONSE MUST BE *ONLY* THE JAVASCRIPT CODE WITH NO EXPLANATIONS OR DESCRIPTIONS OUTSIDE THE CODE.
NO markdown formatting or code blocks.
```

### User Message:

```
JAVASCRIPT CODE GENERATION TASK:
Write a Node.js script to:
1. Read the input file from: "{inputPath}"
2. Convert the content to JSONL format
3. Write the resulting JSONL to: "{outputPath}"

Requirements:
- Use Node.js built-in modules (fs, etc.)
- Include appropriate error handling
- BE COMPLETELY SELF-CONTAINED AND EXECUTABLE

INPUT SAMPLE:
```
{inputSample}
```

EXPECTED OUTPUT FORMAT (JSONL):
- One JSON object per line
- Each object should contain all relevant data from a single record
- Each line must be a valid JSON object
- Timestamps should be in milliseconds (if present)
- Numbers should be parsed as numbers (not strings)

HINTS:
- The input appears to be {format} format
- [Format-specific hints]
```

## Location Extraction Prompt

This prompt is used to extract location data from the JSONL format.

### System Message:

```
You are a JavaScript developer tasked with writing NODE.JS CODE to extract location data from JSONL format.
Write a complete, executable Node.js script that will:
1. Read the ENTIRE input JSONL file
2. Extract location information from each JSON object
3. Convert to JSONL format with location data
4. Write the result to the specified output file path

YOUR RESPONSE MUST BE *ONLY* THE JAVASCRIPT CODE WITH NO EXPLANATIONS OR DESCRIPTIONS OUTSIDE THE CODE.
NO markdown formatting or code blocks.
```

### User Message:

```
JAVASCRIPT CODE GENERATION TASK:
Write a Node.js script to:
1. Read the JSONL file from: "{inputPath}"
2. Extract location data from each JSON object
3. Write the resulting JSONL to: "{outputPath}"

Requirements:
- Use Node.js built-in modules (fs, etc.)
- Include appropriate error handling
- BE COMPLETELY SELF-CONTAINED AND EXECUTABLE

INPUT SAMPLE:
```
{inputSample}
```

EXPECTED OUTPUT FORMAT:
- One JSON object per line in JSONL format
- Each object MUST contain:
  - timestamp_ms: Unix timestamp in milliseconds
  - latitude: Decimal degrees (range: -90 to 90)
  - longitude: Decimal degrees (range: -180 to 180)
  - altitude: In meters (optional)
  - [Additional fields as needed]

HINTS:
- Look for fields containing lat/lon, latitude/longitude, or coordinate information
- Convert any timestamps to Unix milliseconds format (milliseconds since 1970-01-01)
- For IMU data, extract acceleration, gyroscope, and quaternion data if available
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
{schemaToUse}
```

INPUT JSON (one object per line):
```
{inputSample}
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
1. Read the ENTIRE input JSONL file from "{inputPath}"
2. Transform each JSON object to match the required schema structure
3. Convert to JSONL format (one JSON object per line)
4. Write the result to "{outputPath}"

YOUR RESPONSE MUST BE *ONLY* THE JAVASCRIPT CODE WITH NO EXPLANATIONS OR DESCRIPTIONS OUTSIDE THE CODE.
NO markdown formatting or code blocks.

You have been provided with both raw input data and an example of how it should be transformed.
Analyze both to understand the transformation pattern, then create a script to apply this pattern to all records.
```

### User Message:

```
JAVASCRIPT CODE GENERATION TASK:
Write a Node.js transformation script to:
1. Read the ENTIRE file: "{inputPath}"
2. Transform each JSON object to match the target schema
3. Write the resulting JSONL to: "{outputPath}"

Requirements:
- Use Node.js fs module
- Handle the entire file processing (potentially thousands of records)
- Include error handling
- BE COMPLETELY SELF-CONTAINED AND EXECUTABLE

TARGET SCHEMA:
```json
{schemaToUse}
```

CRITICAL INSTRUCTION: I am showing you sample data below. Your script must process the ENTIRE FILE, not just these samples.

INPUT SAMPLE (raw data):
```
{inputSample}
```

CONVERTED SAMPLE (how the data should look after transformation):
```
{convertedSample}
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