# Quick Start - Docker Registry với Authentication

## 🔐 Credentials mặc định
```
Username: admin
Password: admin123
```

## 🚀 Quick Commands

### 1. Login vào registry
```bash
docker login localhost:5000
# Username: admin
# Password: admin123

# Hoặc login không cần prompt:
echo "admin123" | docker login localhost:5000 -u admin --password-stdin
```

### 2. Push image nhanh
```bash
# Pull một image bất kỳ
docker pull alpine:latest

# Tag image
docker tag alpine:latest localhost:5000/myapp/alpine:v1.0.0

# Push lên registry (cần login trước)
docker push localhost:5000/myapp/alpine:v1.0.0
```

### 3. Test với nhiều images và tags
```bash
# Login
docker login localhost:5000 -u admin

# Test 1: Alpine
docker pull alpine:latest
docker tag alpine:latest localhost:5000/test/alpine:v1.0.0
docker tag alpine:latest localhost:5000/test/alpine:latest
docker push localhost:5000/test/alpine:v1.0.0
docker push localhost:5000/test/alpine:latest

# Test 2: Nginx
docker pull nginx:alpine
docker tag nginx:alpine localhost:5000/web/nginx:v2.1.0
docker tag nginx:alpine localhost:5000/web/nginx:alpine
docker push localhost:5000/web/nginx:v2.1.0
docker push localhost:5000/web/nginx:alpine

# Test 3: Redis
docker pull redis:alpine
docker tag redis:alpine localhost:5000/db/redis:v7.2.0
docker tag redis:alpine localhost:5000/db/redis:stable
docker push localhost:5000/db/redis:v7.2.0
docker push localhost:5000/db/redis:stable

# Test 4: Node.js
docker pull node:20-alpine
docker tag node:20-alpine localhost:5000/apps/nodejs:v20.0.0
docker tag node:20-alpine localhost:5000/apps/nodejs:lts
docker push localhost:5000/apps/nodejs:v20.0.0
docker push localhost:5000/apps/nodejs:lts

echo "✅ Done! Check http://localhost:8081"
```

### 4. Xem images trong registry
```bash
# Via curl (với authentication)
curl -u admin:admin123 http://localhost:5000/v2/_catalog

# Xem tags của một repository
curl -u admin:admin123 http://localhost:5000/v2/test/alpine/tags/list
curl -u admin:admin123 http://localhost:5000/v2/web/nginx/tags/list

# Via Web UI (mở browser)
# http://localhost:8081
```

### 5. Pull image về
```bash
# Pull từ registry
docker pull localhost:5000/test/alpine:v1.0.0
docker pull localhost:5000/web/nginx:v2.1.0

# Verify
docker images | grep localhost:5000
```

## 👥 Quản lý Users

### Thêm user mới
```bash
# Windows
add-user.bat developer dev123
add-user.bat ci-user ci-password

# Linux/Mac
./add-user.sh developer dev123
./add-user.sh ci-user ci-password

# Restart để apply
docker compose restart registry
```

### Xem danh sách users
```bash
# Windows PowerShell
Get-Content .\auth\htpasswd | ForEach-Object { $_.Split(':')[0] }

# Linux/Mac/Git Bash
cat ./auth/htpasswd | cut -d: -f1
```

### Xóa user
```bash
# Edit file htpasswd và xóa dòng chứa username
notepad .\auth\htpasswd  # Windows
nano ./auth/htpasswd     # Linux/Mac

# Restart
docker compose restart registry
```

## 🔄 Reset mật khẩu

```bash
# Xóa file htpasswd
rm ./auth/htpasswd  # Linux/Mac
del .\auth\htpasswd  # Windows

# Tạo lại user admin
docker run --rm --entrypoint htpasswd httpd:2 -Bbn admin admin123 > ./auth/htpasswd

# Restart registry
docker compose restart registry
```

## 🧪 CI/CD Integration Examples

### GitHub Actions
```yaml
name: Push to Registry

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Login to Registry
        run: |
          echo "${{ secrets.REGISTRY_PASSWORD }}" | docker login localhost:5000 -u ${{ secrets.REGISTRY_USERNAME }} --password-stdin
      
      - name: Build and Push
        run: |
          docker build -t localhost:5000/myapp:${{ github.sha }} .
          docker push localhost:5000/myapp:${{ github.sha }}
```

### Docker Compose với private registry
```yaml
services:
  app:
    image: localhost:5000/myapp:latest
    # Docker sẽ tự động dùng credentials từ ~/.docker/config.json
```

## 🌐 Access từ máy khác

Để push/pull từ máy khác trong mạng:

1. **Thay `localhost` bằng IP của máy host:**
   ```bash
   # Ví dụ: IP là 192.168.1.100
   docker login 192.168.1.100:5000
   docker tag alpine:latest 192.168.1.100:5000/test/alpine:v1
   docker push 192.168.1.100:5000/test/alpine:v1
   ```

2. **Cấu hình insecure registry trên máy client:**
   - Docker Desktop: Settings → Docker Engine
   - Add: `"insecure-registries": ["192.168.1.100:5000"]`
   - Restart Docker

## 📊 Monitoring

```bash
# Xem logs
docker logs -f registry
docker logs -f registry-ui

# Kiểm tra status
docker compose ps

# Xem disk usage
du -sh ./registry-data  # Linux/Mac
```

## 🗑️ Cleanup

```bash
# Delete image from registry (via UI or curl)
curl -u admin:admin123 -X DELETE http://localhost:5000/v2/test/alpine/manifests/sha256:xxxxx

# Garbage collection để reclaim space
docker compose stop registry
docker compose run --rm registry registry garbage-collect /etc/docker/registry/config.yml
docker compose start registry
```

## 🆘 Troubleshooting

### Không login được?
```bash
# Check registry logs
docker logs registry

# Verify htpasswd file
cat ./auth/htpasswd

# Recreate password
docker run --rm --entrypoint htpasswd httpd:2 -Bbn admin admin123 > ./auth/htpasswd
docker compose restart registry
```

### Push bị reject?
```bash
# Check login status
cat ~/.docker/config.json

# Re-login
docker logout localhost:5000
docker login localhost:5000
```

### UI không hiện images?
```bash
# Restart UI
docker compose restart registry-ui

# Check if UI can connect to registry
docker logs registry-ui
```
