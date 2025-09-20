# Swagger Development Environment

This project provides a development environment for building Swagger/OpenAPI specifications with mock API servers.

## Overview

- **OpenAPI Specification**: Customizable API specification file
- **Swagger Editor**: Browser-based OpenAPI specification editing environment
- **Prism Mock Server**: Automatic mock API server generation from OpenAPI specifications

## Project Structure

```
swagger_dev/
├── specs/
│   └── openapi.yaml          # OpenAPI specification file
├── docker-compose.yml        # Docker Compose configuration
└── .env                     # Environment variables
```

## Setup

### Prerequisites
- Docker
- Docker Compose

### Getting Started

1. Configure environment variables in `.env`:
```bash
OPENAPI_SPEC_FILE=openapi.yaml
```

2. Start the development environment:
```bash
docker-compose up -d
```

3. Access services:
   - **Swagger Editor**: http://localhost:3001
   - **Mock API Server**: http://localhost:4010

## Usage

### Editing Specifications with Swagger Editor
1. Access http://localhost:3001 in your browser
2. Edit the OpenAPI specification file (`specs/openapi.yaml`)
3. API documentation updates in real-time

### Using the Mock API Server
A Prism-powered mock API server runs at http://localhost:4010.

Example usage:
```bash
# Test your API endpoints using curl
curl http://localhost:4010/your-endpoint

# POST request example
curl -X POST http://localhost:4010/your-endpoint \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'
```


## API Specification

The OpenAPI specification file (`specs/openapi.yaml`) defines your API endpoints, request/response schemas, and documentation. You can customize this file to match your specific API requirements.

## Development Tips

1. **Specification Changes**: After editing `specs/openapi.yaml`, restart containers
2. **Real-time Updates**: Changes in Swagger Editor are reflected immediately in the mock server

## Troubleshooting

### Port Already in Use
Change port numbers in `docker-compose.yml`:
```yaml
ports:
  - "3002:8080"  # Swagger Editor
  - "4011:4010"  # Prism Mock Server
```

### Mock Server Not Working
1. Check OpenAPI specification syntax
2. Verify no validation errors in Swagger Editor
3. Restart containers if specification was modified