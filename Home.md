# MCP-Atlassian Repository

*Last updated: 2025-05-28 03:28:10 UTC*

## Overview

MCP-Atlassian is a repository that provides integration capabilities between MCP (Management Control Plane) and Atlassian products. This Wiki serves as the comprehensive documentation for developers and users working with this integration.

## Table of Contents

1. [Project Overview](#project-overview)
2. [High Level Design](#high-level-design)
3. [Low Level Design](#low-level-design)
4. [Installation Instructions](#installation-instructions)
5. [Working Setup Details](#working-setup-details)
6. [Usage Guidelines](#usage-guidelines)
7. [API Documentation](#api-documentation)
8. [Data Flow Diagrams](#data-flow-diagrams)
9. [Sequence Diagrams](#sequence-diagrams)
10. [Implementation Examples](#implementation-examples)
11. [Atlassian Integration Details](#atlassian-integration-details)
12. [Contribution Guidelines](#contribution-guidelines)

## Project Overview

MCP-Atlassian provides a seamless integration between Management Control Plane systems and Atlassian products such as Jira, Confluence, and Bitbucket. This integration allows for:

- Automated synchronization of work items
- Streamlined project management across platforms
- Enhanced visibility and reporting capabilities
- Customizable workflows that span both MCP and Atlassian ecosystems

## High Level Design

The high-level architecture of MCP-Atlassian consists of several key components:

### Core Components

1. **Integration Engine** - Manages the communication between MCP and Atlassian products
2. **Data Synchronization Service** - Ensures data consistency across platforms
3. **Authentication Module** - Handles secure authentication with both systems
4. **Event Bus** - Processes events from both systems in real-time
5. **Configuration Manager** - Stores and manages integration settings

### System Architecture

```
┌────────────┐         ┌─────────────────┐         ┌────────────────┐
│            │         │                 │         │                │
│    MCP     │◄───────►│  MCP-Atlassian  │◄───────►│   Atlassian    │
│  Platform  │         │   Integration   │         │   Products     │
│            │         │                 │         │                │
└────────────┘         └─────────────────┘         └────────────────┘
```

## Low Level Design

The low-level design details the specific classes, interfaces, and data structures used in the implementation:

### Key Components

#### Integration Engine

```
IntegrationEngine
├── AtlassianConnector
│   ├── JiraConnector
│   ├── ConfluenceConnector
│   └── BitbucketConnector
├── MCPConnector
└── MappingService
```

#### Data Models

```
Models
├── WorkItem
├── Project
├── User
├── Event
└── SyncStatus
```

#### Service Layer

```
Services
├── SynchronizationService
├── NotificationService
├── AuditService
└── ConfigurationService
```

## Installation Instructions

### Prerequisites

- Node.js v16 or higher
- Docker and Docker Compose
- Atlassian Developer Account
- MCP Access Credentials

### Installation Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/kripanshuagrawal/mcp-atlassian.git
   cd mcp-atlassian
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your specific configuration
   ```

4. Build the application:
   ```bash
   npm run build
   ```

5. Start the service:
   ```bash
   npm start
   ```

## Working Setup Details

### Configuration

The integration requires proper configuration in both MCP and Atlassian environments:

1. **MCP Configuration**
   - API Keys and access tokens
   - Webhook endpoints
   - User mapping configuration

2. **Atlassian Configuration**
   - Application link setup
   - OAuth credentials
   - Permission scopes

### Environment Variables

| Variable Name | Description | Example |
|---------------|-------------|---------|
| `ATLASSIAN_URL` | Base URL of your Atlassian instance | `https://mycompany.atlassian.net` |
| `ATLASSIAN_API_TOKEN` | API token for Atlassian | `xyz123...` |
| `MCP_API_ENDPOINT` | Endpoint for MCP API | `https://mcp.example.com/api` |
| `MCP_AUTH_TOKEN` | Authentication token for MCP | `abc456...` |
| `SYNC_INTERVAL` | Sync interval in minutes | `15` |

## Usage Guidelines

### Basic Usage

1. **Setting Up a New Integration**
   ```bash
   npm run setup-integration -- --project "Project Name" --jira-project "JIRA-KEY"
   ```

2. **Syncing Data Manually**
   ```bash
   npm run sync-now -- --project "Project Name"
   ```

3. **Viewing Integration Status**
   ```bash
   npm run status
   ```

### Common Workflows

1. **Creating a Work Item that Syncs to Jira**
   - Create an item in MCP
   - Tag it with the appropriate synchronization label
   - The item will appear in Jira within the configured sync interval

2. **Bidirectional Updates**
   - Updates in either system will be reflected in the other
   - Comments, attachments, and status changes are synchronized

## API Documentation

### REST Endpoints

#### MCP Integration Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/integrations` | GET | List all integrations |
| `/api/integrations` | POST | Create a new integration |
| `/api/integrations/:id` | GET | Get integration details |
| `/api/integrations/:id` | PUT | Update integration configuration |
| `/api/integrations/:id` | DELETE | Remove an integration |

#### Synchronization Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/sync/:integration_id` | POST | Trigger manual sync |
| `/api/sync/:integration_id/status` | GET | Get sync status |
| `/api/sync/logs` | GET | Get sync logs |

### WebHooks

| Webhook | Payload | Description |
|---------|---------|-------------|
| `/webhooks/jira` | Jira event data | Handle Jira events |
| `/webhooks/mcp` | MCP event data | Handle MCP events |

## Data Flow Diagrams

### Work Item Synchronization Flow

```
┌───────────┐     ┌─────────────┐     ┌───────────────┐     ┌──────────┐
│           │     │             │     │               │     │          │
│  MCP UI   │────►│  MCP API    │────►│  Integration  │────►│  Jira    │
│           │     │             │     │    Engine     │     │          │
└───────────┘     └─────────────┘     └───────┬───────┘     └──────────┘
                                            │
                                            ▼
                                     ┌─────────────┐
                                     │             │
                                     │  Database   │
                                     │             │
                                     └─────────────┘
```

### Authentication Flow

```
┌───────────┐     ┌─────────────┐     ┌───────────────┐     ┌──────────────────┐
│           │     │             │     │               │     │                  │
│  User     │────►│  Auth UI    │────►│  Auth Service │────►│  Atlassian OAuth  │
│           │     │             │     │               │     │                  │
└───────────┘     └─────────────┘     └───────────────┘     └──────────────────┘
```

## Sequence Diagrams

### Integration Setup Sequence

```
┌─────┐          ┌────────────────┐          ┌───────────────┐          ┌─────────┐
│User │          │Configuration UI│          │Integration API│          │Atlassian│
└──┬──┘          └───────┬────────┘          └───────┬───────┘          └────┬────┘
   │                     │                           │                       │
   │ Initialize Setup    │                           │                       │
   │ ──────────────────► │                           │                       │
   │                     │                           │                       │
   │                     │ Create Integration        │                       │
   │                     │ ───────────────────────► │                       │
   │                     │                           │                       │
   │                     │                           │ Validate Credentials  │
   │                     │                           │ ─────────────────────►│
   │                     │                           │                       │
   │                     │                           │ ◄─────────────────────│
   │                     │                           │     Validation Result │
   │                     │                           │                       │
   │                     │ ◄─────────────────────────│                       │
   │                     │     Integration Created   │                       │
   │                     │                           │                       │
   │ ◄────────────────── │                           │                       │
   │  Setup Complete     │                           │                       │
┌──┴──┐          ┌───────┴────────┐          ┌───────┴───────┐          ┌────┴────┐
│User │          │Configuration UI│          │Integration API│          │Atlassian│
└─────┘          └────────────────┘          └───────────────┘          └─────────┘
```

### Work Item Synchronization Sequence

```
┌─────────┐     ┌─────────────┐     ┌───────────────┐     ┌─────────┐
│MCP User │     │MCP API      │     │Integration    │     │Jira     │
└────┬────┘     └──────┬──────┘     └──────┬────────┘     └────┬────┘
     │                 │                   │                   │
     │ Create Work Item│                   │                   │
     │ ──────────────► │                   │                   │
     │                 │                   │                   │
     │                 │ Publish Event     │                   │
     │                 │ ─────────────────►│                   │
     │                 │                   │                   │
     │                 │                   │ Create Jira Issue │
     │                 │                   │ ──────────────────►
     │                 │                   │                   │
     │                 │                   │ ◄───────────────── 
     │                 │                   │   Issue Created   │
     │                 │                   │                   │
     │                 │ ◄─────────────────│                   │
     │                 │ Event Processed   │                   │
     │                 │                   │                   │
     │ ◄───────────────│                   │                   │
     │  Item Created   │                   │                   │
┌────┴────┐     ┌──────┴──────┐     ┌──────┴────────┐     ┌────┴────┐
│MCP User │     │MCP API      │     │Integration    │     │Jira     │
└─────────┘     └─────────────┘     └───────────────┘     └─────────┘
```

## Implementation Examples

### Setting Up a Basic Integration

```javascript
const { AtlassianIntegration } = require('mcp-atlassian');

// Initialize the integration
const integration = new AtlassianIntegration({
  mcpConfig: {
    apiUrl: 'https://mcp.example.com/api',
    apiToken: process.env.MCP_API_TOKEN,
    projectId: 'project-123'
  },
  atlassianConfig: {
    baseUrl: 'https://mycompany.atlassian.net',
    apiToken: process.env.ATLASSIAN_API_TOKEN,
    projectKey: 'PROJ'
  }
});

// Start the integration
integration.start()
  .then(() => console.log('Integration started successfully'))
  .catch(err => console.error('Failed to start integration', err));
```

### Custom Field Mapping

```javascript
// Define custom field mapping
const fieldMapping = {
  'mcp.priority': 'jira.priority',
  'mcp.assignee': jiraIssue => {
    // Custom mapping logic
    return {
      name: jiraIssue.fields.assignee ? jiraIssue.fields.assignee.name : 'unassigned'
    };
  },
  'mcp.dueDate': 'jira.fields.duedate'
};

// Apply the mapping
integration.setFieldMapping(fieldMapping);
```

### Handling Webhook Events

```javascript
const express = require('express');
const app = express();

app.post('/webhooks/jira', express.json(), (req, res) => {
  const event = req.body;
  
  integration.handleJiraEvent(event)
    .then(() => {
      res.status(200).send('Event processed');
    })
    .catch(err => {
      console.error('Error processing Jira event', err);
      res.status(500).send('Error processing event');
    });
});

app.listen(3000, () => console.log('Webhook server listening on port 3000'));
```

## Atlassian Integration Details

### Supported Atlassian Products

| Product | Support Level | Features |
|---------|--------------|----------|
| Jira | Full | Work items, workflows, comments, attachments |
| Confluence | Partial | Documentation linking, automated page creation |
| Bitbucket | Basic | Repository linking, commit tracking |

### Authentication Methods

1. **OAuth 2.0** (Recommended)
   - Secure token-based authentication
   - Automatic token refresh
   - Scoped permissions

2. **API Tokens**
   - Simpler setup for testing
   - Limited to personal access
   - Not recommended for production

3. **App Passwords**
   - User-specific access
   - Granular permissions
   - 2FA compatible

### Permission Requirements

| Integration Feature | Required Atlassian Permissions |
|--------------------|-------------------------------|
| Issue Creation | `project:write` |
| Comment Sync | `comment:write` |
| Workflow Transitions | `transition:execute` |
| Attachment Sync | `attachment:write` |
| User Management | `user:read` |

## Contribution Guidelines

### Getting Started

1. Fork the repository and create your branch from `main`.
2. Install development dependencies: `npm install --dev`
3. Make your changes and add appropriate tests.
4. Ensure tests pass: `npm test`
5. Submit a pull request.

### Development Setup

1. Set up a development environment with:
   ```bash
   npm run dev-setup
   ```

2. Run the development server:
   ```bash
   npm run dev
   ```

3. Run linting and formatting:
   ```bash
   npm run lint
   npm run format
   ```

### Pull Request Process

1. Update the README.md or documentation with details of changes.
2. Update the version numbers in package.json following SemVer.
3. The PR will be merged once it receives approval from maintainers.

### Code Style

- Follow the ESLint configuration in the repository.
- Write clear, descriptive commit messages.
- Include JSDoc comments for all functions and classes.
- Maintain test coverage for all new features.

---

**Note:** This documentation is continuously updated. If you find any discrepancies or have suggestions for improvements, please open an issue or submit a pull request.