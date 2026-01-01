# Docker Registry + UI (joxit)

This docker-compose launches:
- `registry:2` on port `5000` with Basic Authentication
- `joxit/docker-registry-ui` on port `8081` as the web UI

The UI is configured to proxy API calls to the registry container to avoid CORS issues, and image deletion is enabled.

## Setup Authentication

### 1. Add users to registry

**On Windows (PowerShell/CMD):**
```batch
add-user.bat admin
add-user.bat developer
add-user.bat ci-user
```

**On Linux/Mac (bash):**
```bash
chmod +x add-user.sh
./add-user.sh admin
./add-user.sh developer
./add-user.sh ci-user
```

**Manual method (nếu script không hoạt động):**
```bash
# Create user with htpasswd
docker run --rm -i httpd:2 htpasswd -nB admin >> ./auth/htpasswd
# Enter password when prompted
```

### 2. Start/Restart the registry
```bash
docker compose down
docker compose up -d

# Or just restart registry to apply auth changes
docker compose restart registry
```

## Run

```bash
# From this folder
docker compose up -d

# View logs (optional)
docker compose logs -f registry-ui
```

Open the UI:
- http://localhost:8081

Registry endpoint (for CLI):
- http://localhost:5000

## Push and pull examples

### Login to registry first
```bash
# Login with your username and password
docker login localhost:5000
# Enter username: admin (or your username)
# Enter password: ******

# Verify login
cat ~/.docker/config.json
```

### Example 1: Alpine Linux với nhiều phiên bản
```bash
# Pull base images
docker pull alpine:3.20
docker pull alpine:3.19
docker pull alpine:latest

# Tag với các phiên bản khác nhau
docker tag alpine:3.20 localhost:5000/demo/alpine:3.20
docker tag alpine:3.20 localhost:5000/demo/alpine:3.20.0
docker tag alpine:3.19 localhost:5000/demo/alpine:3.19
docker tag alpine:latest localhost:5000/demo/alpine:latest

# Push tất cả các phiên bản
docker push localhost:5000/demo/alpine:3.20
docker push localhost:5000/demo/alpine:3.20.0
docker push localhost:5000/demo/alpine:3.19
docker push localhost:5000/demo/alpine:latest

# Pull về để test
docker pull localhost:5000/demo/alpine:3.20
```

### Example 2: Nginx web server
```bash
# Pull nginx images
docker pull nginx:1.26
docker pull nginx:1.25
docker pull nginx:alpine

# Tag với semantic versioning
docker tag nginx:1.26 localhost:5000/web/nginx:1.26.0
docker tag nginx:1.26 localhost:5000/web/nginx:1.26
docker tag nginx:1.26 localhost:5000/web/nginx:latest
docker tag nginx:1.25 localhost:5000/web/nginx:1.25.0
docker tag nginx:alpine localhost:5000/web/nginx:alpine

# Push lên registry
docker push localhost:5000/web/nginx:1.26.0
docker push localhost:5000/web/nginx:1.26
docker push localhost:5000/web/nginx:latest
docker push localhost:5000/web/nginx:1.25.0
docker push localhost:5000/web/nginx:alpine
```

### Example 3: Redis database
```bash
# Pull redis
docker pull redis:7.2
docker pull redis:7.0

# Tag với project structure
docker tag redis:7.2 localhost:5000/database/redis:7.2.4
docker tag redis:7.2 localhost:5000/database/redis:7.2
docker tag redis:7.2 localhost:5000/database/redis:stable
docker tag redis:7.0 localhost:5000/database/redis:7.0.15

# Push
docker push localhost:5000/database/redis:7.2.4
docker push localhost:5000/database/redis:7.2
docker push localhost:5000/database/redis:stable
docker push localhost:5000/database/redis:7.0.15
```

### Example 4: Node.js application images
```bash
# Pull node images
docker pull node:20-alpine
docker pull node:18-alpine
docker pull node:20

# Tag cho CI/CD environments
docker tag node:20-alpine localhost:5000/apps/nodejs:20.11-alpine
docker tag node:20-alpine localhost:5000/apps/nodejs:v20-production
docker tag node:18-alpine localhost:5000/apps/nodejs:18.19-alpine
docker tag node:20 localhost:5000/apps/nodejs:20-dev

# Push
docker push localhost:5000/apps/nodejs:20.11-alpine
docker push localhost:5000/apps/nodejs:v20-production
docker push localhost:5000/apps/nodejs:18.19-alpine
docker push localhost:5000/apps/nodejs:20-dev
```

### Example 5: Python images với version tags
```bash
# Pull python
docker pull python:3.12-slim
docker pull python:3.11-alpine

# Tag với detailed versions
docker tag python:3.12-slim localhost:5000/apps/python:3.12.1-slim
docker tag python:3.12-slim localhost:5000/apps/python:3.12-slim
docker tag python:3.12-slim localhost:5000/apps/python:latest
docker tag python:3.11-alpine localhost:5000/apps/python:3.11.7-alpine

# Push
docker push localhost:5000/apps/python:3.12.1-slim
docker push localhost:5000/apps/python:3.12-slim
docker push localhost:5000/apps/python:latest
docker push localhost:5000/apps/python:3.11.7-alpine
```

### Quick Test Script (All in one)
```bash
# Quick test - push một vài images cơ bản
docker pull alpine:latest && \
docker tag alpine:latest localhost:5000/test/alpine:v1.0.0 && \
docker push localhost:5000/test/alpine:v1.0.0

docker pull nginx:alpine && \
docker tag nginx:alpine localhost:5000/test/nginx:v2.1.3 && \
docker push localhost:5000/test/nginx:v2.1.3

docker pull redis:alpine && \
docker tag redis:alpine localhost:5000/test/redis:v3.2.1 && \
docker push localhost:5000/test/redis:v3.2.1

echo "✅ Test complete! Check http://localhost:8081 to view your images"
```

### Verify images in registry
```bash
# Login first (nếu chưa login)
docker login localhost:5000

# List all repositories (với authentication)
curl -u admin:your_password http://localhost:5000/v2/_catalog

# List tags for a specific repository
curl -u admin:your_password http://localhost:5000/v2/demo/alpine/tags/list
curl -u admin:your_password http://localhost:5000/v2/web/nginx/tags/list
curl -u admin:your_password http://localhost:5000/v2/database/redis/tags/list

# Or access the UI at http://localhost:8081 (login required in browser)
```

### Logout
```bash
docker logout localhost:5000
```

## Managing Users

### Add more users
```bash
# Windows
add-user.bat newuser

# Linux/Mac
./add-user.sh newuser

# Restart registry to apply
docker compose restart registry
```

### Remove a user
```bash
# Edit the htpasswd file manually
# Remove the line containing the username
nano ./auth/htpasswd
# Or on Windows: notepad .\auth\htpasswd

# Restart registry
docker compose restart registry
```

### View all users
```bash
# Linux/Mac/Git Bash
cat ./auth/htpasswd | cut -d: -f1

# Windows PowerShell
Get-Content .\auth\htpasswd | ForEach-Object { $_.Split(':')[0] }
```

## CI/CD Integration

### GitHub Actions example
```yaml
- name: Login to Private Registry
  run: |
    echo "${{ secrets.REGISTRY_PASSWORD }}" | docker login localhost:5000 -u ${{ secrets.REGISTRY_USERNAME }} --password-stdin

- name: Push image
  run: |
    docker push localhost:5000/myapp:${{ github.sha }}
```

### GitLab CI example
```yaml
before_script:
  - echo "$REGISTRY_PASSWORD" | docker login localhost:5000 -u "$REGISTRY_USERNAME" --password-stdin

build:
  script:
    - docker push localhost:5000/myapp:$CI_COMMIT_SHA
```

### Jenkins example
```groovy
withCredentials([usernamePassword(credentialsId: 'registry-creds', 
                                  usernameVariable: 'USERNAME', 
                                  passwordVariable: 'PASSWORD')]) {
    sh 'echo $PASSWORD | docker login localhost:5000 -u $USERNAME --password-stdin'
    sh 'docker push localhost:5000/myapp:latest'
}
```

## Notes (Windows / Docker Desktop)
- This stack uses HTTP (no TLS) on `localhost:5000`. For pushing from the Docker client, you may need to allow an insecure registry in Docker Desktop:
  1) Docker Desktop → Settings → Docker Engine
  2) Add or merge:
     ```json
     {
       "insecure-registries": ["localhost:5000"]
     }
     ```
  3) Apply & Restart
- Image data is persisted in a named volume `registry-data`.
- Deleting images removes tags. To reclaim disk space, you may run garbage collection (with downtime):
  ```bash
  docker compose stop registry
  docker compose run --rm registry registry garbage-collect /etc/docker/registry/config.yml
  docker compose start registry
  ```

## Customization
- Change published ports in `docker-compose.yml` if 5000/8081 are in use.
- Set `REGISTRY_TITLE`, `THEME`, or other UI options if desired.
- For production, consider adding TLS (reverse proxy like Traefik/Nginx) and enabling authentication on the registry.
