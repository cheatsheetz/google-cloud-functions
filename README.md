# Google Cloud Functions Cheat Sheet

Comprehensive guide for Google Cloud Functions, Cloud Run, event triggers, and authentication. Covers serverless patterns and production-ready deployments on Google Cloud Platform.

---

## Table of Contents
- [Basic Concepts](#basic-concepts)
- [Function Development](#function-development)
- [Cloud Run Integration](#cloud-run-integration)
- [Event Triggers](#event-triggers)
- [Authentication & Security](#authentication--security)
- [Monitoring & Logging](#monitoring--logging)
- [Performance Optimization](#performance-optimization)
- [Cost Optimization](#cost-optimization)
- [Deployment Strategies](#deployment-strategies)
- [Production Patterns](#production-patterns)

---

## Basic Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Cloud Function | Event-driven serverless compute | HTTP, Pub/Sub, Storage triggers |
| Cloud Run | Containerized serverless platform | Full HTTP server, custom runtime |
| Trigger | Event that invokes function | HTTP request, Pub/Sub message |
| Runtime | Execution environment | Node.js 18, Python 3.9, Go 1.19 |
| Cold Start | First invocation after deployment | ~100ms-2s initialization |
| Concurrency | Number of simultaneous invocations | Up to 1000 concurrent executions |

## Function Development

### HTTP Functions
```javascript
// Basic HTTP Function
const functions = require('@google-cloud/functions-framework');

functions.http('hello', (req, res) => {
  res.set('Access-Control-Allow-Origin', '*');
  
  if (req.method === 'OPTIONS') {
    res.set('Access-Control-Allow-Methods', 'GET, POST');
    res.set('Access-Control-Allow-Headers', 'Content-Type');
    res.status(204).send('');
    return;
  }
  
  const name = req.query.name || req.body.name || 'World';
  
  res.status(200).json({
    message: `Hello, ${name}!`,
    timestamp: new Date().toISOString(),
    requestId: req.get('X-Cloud-Trace-Context')
  });
});

// Express.js style routing
functions.http('api', (req, res) => {
  const { method, url } = req;
  
  try {
    switch (method) {
      case 'GET':
        if (url.startsWith('/users/')) {
          const userId = url.split('/')[2];
          return handleGetUser(req, res, userId);
        }
        return handleGetUsers(req, res);
        
      case 'POST':
        if (url === '/users') {
          return handleCreateUser(req, res);
        }
        break;
        
      default:
        res.status(405).json({ error: 'Method not allowed' });
    }
  } catch (error) {
    console.error('Function error:', error);
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

### Event-Driven Functions
```javascript
// Pub/Sub Function
functions.cloudEvent('processPubSub', (cloudEvent) => {
  console.log('CloudEvent:', JSON.stringify(cloudEvent, null, 2));
  
  const message = cloudEvent.data.message;
  const data = message.data ? 
    Buffer.from(message.data, 'base64').toString() : 
    'No data';
  
  console.log(`Received message: ${data}`);
  
  try {
    const payload = JSON.parse(data);
    return processMessage(payload);
  } catch (error) {
    console.error('Error processing message:', error);
    throw error; // This will cause message to be retried
  }
});

// Cloud Storage Function
functions.cloudEvent('processStorageEvent', async (cloudEvent) => {
  console.log('Storage event:', JSON.stringify(cloudEvent, null, 2));
  
  const { bucket, name, eventType } = cloudEvent.data;
  
  console.log(`File: gs://${bucket}/${name}`);
  console.log(`Event: ${eventType}`);
  
  switch (eventType) {
    case 'google.cloud.storage.object.v1.finalized':
      await handleFileCreated(bucket, name);
      break;
    case 'google.cloud.storage.object.v1.deleted':
      await handleFileDeleted(bucket, name);
      break;
    default:
      console.log(`Unhandled event type: ${eventType}`);
  }
});
```

### Error Handling
```javascript
const { ErrorReporting } = require('@google-cloud/error-reporting');
const errors = new ErrorReporting();

class FunctionError extends Error {
  constructor(message, statusCode = 500, retryable = false) {
    super(message);
    this.statusCode = statusCode;
    this.retryable = retryable;
    this.name = 'FunctionError';
  }
}

const errorHandler = (error, req, res) => {
  console.error('Function error:', {
    message: error.message,
    stack: error.stack,
    timestamp: new Date().toISOString(),
    requestId: req.get('X-Cloud-Trace-Context')
  });
  
  // Report error to Error Reporting
  errors.report(error, {
    httpRequest: req,
    user: req.get('X-User-Id')
  });
  
  const statusCode = error.statusCode || 500;
  const message = error.statusCode ? error.message : 'Internal server error';
  
  res.status(statusCode).json({
    error: message,
    timestamp: new Date().toISOString()
  });
};

functions.http('resilientFunction', async (req, res) => {
  try {
    const result = await processRequest(req.body);
    res.status(200).json(result);
  } catch (error) {
    errorHandler(error, req, res);
  }
});
```

### Environment Configuration
```javascript
// Configuration management
const config = {
  projectId: process.env.GOOGLE_CLOUD_PROJECT,
  region: process.env.FUNCTION_REGION,
  environment: process.env.NODE_ENV || 'development',
  
  // Database
  databaseUrl: process.env.DATABASE_URL,
  
  // External APIs
  apiKey: process.env.API_KEY,
  
  // Feature flags
  features: {
    newFeature: process.env.ENABLE_NEW_FEATURE === 'true'
  }
};

// Validation
const validateConfig = () => {
  const required = ['DATABASE_URL', 'API_KEY'];
  const missing = required.filter(key => !process.env[key]);
  
  if (missing.length > 0) {
    throw new Error(`Missing environment variables: ${missing.join(', ')}`);
  }
};

functions.http('configuredFunction', (req, res) => {
  validateConfig();
  
  console.log('Configuration:', {
    projectId: config.projectId,
    region: config.region,
    environment: config.environment
  });
  
  // Function logic using config
  res.json({ status: 'configured', environment: config.environment });
});
```

## Cloud Run Integration

### Containerized Service
```dockerfile
# Dockerfile for Cloud Run
FROM node:18-slim

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY . ./

# Create non-root user
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser

EXPOSE 8080

CMD [ "npm", "start" ]
```

### Express Application for Cloud Run
```javascript
const express = require('express');
const { Storage } = require('@google-cloud/storage');
const { PubSub } = require('@google-cloud/pubsub');

const app = express();
const port = process.env.PORT || 8080;

app.use(express.json());

// Health check endpoint
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    version: process.env.K_REVISION || 'unknown'
  });
});

// API routes
app.get('/api/users', async (req, res) => {
  try {
    const users = await getUsersFromDatabase();
    res.json(users);
  } catch (error) {
    console.error('Error fetching users:', error);
    res.status(500).json({ error: 'Failed to fetch users' });
  }
});

app.post('/api/process', async (req, res) => {
  try {
    const result = await processData(req.body);
    
    // Publish to Pub/Sub for async processing
    const pubsub = new PubSub();
    const topic = pubsub.topic('data-processed');
    await topic.publishMessage({
      data: Buffer.from(JSON.stringify(result))
    });
    
    res.status(201).json({
      id: result.id,
      status: 'processing',
      message: 'Data submitted for processing'
    });
  } catch (error) {
    console.error('Processing error:', error);
    res.status(400).json({ error: error.message });
  }
});

// Graceful shutdown
process.on('SIGTERM', () => {
  console.log('Received SIGTERM, shutting down gracefully');
  process.exit(0);
});

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

### Cloud Run Configuration
```yaml
# service.yaml for Cloud Run
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: my-service
  annotations:
    run.googleapis.com/ingress: all
spec:
  template:
    metadata:
      annotations:
        run.googleapis.com/cpu-throttling: "false"
        run.googleapis.com/execution-environment: gen2
    spec:
      containerConcurrency: 100
      timeoutSeconds: 300
      containers:
      - image: gcr.io/PROJECT-ID/my-service
        resources:
          limits:
            cpu: 1000m
            memory: 512Mi
        env:
        - name: NODE_ENV
          value: production
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-url
              key: url
```

## Event Triggers

### Pub/Sub Integration
```javascript
const { PubSub } = require('@google-cloud/pubsub');
const pubsub = new PubSub();

// Publisher
const publishMessage = async (topicName, data) => {
  const topic = pubsub.topic(topicName);
  
  const messageId = await topic.publishMessage({
    data: Buffer.from(JSON.stringify(data)),
    attributes: {
      source: 'my-service',
      timestamp: new Date().toISOString()
    }
  });
  
  console.log(`Message ${messageId} published to ${topicName}`);
  return messageId;
};

// Subscriber Function
functions.cloudEvent('handlePubSubMessage', async (cloudEvent) => {
  const message = cloudEvent.data.message;
  
  try {
    const data = JSON.parse(
      Buffer.from(message.data, 'base64').toString()
    );
    
    console.log('Processing message:', data);
    
    // Process the message
    await processMessage(data);
    
    // Acknowledge by returning successfully
    return { status: 'processed', messageId: message.messageId };
    
  } catch (error) {
    console.error('Message processing failed:', error);
    
    // Don't throw - this would cause infinite retries
    // Instead, send to dead letter queue or handle gracefully
    await handleProcessingError(message, error);
    
    return { status: 'error', error: error.message };
  }
});
```

### Firestore Triggers
```javascript
// Firestore Document Trigger
functions.cloudEvent('handleFirestoreWrite', async (cloudEvent) => {
  console.log('Firestore event:', JSON.stringify(cloudEvent, null, 2));
  
  const { oldValue, value, updateMask } = cloudEvent.data;
  const pathParts = cloudEvent.subject.split('/');
  const documentId = pathParts[pathParts.length - 1];
  
  // Handle document creation
  if (!oldValue && value) {
    console.log(`Document created: ${documentId}`);
    await handleDocumentCreated(documentId, value.fields);
  }
  
  // Handle document update
  if (oldValue && value) {
    console.log(`Document updated: ${documentId}`);
    const changes = detectChanges(oldValue.fields, value.fields);
    await handleDocumentUpdated(documentId, changes);
  }
  
  // Handle document deletion
  if (oldValue && !value) {
    console.log(`Document deleted: ${documentId}`);
    await handleDocumentDeleted(documentId, oldValue.fields);
  }
});

const detectChanges = (oldFields, newFields) => {
  const changes = {};
  
  // Compare fields
  Object.keys(newFields || {}).forEach(key => {
    if (!oldFields || 
        JSON.stringify(oldFields[key]) !== JSON.stringify(newFields[key])) {
      changes[key] = {
        old: oldFields?.[key],
        new: newFields[key]
      };
    }
  });
  
  return changes;
};
```

### Scheduled Functions
```javascript
// Cron-style scheduled function
functions.cloudEvent('scheduledTask', async (cloudEvent) => {
  console.log('Scheduled function triggered:', cloudEvent);
  
  const startTime = Date.now();
  
  try {
    // Perform scheduled task
    await performDailyMaintenance();
    
    const duration = Date.now() - startTime;
    console.log(`Scheduled task completed in ${duration}ms`);
    
    // Log metrics
    await logMetrics({
      task: 'daily_maintenance',
      duration: duration,
      status: 'success',
      timestamp: new Date().toISOString()
    });
    
  } catch (error) {
    console.error('Scheduled task failed:', error);
    
    // Send alert
    await sendAlert({
      type: 'scheduled_task_failure',
      error: error.message,
      timestamp: new Date().toISOString()
    });
    
    throw error;
  }
});
```

## Authentication & Security

### Firebase Authentication
```javascript
const admin = require('firebase-admin');

// Initialize Firebase Admin
admin.initializeApp();

const verifyFirebaseToken = async (req, res, next) => {
  const authHeader = req.get('Authorization');
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const token = authHeader.split(' ')[1];
  
  try {
    const decodedToken = await admin.auth().verifyIdToken(token);
    req.user = decodedToken;
    next();
  } catch (error) {
    console.error('Token verification failed:', error);
    return res.status(401).json({ error: 'Invalid token' });
  }
};

functions.http('authenticatedFunction', (req, res) => {
  verifyFirebaseToken(req, res, () => {
    // Authenticated request
    res.json({
      message: `Hello, ${req.user.email}!`,
      uid: req.user.uid,
      claims: req.user
    });
  });
});
```

### Service Account Authentication
```javascript
const { GoogleAuth } = require('google-auth-library');

const auth = new GoogleAuth({
  scopes: ['https://www.googleapis.com/auth/cloud-platform']
});

const getAuthenticatedClient = async () => {
  return await auth.getClient();
};

// Calling other Google Cloud services
const callCloudAPI = async (endpoint, data) => {
  const client = await getAuthenticatedClient();
  
  const response = await client.request({
    url: `https://cloudfunctions.googleapis.com/v1/${endpoint}`,
    method: 'POST',
    data: data
  });
  
  return response.data;
};

functions.http('serviceToServiceCall', async (req, res) => {
  try {
    const result = await callCloudAPI('projects/my-project/locations/us-central1/functions/target-function:call', {
      data: req.body
    });
    
    res.json(result);
  } catch (error) {
    console.error('Service call failed:', error);
    res.status(500).json({ error: 'Service call failed' });
  }
});
```

### IAM and Security
```javascript
// Secure secrets management
const { SecretManagerServiceClient } = require('@google-cloud/secret-manager');
const secretClient = new SecretManagerServiceClient();

let secretCache = {};

const getSecret = async (secretName) => {
  if (secretCache[secretName]) {
    return secretCache[secretName];
  }
  
  const name = `projects/${process.env.GOOGLE_CLOUD_PROJECT}/secrets/${secretName}/versions/latest`;
  
  try {
    const [version] = await secretClient.accessSecretVersion({ name });
    const secret = version.payload.data.toString();
    
    // Cache secret (consider TTL in production)
    secretCache[secretName] = secret;
    return secret;
    
  } catch (error) {
    console.error(`Failed to access secret ${secretName}:`, error);
    throw error;
  }
};

functions.http('secureFunction', async (req, res) => {
  try {
    const apiKey = await getSecret('external-api-key');
    const dbPassword = await getSecret('database-password');
    
    // Use secrets
    const result = await callExternalAPI(apiKey, req.body);
    
    res.json(result);
  } catch (error) {
    console.error('Function error:', error);
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

## Monitoring & Logging

### Structured Logging
```javascript
const { Logging } = require('@google-cloud/logging');
const logging = new Logging();
const log = logging.log('my-function-log');

const createLogger = (requestId) => {
  return {
    info: (message, metadata = {}) => {
      const entry = log.entry({
        resource: { type: 'cloud_function' },
        severity: 'INFO'
      }, {
        message,
        requestId,
        timestamp: new Date().toISOString(),
        ...metadata
      });
      
      log.write(entry);
    },
    
    error: (message, error, metadata = {}) => {
      const entry = log.entry({
        resource: { type: 'cloud_function' },
        severity: 'ERROR'
      }, {
        message,
        requestId,
        error: {
          name: error?.name,
          message: error?.message,
          stack: error?.stack
        },
        timestamp: new Date().toISOString(),
        ...metadata
      });
      
      log.write(entry);
    },
    
    warn: (message, metadata = {}) => {
      const entry = log.entry({
        resource: { type: 'cloud_function' },
        severity: 'WARNING'
      }, {
        message,
        requestId,
        timestamp: new Date().toISOString(),
        ...metadata
      });
      
      log.write(entry);
    }
  };
};

functions.http('loggedFunction', (req, res) => {
  const requestId = req.get('X-Cloud-Trace-Context') || 
                   Math.random().toString(36).substring(7);
  const logger = createLogger(requestId);
  
  logger.info('Function started', { 
    method: req.method, 
    path: req.path 
  });
  
  try {
    const result = processRequest(req.body);
    
    logger.info('Function completed successfully', { 
      resultSize: JSON.stringify(result).length 
    });
    
    res.json(result);
  } catch (error) {
    logger.error('Function failed', error, { 
      requestBody: req.body 
    });
    
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

### Custom Metrics
```javascript
const { Monitoring } = require('@google-cloud/monitoring');
const monitoring = new Monitoring.MetricServiceClient();

const recordCustomMetric = async (metricType, value, labels = {}) => {
  const projectId = process.env.GOOGLE_CLOUD_PROJECT;
  const projectPath = monitoring.projectPath(projectId);
  
  const point = {
    interval: {
      endTime: {
        seconds: Date.now() / 1000
      }
    },
    value: {
      doubleValue: value
    }
  };
  
  const timeSeries = {
    metric: {
      type: `custom.googleapis.com/${metricType}`,
      labels: labels
    },
    resource: {
      type: 'cloud_function',
      labels: {
        function_name: process.env.FUNCTION_NAME || 'unknown',
        region: process.env.FUNCTION_REGION || 'unknown'
      }
    },
    points: [point]
  };
  
  try {
    await monitoring.createTimeSeries({
      name: projectPath,
      timeSeries: [timeSeries]
    });
  } catch (error) {
    console.error('Failed to record metric:', error);
  }
};

functions.http('monitoredFunction', async (req, res) => {
  const startTime = Date.now();
  
  try {
    const result = await processRequest(req.body);
    
    // Record success metrics
    const duration = Date.now() - startTime;
    await recordCustomMetric('request_duration', duration, {
      status: 'success'
    });
    
    await recordCustomMetric('requests_processed', 1, {
      status: 'success'
    });
    
    res.json(result);
    
  } catch (error) {
    // Record error metrics
    await recordCustomMetric('requests_processed', 1, {
      status: 'error'
    });
    
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

## Performance Optimization

### Connection Pooling
```javascript
const { Pool } = require('pg');

// Create connection pool outside function handler
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 1, // Cloud Functions have limited concurrency
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});

functions.http('databaseFunction', async (req, res) => {
  const client = await pool.connect();
  
  try {
    const result = await client.query(
      'SELECT * FROM users WHERE id = $1', 
      [req.params.id]
    );
    
    res.json(result.rows[0]);
  } catch (error) {
    console.error('Database error:', error);
    res.status(500).json({ error: 'Database error' });
  } finally {
    client.release();
  }
});

// Graceful shutdown
process.on('SIGTERM', async () => {
  await pool.end();
});
```

### Caching Strategies
```javascript
const NodeCache = require('node-cache');

// In-memory cache (survives across invocations in same instance)
const cache = new NodeCache({ 
  stdTTL: 300, // 5 minutes
  checkperiod: 60 
});

const getCachedData = async (key, fetchFunction) => {
  // Check cache first
  let data = cache.get(key);
  
  if (data === undefined) {
    // Cache miss - fetch data
    console.log(`Cache miss for key: ${key}`);
    data = await fetchFunction();
    
    // Store in cache
    cache.set(key, data);
  } else {
    console.log(`Cache hit for key: ${key}`);
  }
  
  return data;
};

functions.http('cachedFunction', async (req, res) => {
  const userId = req.params.id;
  const cacheKey = `user:${userId}`;
  
  try {
    const userData = await getCachedData(cacheKey, () => 
      fetchUserFromDatabase(userId)
    );
    
    res.json(userData);
  } catch (error) {
    res.status(500).json({ error: 'Failed to fetch user data' });
  }
});
```

### Memory Optimization
```javascript
// Efficient memory usage patterns
const processLargeDataset = async (data) => {
  const batchSize = 1000;
  const results = [];
  
  // Process in batches to avoid memory issues
  for (let i = 0; i < data.length; i += batchSize) {
    const batch = data.slice(i, i + batchSize);
    const batchResults = await processBatch(batch);
    results.push(...batchResults);
    
    // Force garbage collection between batches
    if (global.gc) {
      global.gc();
    }
  }
  
  return results;
};

// Monitor memory usage
const monitorMemory = () => {
  const usage = process.memoryUsage();
  
  console.log('Memory usage:', {
    rss: `${Math.round(usage.rss / 1024 / 1024)} MB`,
    heapTotal: `${Math.round(usage.heapTotal / 1024 / 1024)} MB`,
    heapUsed: `${Math.round(usage.heapUsed / 1024 / 1024)} MB`,
    external: `${Math.round(usage.external / 1024 / 1024)} MB`
  });
};

functions.http('memoryOptimizedFunction', async (req, res) => {
  monitorMemory();
  
  try {
    const result = await processLargeDataset(req.body.data);
    
    monitorMemory();
    res.json({ 
      processed: result.length,
      result: result 
    });
    
  } catch (error) {
    console.error('Processing error:', error);
    res.status(500).json({ error: 'Processing failed' });
  }
});
```

## Cost Optimization

### Execution Monitoring
```javascript
// Cost tracking
const trackExecution = async (functionName, startTime, memoryUsed) => {
  const duration = Date.now() - startTime;
  const gbSeconds = (memoryUsed / 1024 / 1024 / 1024) * (duration / 1000);
  
  // Current GCF pricing (approximate)
  const pricePerGbSecond = 0.0000025;
  const estimatedCost = gbSeconds * pricePerGbSecond;
  
  console.log('Execution metrics:', {
    functionName,
    duration: `${duration}ms`,
    memoryUsed: `${Math.round(memoryUsed / 1024 / 1024)}MB`,
    gbSeconds: gbSeconds.toFixed(6),
    estimatedCost: `$${estimatedCost.toFixed(8)}`
  });
  
  // Send to monitoring
  await recordCustomMetric('execution_cost', estimatedCost, {
    function_name: functionName
  });
};

functions.http('costOptimizedFunction', async (req, res) => {
  const startTime = Date.now();
  const functionName = process.env.FUNCTION_NAME;
  
  try {
    const result = await processRequest(req.body);
    
    const memoryUsage = process.memoryUsage();
    await trackExecution(functionName, startTime, memoryUsage.heapUsed);
    
    res.json(result);
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

## Deployment Strategies

### CI/CD with Cloud Build
```yaml
# cloudbuild.yaml
steps:
  # Install dependencies
  - name: 'node:18'
    entrypoint: npm
    args: ['ci']
  
  # Run tests
  - name: 'node:18'
    entrypoint: npm
    args: ['test']
  
  # Deploy to staging
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        gcloud functions deploy my-function-staging \
          --runtime nodejs18 \
          --trigger-http \
          --entry-point hello \
          --set-env-vars NODE_ENV=staging
  
  # Run integration tests
  - name: 'node:18'
    entrypoint: npm
    args: ['run', 'test:integration']
    env:
      - 'FUNCTION_URL=https://us-central1-${PROJECT_ID}.cloudfunctions.net/my-function-staging'
  
  # Deploy to production
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        gcloud functions deploy my-function-prod \
          --runtime nodejs18 \
          --trigger-http \
          --entry-point hello \
          --set-env-vars NODE_ENV=production

substitutions:
  _DEPLOY_ENV: 'production'

options:
  logging: CLOUD_LOGGING_ONLY
```

## Production Patterns

### Circuit Breaker Implementation
```javascript
class CircuitBreaker {
  constructor(threshold = 5, timeout = 60000, monitor = console.log) {
    this.threshold = threshold;
    this.timeout = timeout;
    this.monitor = monitor;
    this.failures = 0;
    this.state = 'CLOSED';
    this.nextAttempt = 0;
  }
  
  async call(fn, context = {}) {
    if (this.state === 'OPEN') {
      if (Date.now() < this.nextAttempt) {
        this.monitor('Circuit breaker OPEN', { context });
        throw new Error('Circuit breaker is OPEN');
      }
      this.state = 'HALF_OPEN';
      this.monitor('Circuit breaker HALF_OPEN', { context });
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure(error);
      throw error;
    }
  }
  
  onSuccess() {
    this.failures = 0;
    if (this.state === 'HALF_OPEN') {
      this.state = 'CLOSED';
      this.monitor('Circuit breaker CLOSED');
    }
  }
  
  onFailure(error) {
    this.failures++;
    this.monitor('Circuit breaker failure', { 
      failures: this.failures,
      error: error.message 
    });
    
    if (this.failures >= this.threshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.timeout;
      this.monitor('Circuit breaker OPENED', { 
        threshold: this.threshold,
        timeout: this.timeout 
      });
    }
  }
}

const externalServiceBreaker = new CircuitBreaker(3, 30000);

functions.http('resilientFunction', async (req, res) => {
  try {
    const result = await externalServiceBreaker.call(
      () => callExternalService(req.body),
      { requestId: req.get('X-Cloud-Trace-Context') }
    );
    
    res.json(result);
  } catch (error) {
    console.error('Service call failed:', error);
    res.status(503).json({ 
      error: 'Service temporarily unavailable' 
    });
  }
});
```

---

## Resources
- [Google Cloud Functions Documentation](https://cloud.google.com/functions/docs)
- [Cloud Run Documentation](https://cloud.google.com/run/docs)
- [Firebase Functions](https://firebase.google.com/docs/functions)
- [Google Cloud Functions Pricing](https://cloud.google.com/functions/pricing)

---
*Originally compiled from various sources. Contributions welcome!*