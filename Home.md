# FusionFly: GNSS and IMU Data Processing System

Welcome to the FusionFly wiki! This documentation provides comprehensive information about the FusionFly system architecture, implementation details, configuration, and troubleshooting.

## Wiki Contents

* [System Overview](System-Overview)
* [Architecture](Architecture)
* [Data Flow](Data-Flow)
* [AI Integration](AI-Integration)
* [Azure Services Integration](Azure-Services)
* [Conversion Prompts](Conversion-Prompts)
* [Configuration Guide](Configuration)
* [Troubleshooting](Troubleshooting)
* [Development Roadmap](Development-Roadmap)

## Quick Start

To start the system:

1. Configure environment variables (see [Configuration Guide](Configuration))
2. Start the backend server:
   ```
   cd backend
   npm run build
   PORT=8001 node server.js
   ```
3. Start the frontend:
   ```
   cd frontend
   npm start
   ```

## System Status

Current implementation status:
- ✅ Frontend UI (100% complete)
- ✅ Backend API (100% complete)
- ✅ Data Processing (80% complete)
- ✅ AI-Assisted Parsing (80% complete)
- ✅ Schema Conversion (75% complete)
- ✅ User Authentication (70% complete)
- ❌ GNSS+IMU Fusion with FGO (0% complete)
- ❌ Visualization (0% complete)
- ❌ Batch Processing (5% complete)

See [Development Roadmap](Development-Roadmap) for more details.