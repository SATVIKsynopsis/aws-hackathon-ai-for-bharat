# Deplay - Design Document

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Interface                          │
│                    (Next.js / React SPA)                        │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTPS/WebSocket
┌────────────────────────────┴────────────────────────────────────┐
│                        API Gateway                              │
│                   (Load Balancer + Auth)                        │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────┴────────────────────────────────────┐
│                      Backend Services                           │
│                    (Node.js / Rust API)                         │
│  ┌──────────────┬──────────────┬──────────────┬──────────────┐ │
│  │   Upload     │  Execution   │     Log      │      AI      │ │
│  │   Service    │   Manager    │   Collector  │   Analyzer   │ │
│  └──────────────┴──────────────┴──────────────┴──────────────┘ │
└────────────────────────────┬────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│   Amazon S3    │  │   AWS ECS       │  │  CloudWatch    │
│  (App Storage) │  │  (Fargate)      │  │   (Logs)       │
└────────────────┘  │  ┌───────────┐  │  └────────────────┘
                    │  │ Container │  │
                    │  │ Sandbox   │  │
                    │  └───────────┘  │
                    └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │  AWS Bedrock    │
                    │  (LLM API)      │
                    └─────────────────┘
```

### Technology Stack

**Frontend:**
- Next.js 14+ (App Router)
- React 18+
- TailwindCSS for styling
- WebSocket for real-time logs
- React Query for state management

**Backend:**
- Node.js (Express/Fastify) OR Rust (Axum/Actix)
- WebSocket server for log streaming
- JWT authentication
- RESTful API design

**Infrastructure:**
- AWS ECS Fargate for container execution
- Amazon S3 for application storage
- Amazon CloudWatch for log aggregation
- AWS Bedrock for AI analysis
- Amazon RDS (PostgreSQL) for metadata
- Amazon ElastiCache (Redis) for queuing

**DevOps:**
- Docker for containerization
- Terraform for IaC
- GitHub Actions for CI/CD
- AWS CloudFormation (optional)

## Component Breakdown

### 1. Frontend Application

**Responsibilities:**
- User authentication and session management
- Application upload interface
- Configuration input forms
- Real-time log display
- Test run status monitoring
- Report visualization

**Key Components:**
- `UploadForm`: Handles file/Git URL upload
- `ConfigurationPanel`: Environment variables and build settings
- `LogViewer`: Real-time log streaming with filtering
- `Dashboard`: Test run history and status
- `ReportView`: AI analysis results and recommendations

### 2. API Gateway

**Responsibilities:**
- Request routing
- Authentication/authorization
- Rate limiting
- Request validation
- CORS handling

**Endpoints:**
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/projects/upload
POST   /api/projects/:id/test
GET    /api/projects/:id/status
GET    /api/projects/:id/logs
GET    /api/projects/:id/report
WS     /api/logs/stream/:testId
```

### 3. Upload Service

**Responsibilities:**
- Receive application files or Git URLs
- Validate file types and sizes
- Store applications in S3
- Generate unique project IDs
- Clone Git repositories

**Implementation:**
```javascript
class UploadService {
  async handleUpload(file, userId) {
    // Validate file
    // Generate project ID
    // Upload to S3
    // Store metadata in database
    // Return project details
  }
  
  async handleGitUpload(repoUrl, userId) {
    // Clone repository
    // Package files
    // Upload to S3
    // Store metadata
  }
}
```

### 4. Execution Manager

**Responsibilities:**
- Queue test run requests
- Create ECS task definitions
- Launch Fargate containers
- Monitor container lifecycle
- Handle timeouts and failures
- Cleanup resources

**Implementation:**
```javascript
class ExecutionManager {
  async createTestRun(projectId, config) {
    // Create task definition
    // Set environment variables
    // Configure resource limits
    // Launch Fargate task
    // Return test run ID
  }
  
  async monitorExecution(testRunId) {
    // Poll container status
    // Handle timeout (10 min)
    // Capture exit codes
    // Trigger cleanup
  }
}
```

### 5. Log Collector

**Responsibilities:**
- Stream logs from containers to CloudWatch
- Forward logs to WebSocket clients
- Parse and structure log entries
- Store logs for analysis
- Implement log retention policy

**Implementation:**
```javascript
class LogCollector {
  async streamLogs(testRunId, websocket) {
    // Connect to CloudWatch Logs
    // Stream to WebSocket client
    // Buffer for AI analysis
  }
  
  async getLogs(testRunId, filters) {
    // Query CloudWatch
    // Apply filters
    // Return formatted logs
  }
}
```

### 6. AI Analyzer

**Responsibilities:**
- Analyze logs for error patterns
- Identify root causes
- Generate explanations
- Suggest fixes
- Calculate readiness score

**Implementation:**
```javascript
class AIAnalyzer {
  async analyzeLogs(testRunId) {
    // Fetch logs from CloudWatch
    // Prepare prompt for LLM
    // Call AWS Bedrock API
    // Parse AI response
    // Generate structured report
  }
  
  async generatePrompt(logs, metadata) {
    // Extract error messages
    // Include context (framework, dependencies)
    // Format for LLM consumption
  }
}
```

## Data Flow

### Test Run Execution Flow

```
1. User uploads application
   ↓
2. Upload Service stores in S3
   ↓
3. User configures and starts test
   ↓
4. Execution Manager queues request
   ↓
5. ECS Task created with:
   - Application from S3
   - Environment variables
   - Build/start commands
   ↓
6. Container executes:
   a. Download app from S3
   b. Install dependencies
   c. Run build command
   d. Start application
   ↓
7. Logs stream to:
   - CloudWatch (storage)
   - WebSocket (real-time UI)
   ↓
8. Container completes or times out
   ↓
9. AI Analyzer processes logs
   ↓
10. Report generated and displayed
```

### Real-Time Log Streaming Flow

```
Container → CloudWatch Logs → Log Collector → WebSocket → Frontend
                                     ↓
                              Buffer for AI Analysis
```

## Execution Workflow

### Container Execution Script

The container runs a standardized script:

```bash
#!/bin/bash
set -e

echo "[DEPLAY] Starting deployment test..."

# Download application
echo "[DEPLAY] Downloading application..."
aws s3 cp s3://deplay-apps/$PROJECT_ID /app --recursive

cd /app

# Install dependencies
echo "[DEPLAY] Installing dependencies..."
if [ -f "package.json" ]; then
  npm install
elif [ -f "requirements.txt" ]; then
  pip install -r requirements.txt
fi

# Run build
echo "[DEPLAY] Running build..."
eval "$BUILD_COMMAND"

# Start application
echo "[DEPLAY] Starting application..."
eval "$START_COMMAND" &
APP_PID=$!

# Health check
sleep 5
if curl -f http://localhost:$PORT/health 2>/dev/null; then
  echo "[DEPLAY] Application started successfully"
else
  echo "[DEPLAY] WARNING: Health check failed"
fi

# Keep running for monitoring
wait $APP_PID
```

### Task Definition Template

```json
{
  "family": "deplay-sandbox",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [{
    "name": "app-container",
    "image": "deplay/sandbox-runner:latest",
    "environment": [
      {"name": "PROJECT_ID", "value": "{{projectId}}"},
      {"name": "BUILD_COMMAND", "value": "{{buildCommand}}"},
      {"name": "START_COMMAND", "value": "{{startCommand}}"}
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/deplay/sandbox",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "test"
      }
    }
  }]
}
```

## AI Analysis Flow

### Prompt Engineering

```javascript
const analysisPrompt = `
You are analyzing deployment test logs for a web application.

Application Details:
- Framework: ${framework}
- Build Command: ${buildCommand}
- Start Command: ${startCommand}

Logs:
${logs}

Analyze the logs and provide:
1. Deployment Status: READY / NOT_READY / WARNING
2. Issues Found: List all errors and warnings
3. Root Causes: Explain why each issue occurred
4. Recommendations: Specific fixes with code examples
5. Readiness Score: 0-100

Format your response as JSON.
`;
```

### Response Processing

```javascript
{
  "status": "NOT_READY",
  "readinessScore": 45,
  "issues": [
    {
      "severity": "ERROR",
      "type": "MISSING_ENV_VAR",
      "message": "Environment variable DATABASE_URL is not defined",
      "location": "src/db/connection.js:12",
      "explanation": "Your application tries to access process.env.DATABASE_URL but this variable was not provided in the configuration.",
      "recommendation": "Add DATABASE_URL to your environment variables. Example: DATABASE_URL=postgresql://user:pass@host:5432/db"
    }
  ],
  "summary": "Application build succeeded but runtime failed due to missing environment variables."
}
```

## Security & Isolation Model

### Container Isolation

**Network Isolation:**
- Each container runs in isolated VPC subnet
- No internet access by default (optional whitelist)
- No communication between containers
- Egress only for package registries (npm, PyPI)

**Resource Limits:**
- CPU: 0.5 vCPU per container
- Memory: 1GB per container
- Disk: 10GB ephemeral storage
- Execution time: 10 minutes max

**Security Measures:**
- Read-only root filesystem
- Non-root user execution
- No privileged mode
- Secrets encrypted with AWS KMS
- Input sanitization for commands

### Data Security

**Environment Variables:**
- Encrypted at rest in database
- Encrypted in transit (TLS)
- Never logged or exposed in UI
- Automatic cleanup after test

**Application Code:**
- Stored in private S3 buckets
- Encrypted at rest (S3-SSE)
- Automatic deletion after 7 days
- Access controlled via IAM

**User Data:**
- Password hashing (bcrypt)
- JWT tokens with short expiry
- Rate limiting per user
- GDPR-compliant data handling

## Scalability Considerations

### Horizontal Scaling

**Container Execution:**
- ECS Fargate auto-scales based on queue depth
- Target: 50+ concurrent executions
- Queue system (Redis) handles overflow
- Priority queue for paid users (future)

**API Backend:**
- Stateless design for easy scaling
- Load balancer distributes traffic
- Auto-scaling group based on CPU/memory
- Database connection pooling

### Performance Optimization

**Caching:**
- Redis cache for user sessions
- CDN for static frontend assets
- S3 Transfer Acceleration for uploads
- CloudWatch Logs Insights for query optimization

**Resource Management:**
- Aggressive container cleanup
- S3 lifecycle policies for old projects
- Log retention policies (7 days)
- Database query optimization

### Cost Optimization

**Fargate:**
- Use Spot instances where possible
- Right-size container resources
- Implement execution time limits
- Monitor and alert on unusual usage

**Storage:**
- S3 Intelligent-Tiering
- Compress logs before storage
- Delete old test runs automatically
- Use S3 Select for log queries

## Database Schema

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Projects
CREATE TABLE projects (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  name VARCHAR(255),
  s3_key VARCHAR(512),
  framework VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Test Runs
CREATE TABLE test_runs (
  id UUID PRIMARY KEY,
  project_id UUID REFERENCES projects(id),
  status VARCHAR(50), -- QUEUED, RUNNING, COMPLETED, FAILED
  build_command TEXT,
  start_command TEXT,
  env_vars JSONB, -- encrypted
  ecs_task_arn VARCHAR(512),
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  exit_code INTEGER
);

-- Analysis Results
CREATE TABLE analysis_results (
  id UUID PRIMARY KEY,
  test_run_id UUID REFERENCES test_runs(id),
  status VARCHAR(50), -- READY, NOT_READY, WARNING
  readiness_score INTEGER,
  issues JSONB,
  summary TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Error Handling

### Container Failures
- Timeout after 10 minutes
- Capture exit codes
- Retry logic for infrastructure failures
- Graceful degradation for AI service outages

### User-Facing Errors
- Clear error messages
- Suggested actions
- Support contact information
- Error tracking (Sentry/CloudWatch)

## Monitoring & Observability

**Metrics:**
- Test run success rate
- Average execution time
- Container failure rate
- API response times
- AI analysis accuracy

**Alerts:**
- High failure rate (>10%)
- Long queue times (>5 min)
- Cost threshold exceeded
- Service health checks

**Logging:**
- Structured JSON logs
- Correlation IDs for tracing
- CloudWatch dashboards
- Log aggregation and search

## Future Enhancements

- GitHub/GitLab integration
- Slack/Discord notifications
- Custom Docker image support
- Team collaboration features
- Cost estimation
- Performance benchmarking
- Multi-region deployment
- Advanced analytics dashboard
