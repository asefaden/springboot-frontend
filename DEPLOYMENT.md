# Deployment Guide: spring.app.aletcloud.com

## Environment Variables Setup

### Backend Environment Variables (Spring Boot)

```bash
# Database Configuration
DATABASE_URL=jdbc:postgresql://db.aletcloud.com:54334/boot
DATABASE_USERNAME=admin_boot
DATABASE_PASSWORD=your_secure_password_here
DATABASE_DRIVER=org.postgresql.Driver

# Server Configuration
SERVER_PORT=8080

# Additional configs (optional)
SPRING_PROFILES_ACTIVE=production
JAVA_OPTS=-Xmx512m -Xms256m
```

### Frontend Environment Variables (React)

```bash
REACT_APP_API_URL=https://spring.app.aletcloud.com/api
NODE_ENV=production
```

## Local Testing with Docker Compose

### 1. Create `.env` file in project root:

```env
# Database
DB_NAME=boot
DB_USER=admin_boot
DB_PASSWORD=your_secure_password

# API
API_BASE_URL=http://localhost:8080/api
```

### 2. Run locally:

```bash
cd /home/alet/Downloads/spring-main
docker-compose up --build
```

Access:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8080/api

## Production Deployment to Azure

### Option 1: Using Azure Container Apps (Recommended)

```bash
# 1. Login to Azure
az login

# 2. Create resource group
az group create --name spring-app-rg --location eastus

# 3. Create Container Registry
az acr create --resource-group spring-app-rg --name springappreg --sku Basic

# 4. Build and push images
az acr build --registry springappreg --image spring-backend:latest --file backend/Dockerfile ./backend
az acr build --registry springappreg --image spring-frontend:latest --file frontend/Dockerfile ./frontend

# 5. Create Container Apps Environment
az containerapp env create --name spring-env --resource-group spring-app-rg --location eastus

# 6. Create Backend Container App
az containerapp create \
  --name spring-backend \
  --resource-group spring-app-rg \
  --environment spring-env \
  --image springappreg.azurecr.io/spring-backend:latest \
  --target-port 8080 \
  --ingress external \
  --query properties.configuration.ingress.fqdn \
  --env-vars \
    DATABASE_URL="jdbc:postgresql://db.aletcloud.com:54334/boot" \
    DATABASE_USERNAME="admin_boot" \
    DATABASE_PASSWORD="$DB_PASSWORD" \
    SERVER_PORT="8080"

# 7. Create Frontend Container App (with custom domain)
az containerapp create \
  --name spring-frontend \
  --resource-group spring-app-rg \
  --environment spring-env \
  --image springappreg.azurecr.io/spring-frontend:latest \
  --target-port 80 \
  --ingress external \
  --env-vars REACT_APP_API_URL="https://spring.app.aletcloud.com/api"
```

### Option 2: Using App Service

```bash
# Create App Service Plan
az appservice plan create \
  --name spring-app-plan \
  --resource-group spring-app-rg \
  --sku B2 --is-linux

# Create Web App for Backend
az webapp create \
  --resource-group spring-app-rg \
  --plan spring-app-plan \
  --name spring-app-backend \
  --deployment-container-image-name-user springappreg.azurecr.io/spring-backend:latest

# Configure Environment Variables
az webapp config appsettings set \
  --resource-group spring-app-rg \
  --name spring-app-backend \
  --settings \
    DATABASE_URL="jdbc:postgresql://db.aletcloud.com:54334/boot" \
    DATABASE_USERNAME="admin_boot" \
    DATABASE_PASSWORD="$DB_PASSWORD" \
    SERVER_PORT="8080"
```

## Custom Domain Configuration

### 1. Update DNS Records

Add these DNS records to your domain registrar (aletcloud.com):

```
spring.app    A    <Your Azure App IP/CNAME>
```

### 2. Configure SSL/TLS Certificate

```bash
# Using Let's Encrypt via Azure
az webapp config ssl create \
  --resource-group spring-app-rg \
  --name spring-app-backend \
  --certificate-name spring-cert
```

### 3. Bind Custom Domain

```bash
az webapp config hostname add \
  --resource-group spring-app-rg \
  --webapp-name spring-app-backend \
  --hostname spring.app.aletcloud.com
```

## Security Best Practices

1. **Never commit credentials** - Use `.env` files and add to `.gitignore`
2. **Use Azure Key Vault** for sensitive data:

```bash
az keyvault create --name spring-vault --resource-group spring-app-rg

az keyvault secret set --vault-name spring-vault \
  --name DATABASE-PASSWORD \
  --value "your_password"
```

3. **Update app to use Key Vault**:
   - Add Azure Key Vault Spring Boot starter to pom.xml
   - Configure `azure.keyvault.enabled=true` in application.properties

## Health Checks & Monitoring

### Add Health Check Endpoint

```java
// Add to pom.xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Configure in application.properties

```properties
management.endpoints.web.exposure.include=health,info
management.endpoint.health.show-details=always
```

## Troubleshooting

### Check Logs
```bash
# View Container App logs
az containerapp logs show --name spring-backend --resource-group spring-app-rg

# View App Service logs
az webapp log tail --resource-group spring-app-rg --name spring-app-backend
```

### Database Connection Issues
- Verify firewall rules allow Azure app IPs
- Test connection: `psql -h db.aletcloud.com -U admin_boot -d boot`
- Check credentials in Key Vault

### Frontend API Connection
- Verify CORS is enabled in Spring Boot:

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("https://spring.app.aletcloud.com")
            .allowedMethods("*")
            .allowedHeaders("*");
    }
}
```

## Next Steps

1. **Build & Test Locally**: `docker-compose up --build`
2. **Push to Azure Container Registry**
3. **Deploy to Container Apps or App Service**
4. **Configure custom domain and SSL**
5. **Set up monitoring and alerts**
6. **Configure CI/CD pipeline** (GitHub Actions/Azure DevOps)

For detailed Azure deployment assistance, run:
```bash
# This will guide you through the full deployment process
copilot: Deploy to Azure
```
