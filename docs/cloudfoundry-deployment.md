# Cloud Foundry Deployment Guide

This guide provides instructions for deploying **Docling Serve** on Cloud Foundry.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Deployment Options](#deployment-options)
- [Advanced Configuration](#advanced-configuration)
- [Scaling](#scaling)
- [Monitoring](#monitoring)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before deploying to Cloud Foundry, ensure you have:

1. **Cloud Foundry CLI** installed ([Installation Guide](https://docs.cloudfoundry.org/cf-cli/install-go-cli.html))
2. **Access to a Cloud Foundry environment** (e.g., IBM Cloud, SAP BTP, Pivotal, etc.)
3. **CF CLI logged in** to your target Cloud Foundry space

```bash
# Login to Cloud Foundry
cf login -a <API_ENDPOINT>

# Target your organization and space
cf target -o <ORG> -s <SPACE>
```

---

## Quick Start

### 1. Deploy with Default Configuration

The simplest way to deploy Docling Serve to Cloud Foundry:

```bash
# Clone the repository
git clone https://github.com/docling-project/docling-serve.git
cd docling-serve

# Deploy to Cloud Foundry
cf push
```

This will:
- Deploy the application with the settings defined in `manifest.yml`
- Allocate 4GB memory and 8GB disk space
- Start the server on a random route
- Use the local async engine with 2 workers

### 2. Verify Deployment

```bash
# Check application status
cf apps

# Get application details
cf app docling-serve

# View recent logs
cf logs docling-serve --recent

# Stream live logs
cf logs docling-serve
```

### 3. Access the Application

```bash
# Get the application route
cf app docling-serve | grep routes

# Test the health endpoint
curl https://<your-app-route>/health

# Access API documentation
open https://<your-app-route>/docs
```

---

## Configuration

### Environment Variables

Cloud Foundry deployment can be customized using environment variables. Update the `manifest.yml` or set variables via CLI:

```bash
# Set environment variable
cf set-env docling-serve DOCLING_SERVE_ENABLE_UI true

# Restage the application
cf restage docling-serve
```

#### Key Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `UVICORN_HOST` | `0.0.0.0` | Server host binding |
| `UVICORN_PORT` | `5001` | Server port (use `$PORT` in CF) |
| `UVICORN_WORKERS` | `2` | Number of Uvicorn worker processes |
| `DOCLING_SERVE_ENABLE_UI` | `false` | Enable web UI interface |
| `DOCLING_SERVE_API_KEY` | `""` | API authentication key |
| `DOCLING_SERVE_ENG_KIND` | `local` | Async engine: `local`, `rq`, `kfp` |
| `DOCLING_SERVE_ENG_LOC_NUM_WORKERS` | `2` | Number of local workers |
| `DOCLING_SERVE_MAX_DOCUMENT_TIMEOUT` | `3600` | Max document processing timeout (seconds) |
| `DOCLING_SERVE_CORS_ORIGINS` | `["*"]` | CORS allowed origins |

See [docs/configuration.md](./configuration.md) for complete list.

---

## Deployment Options

### Option 1: Basic Deployment (CPU-only)

Default configuration suitable for most use cases:

```bash
cf push
```

**Features:**
- CPU-based processing
- Local async engine
- 2 worker processes
- 4GB memory, 8GB disk

### Option 2: Deployment with Redis Queue (RQ)

For distributed task processing with multiple workers:

#### Step 1: Create Redis Service

```bash
# Create Redis service (service name may vary by provider)
cf create-service redis-service basic-plan docling-redis

# Wait for service to be ready
cf service docling-redis
```

#### Step 2: Update manifest.yml

Uncomment the RQ configuration section in `manifest.yml`:

```yaml
applications:
- name: docling-serve-rq
  memory: 4G
  instances: 1
  env:
    DOCLING_SERVE_ENG_KIND: "rq"
    DOCLING_SERVE_ENG_RQ_REDIS_URL: "redis://user:password@redis-host:6379/"
  services:
    - docling-redis
```

#### Step 3: Deploy API Server and Workers

```bash
# Deploy the API server
cf push docling-serve-rq

# Deploy RQ workers (2 instances)
cf push docling-serve-rq-worker
```

### Option 3: Custom Domain and Route

```bash
# Deploy with custom route
cf push docling-serve -n my-docling-api -d mydomain.com

# Or map route after deployment
cf map-route docling-serve mydomain.com --hostname my-docling-api
```

### Option 4: Deployment with Authentication

```bash
# Set API key
cf set-env docling-serve DOCLING_SERVE_API_KEY "your-secret-api-key"

# Restage the application
cf restage docling-serve
```

Then access the API with authentication:

```bash
curl -X POST https://<your-app-route>/v1/convert/source \
  -H "X-Api-Key: your-secret-api-key" \
  -H "Content-Type: application/json" \
  -d '{"sources": [{"kind": "http", "url": "https://arxiv.org/pdf/2501.17887"}]}'
```

---

## Advanced Configuration

### Memory and Disk Allocation

Adjust resources based on your workload:

```yaml
applications:
- name: docling-serve
  memory: 8G          # Increase for larger documents
  disk_quota: 16G     # Increase for model caching
  instances: 2        # Scale horizontally
```

Or via CLI:

```bash
cf scale docling-serve -m 8G -k 16G -i 2
```

### Health Check Configuration

The manifest includes HTTP health check configuration:

```yaml
health-check-type: http
health-check-http-endpoint: /health
timeout: 180
```

Monitor health:

```bash
# Check application health
cf app docling-serve

# View health check events
cf events docling-serve
```

### Performance Tuning

Optimize for your workload:

```bash
# Increase worker processes
cf set-env docling-serve UVICORN_WORKERS 4

# Increase timeout for long-running conversions
cf set-env docling-serve DOCLING_SERVE_MAX_DOCUMENT_TIMEOUT 7200

# Configure thread count for CPU operations
cf set-env docling-serve OMP_NUM_THREADS 8

# Restage
cf restage docling-serve
```

### Enable OpenTelemetry Metrics

```bash
cf set-env docling-serve DOCLING_SERVE_OTEL_ENABLE_METRICS true
cf set-env docling-serve DOCLING_SERVE_OTEL_ENABLE_TRACES true
cf set-env docling-serve DOCLING_SERVE_OTEL_SERVICE_NAME "docling-prod"
cf restage docling-serve
```

Access metrics at: `https://<your-app-route>/metrics`

---

## Scaling

### Horizontal Scaling

Scale the number of application instances:

```bash
# Scale to 3 instances
cf scale docling-serve -i 3

# Auto-scaling (if supported by your CF provider)
cf create-service app-autoscaler standard docling-autoscaler
cf bind-service docling-serve docling-autoscaler
```

### Vertical Scaling

Increase memory or disk:

```bash
# Increase memory to 8GB
cf scale docling-serve -m 8G

# Increase disk to 16GB
cf scale docling-serve -k 16G
```

### Worker Scaling (RQ Engine)

Scale RQ workers independently:

```bash
# Scale worker instances
cf scale docling-serve-rq-worker -i 5

# Each worker can process documents in parallel
```

---

## Monitoring

### View Logs

```bash
# Recent logs
cf logs docling-serve --recent

# Stream live logs
cf logs docling-serve

# Filter for errors
cf logs docling-serve | grep ERROR
```

### Application Metrics

```bash
# View application statistics
cf app docling-serve

# CPU and memory usage
cf app docling-serve --guid
cf curl /v3/processes/$(cf app docling-serve --guid)/stats
```

### Health Monitoring

```bash
# Check health endpoint
curl https://<your-app-route>/health

# Check version
curl https://<your-app-route>/version

# Prometheus metrics (if enabled)
curl https://<your-app-route>/metrics
```

### Application Events

```bash
# View recent events
cf events docling-serve

# Continuous event monitoring
watch -n 5 cf events docling-serve
```

---

## Troubleshooting

### Application Won't Start

**Check logs:**
```bash
cf logs docling-serve --recent
```

**Common issues:**

1. **Memory exceeded:**
   - Increase memory allocation: `cf scale docling-serve -m 8G`

2. **Port binding error:**
   - Ensure the app binds to `$PORT` environment variable
   - Check `manifest.yml`: `command: docling-serve run --host 0.0.0.0 --port $PORT`

3. **Buildpack issues:**
   - Ensure `runtime.txt` specifies Python 3.10-3.13
   - Check `pyproject.toml` for dependencies

### Slow Performance

1. **Increase worker count:**
   ```bash
   cf set-env docling-serve UVICORN_WORKERS 4
   cf set-env docling-serve DOCLING_SERVE_ENG_LOC_NUM_WORKERS 4
   cf restage docling-serve
   ```

2. **Scale horizontally:**
   ```bash
   cf scale docling-serve -i 3
   ```

3. **Increase memory:**
   ```bash
   cf scale docling-serve -m 8G
   ```

### Connection Timeouts

Increase timeout settings:

```bash
cf set-env docling-serve UVICORN_TIMEOUT_KEEP_ALIVE 120
cf set-env docling-serve DOCLING_SERVE_MAX_DOCUMENT_TIMEOUT 7200
cf restage docling-serve
```

### Redis Connection Issues (RQ Engine)

Check service binding:

```bash
# Verify service is bound
cf services

# Check service credentials
cf env docling-serve-rq

# Restart application
cf restart docling-serve-rq
```

### Out of Disk Space

Increase disk quota:

```bash
cf scale docling-serve -k 16G
```

### Debug Mode

Enable verbose logging:

```bash
cf set-env docling-serve LOG_LEVEL DEBUG
cf restage docling-serve
```

---

## Example API Calls

After deployment, test your API:

### Convert PDF from URL

```bash
curl -X POST https://<your-app-route>/v1/convert/source \
  -H "Content-Type: application/json" \
  -d '{
    "sources": [{"kind": "http", "url": "https://arxiv.org/pdf/2501.17887"}],
    "options": {"to_formats": ["md", "json"], "ocr": true},
    "target": {"kind": "inbody"}
  }'
```

### Convert File (Async)

```bash
# Submit conversion task
TASK_ID=$(curl -X POST https://<your-app-route>/v1/convert/file/async \
  -F 'files=@document.pdf' \
  -F 'to_formats=md' | jq -r '.task_id')

# Check status
curl https://<your-app-route>/v1/status/poll/$TASK_ID

# Get result
curl https://<your-app-route>/v1/result/$TASK_ID
```

---

## Best Practices

1. **Use RQ engine for production** with multiple workers for better scalability
2. **Set API key** for authentication in production environments
3. **Enable metrics** for monitoring and observability
4. **Configure CORS** appropriately for your use case
5. **Scale horizontally** rather than vertically when possible
6. **Monitor logs** regularly for errors and performance issues
7. **Use health checks** to ensure application reliability
8. **Set appropriate timeouts** based on document complexity

---

## Additional Resources

- [Docling Serve Documentation](./README.md)
- [Cloud Foundry Documentation](https://docs.cloudfoundry.org/)
- [Configuration Guide](./configuration.md)
- [API Usage Guide](./usage.md)

---

## Support

For issues specific to Docling Serve, please refer to the [GitHub repository](https://github.com/docling-project/docling-serve/issues).

For Cloud Foundry-specific issues, consult your Cloud Foundry provider's documentation.
