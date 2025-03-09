# System Overview

FusionFly is a web-based platform for processing and converting GNSS (Global Navigation Satellite System) and IMU (Inertial Measurement Unit) data files. The system provides AI-assisted conversion capabilities to transform various input formats into standardized JSONL (JSON Lines) format.

## Core Components

- **Frontend**: React-based user interface for file upload, processing status tracking, and result download
- **Backend**: Express.js server with REST API endpoints for file handling and processing
- **Processing Engine**: Data conversion pipeline with format detection and transformation
- **AI Service**: Azure OpenAI integration for intelligent format conversion and schema standardization
- **Storage**: Azure Blob Storage for file persistence and CosmosDB for user data

## Key Features

### File Format Support

The system handles the following formats:
- RINEX observation files (.obs, .rnx, .21o, etc.)
- NMEA sentences (.nmea, .gps, .txt)
- UBX binary format (.ubx)
- JSON format (.json)
- CSV format (.csv)
- Generic text formats with auto-detection

### AI-Assisted Processing

- Format detection and conversion using Azure OpenAI
- Schema standardization for consistent output
- Intelligent field mapping and normalization

### Cloud Integration

- Exclusive use of Azure services with no local fallback
- Secure storage of files and user data
- Scalable processing infrastructure