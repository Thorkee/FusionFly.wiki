# System Architecture

FusionFly uses a modern microservices-based architecture, integrating cloud services with a responsive frontend.

## Architecture Diagram

![FusionFly Architecture](/wiki/public/assets/Fusionsly%20Arch.png)

```
┌───────────────┐     ┌───────────────────────────────────────────┐     ┌─────────────────┐
│               │     │                                           │     │                 │
│    Frontend   │◄───►│                 Backend                   │◄───►│ Azure Services  │
│  (React/SPA)  │     │  (Express.js, Bull Queue, Processing)     │     │                 │
│               │     │                                           │     └─────────────────┘
└───────────────┘     └───────────────────────────────────────────┘              │
                                           │                                     │
                                           ▼                                     │
                               ┌─────────────────────┐                           │
                               │                     │                           │
                               │  Redis Job Queue    │                           │
                               │                     │                           │
                               └─────────────────────┘                           │
                                           │                                     │
                                           │                                     │
                       ┌───────────────────┴───────────────────┐                 │
                       │                                       │                 │
                       ▼                                       ▼                 ▼
              ┌─────────────────┐                  ┌─────────────────┐  ┌────────────────┐
              │                 │                  │                 │  │                │
              │  File Storage   │                  │   AI Service    │  │   CosmosDB     │
              │  (Azure Blob)   │                  │  (Azure OpenAI) │  │ (User Data)    │
              │                 │                  │                 │  │                │
              └─────────────────┘                  └─────────────────┘  └────────────────┘
```


## Frontend Architecture

The frontend is built with:
- React for component-based UI
- Tailwind CSS for styling
- React Router for navigation
- Axios for API communication

Key components:
- Navigation and layout components
- File upload interface with drag-and-drop
- Processing status tracking
- Results display and download

## Backend Architecture

The backend follows a layered architecture:
- Express.js server for HTTP handling
- Route handlers for API endpoints
- Controllers for business logic
- Services for file processing and external integrations
- Bull queue for asynchronous job processing
- Redis for job state management

## AI Service Architecture

The AI service is integrated with the backend and provides:
- Azure OpenAI API integration with proper throttling
- File format detection and extraction
- Conversion prompt creation and management
- Response processing and standardization

## Storage Architecture

All data storage is cloud-based:
- Azure Blob Storage for file storage
- CosmosDB for user data and metadata
- In-memory caching for performance optimization