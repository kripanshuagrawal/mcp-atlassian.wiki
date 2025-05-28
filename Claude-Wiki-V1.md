# MCP Atlassian Documentation

## Table of Contents
1. [Overview](#overview)
2. [High Level Design (HLD)](#high-level-design)
3. [Low Level Design (LLD)](#low-level-design)
4. [System Diagrams](#system-diagrams)
   - [Sequence Diagrams](#sequence-diagrams)
   - [Data Flow Diagrams](#data-flow-diagrams)
   - [Flowcharts](#flowcharts)
5. [Environment Configuration](#environment-configuration)
6. [Technical Documentation](#technical-documentation)
7. [API Reference](#api-reference)

## Overview

MCP Atlassian is a Model Context Protocol (MCP) server that enables seamless integration between AI assistants and Atlassian products (Confluence and Jira). The system supports both Cloud and Server/Data Center deployments, providing a robust interface for AI-powered interactions with Atlassian tools.

### Key Features
- Automated Jira updates from meeting notes
- AI-powered Confluence content search and management
- Smart Jira issue filtering and management
- Intelligent content creation and documentation
- Multi-deployment support (Cloud and Server/Data Center)
- Multiple authentication methods (API Token, PAT, OAuth 2.0)

## High Level Design (HLD)

### System Architecture

```mermaid
graph TB
    AI[AI Assistant] --> |MCP Protocol| MCP[MCP Server]
    MCP --> |Authentication| Auth[Auth Layer]
    Auth --> |API Calls| Atlassian[Atlassian Services]
    Atlassian --> |Response| MCP
    
    subgraph Atlassian Services
        Jira[Jira API]
        Confluence[Confluence API]
    end
    
    subgraph Authentication Methods
        Token[API Token Auth]
        PAT[Personal Access Token]
        OAuth[OAuth 2.0]
    end
    
    Auth --> Token
    Auth --> PAT
    Auth --> OAuth
```

### Component Overview

1. **MCP Server Layer**
   - Handles AI assistant requests
   - Implements Model Context Protocol
   - Manages request/response formatting
   - Handles tool routing and execution

2. **Authentication Layer**
   - Supports multiple auth methods
   - Handles token management
   - Implements OAuth 2.0 flows
   - Manages session persistence

3. **Integration Layer**
   - Jira API integration
   - Confluence API integration
   - Request/Response mapping
   - Error handling and retries

4. **Transport Layer**
   - Supports stdio communication
   - SSE (Server-Sent Events) transport
   - Streamable HTTP transport
   - Multi-user support

## Low Level Design (LLD)

### Authentication Flow

1. **API Token Authentication (Cloud)**
   ```mermaid
   sequenceDiagram
       participant User
       participant MCP
       participant Atlassian
       
       User->>MCP: Request with API Token
       MCP->>Atlassian: Authenticate Request
       Atlassian-->>MCP: Validate Token
       MCP-->>User: Authentication Status
   ```

2. **OAuth 2.0 Flow (Cloud)**
   ```mermaid
   sequenceDiagram
       participant User
       participant MCP
       participant OAuth
       participant Atlassian
       
       User->>MCP: Initiate OAuth
       MCP->>OAuth: Request Authorization
       OAuth->>User: Auth Prompt
       User->>OAuth: Authorize
       OAuth->>MCP: Access Token
       MCP->>Atlassian: API Request
   ```

### Tool Implementation Details

1. **Jira Operations**
   - Issue CRUD operations
   - Search functionality using JQL
   - Worklog management
   - Sprint and board operations
   - Issue linking and relationships

2. **Confluence Operations**
   - Page CRUD operations
   - Content search using CQL
   - Label management
   - Comment handling
   - Space and hierarchy management

## System Diagrams

### Sequence Diagrams

1. **Issue Creation Flow**
```mermaid
sequenceDiagram
    participant AI as AI Assistant
    participant MCP as MCP Server
    participant Auth as Auth Layer
    participant Jira as Jira API
    
    AI->>MCP: Create Issue Request
    MCP->>Auth: Validate Credentials
    Auth->>Jira: Authenticate
    Jira-->>Auth: Token Validated
    MCP->>Jira: Create Issue
    Jira-->>MCP: Issue Created
    MCP-->>AI: Success Response
```

2. **Confluence Search Flow**
```mermaid
sequenceDiagram
    participant AI as AI Assistant
    participant MCP as MCP Server
    participant Auth as Auth Layer
    participant Conf as Confluence API
    
    AI->>MCP: Search Request
    MCP->>Auth: Validate Credentials
    Auth->>Conf: Authenticate
    Conf-->>Auth: Token Validated
    MCP->>Conf: Execute Search
    Conf-->>MCP: Search Results
    MCP-->>AI: Formatted Results
```

### Data Flow Diagrams

1. **Request Processing Flow**
```mermaid
graph TD
    A[AI Request] --> B[MCP Server]
    B --> C{Request Type}
    C -->|Jira| D[Jira Handler]
    C -->|Confluence| E[Confluence Handler]
    D --> F[Authentication]
    E --> F
    F --> G[API Call]
    G --> H[Response Processing]
    H --> I[AI Response]
```

2. **Authentication Flow**
```mermaid
graph TD
    A[Request] --> B{Auth Type}
    B -->|API Token| C[Token Auth]
    B -->|OAuth| D[OAuth Flow]
    B -->|PAT| E[PAT Auth]
    C --> F[Validate]
    D --> F
    E --> F
    F -->|Success| G[Proceed]
    F -->|Failure| H[Error]
```

### Flowcharts

1. **Tool Selection Process**
```mermaid
graph TD
    A[Start] --> B{Request Type}
    B -->|Search| C[Search Tools]
    B -->|Create| D[Creation Tools]
    B -->|Update| E[Update Tools]
    C --> F{Content Type}
    D --> F
    E --> F
    F -->|Jira| G[Jira Tools]
    F -->|Confluence| H[Confluence Tools]
```

## Environment Configuration

### Configuration Methods

1. **Docker Environment**
```bash
docker pull ghcr.io/sooperset/mcp-atlassian:latest
```

2. **Authentication Setup**
```bash
# Cloud API Token
CONFLUENCE_URL=https://your-company.atlassian.net/wiki
CONFLUENCE_USERNAME=your.email@company.com
CONFLUENCE_API_TOKEN=your_api_token

# Server/Data Center PAT
JIRA_URL=https://jira.your-company.com
JIRA_PERSONAL_TOKEN=your_personal_token
```

3. **OAuth Configuration**
```bash
ATLASSIAN_OAUTH_CLIENT_ID=your_client_id
ATLASSIAN_OAUTH_CLIENT_SECRET=your_client_secret
ATLASSIAN_OAUTH_REDIRECT_URI=http://localhost:8080/callback
ATLASSIAN_OAUTH_SCOPE=read:jira-work write:jira-work offline_access
ATLASSIAN_OAUTH_CLOUD_ID=your_cloud_id
```

### Advanced Configuration

1. **Transport Configuration**
```bash
# SSE Transport
docker run --rm -p 9000:9000 \
  --env-file .env \
  ghcr.io/sooperset/mcp-atlassian:latest \
  --transport sse --port 9000

# HTTP Transport
docker run --rm -p 9000:9000 \
  --env-file .env \
  ghcr.io/sooperset/mcp-atlassian:latest \
  --transport streamable-http --port 9000
```

2. **Tool Filtering**
```bash
# Enable specific tools
ENABLED_TOOLS=confluence_search,jira_get_issue,jira_search

# Read-only mode
READ_ONLY_MODE=true
```

## Technical Documentation

### API Structure

1. **Jira Tools**
- Issue Management
  - Create, Read, Update, Delete operations
  - Search and filtering
  - Transition management
  - Comment handling
- Agile Features
  - Board management
  - Sprint operations
  - Epic linking
- Worklog Handling
  - Time tracking
  - Work logging
  - Report generation

2. **Confluence Tools**
- Content Management
  - Page operations
  - Space management
  - Content search
- Metadata Handling
  - Label management
  - Comment operations
  - Version control

### Security Considerations

1. **Authentication Security**
- Token management
- OAuth implementation
- SSL verification
- Proxy support

2. **Access Control**
- Tool filtering
- Read/Write permissions
- User authorization

### Error Handling

1. **Common Issues**
- Authentication failures
- Permission errors
- SSL certificate issues
- API rate limits

2. **Debugging**
- Log management
- Error tracking
- Performance monitoring

## API Reference

### Jira Endpoints

1. **Issue Management**
```typescript
// Get Issue
GET /rest/api/2/issue/{issueKey}

// Create Issue
POST /rest/api/2/issue
{
  "fields": {
    "project": { "key": "PROJECT" },
    "summary": "Issue summary",
    "description": "Issue description",
    "issuetype": { "name": "Bug" }
  }
}

// Update Issue
PUT /rest/api/2/issue/{issueKey}
```

### Confluence Endpoints

1. **Content Management**
```typescript
// Get Page
GET /rest/api/content/{pageId}

// Create Page
POST /rest/api/content
{
  "type": "page",
  "title": "Page Title",
  "space": { "key": "SPACE" },
  "body": {
    "storage": {
      "value": "Page content",
      "representation": "storage"
    }
  }
}
```

### OAuth Endpoints

1. **Authorization**
```typescript
// OAuth Authorization
GET /oauth/authorize
?client_id={clientId}
&response_type=code
&redirect_uri={redirectUri}
&scope={scope}
```