# Azure Static Web Apps Setup Guide

## Prerequisites
- Azure subscription
- GitHub account
- Git installed locally

## Deployment Steps

### 1. Create Azure Static Web App
```bash
# Via Azure Portal
1. Go to Azure Portal (https://portal.azure.com)
2. Search for "Static Web Apps"
3. Click "Create"
4. Fill in the form:
   - Resource Group: Create new or select existing
   - Name: Your app name
   - Plan Type: Free (for development)
   - Region: Closest to your users
   - Source: GitHub
5. Authorize GitHub
6. Select your repository and branch (main)
7. Build presets: React
8. App location: /
9. API location: (leave empty)
10. Output location: dist
```

### 2. GitHub Secrets
The deployment workflow requires this secret:
- `AZURE_STATIC_WEB_APPS_API_TOKEN` - Generated automatically by Azure

### 3. Local Development
```bash
# Install dependencies
npm ci

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### 4. Environment Configuration
Create a `.env.local` file for local development:
```
VITE_API_URL=http://localhost:3000
VITE_ENVIRONMENT=development
```

### 5. Production Deployment
Push to the `main` branch to trigger automatic deployment:
```bash
git add .
git commit -m "Your commit message"
git push origin main
```

## Project Structure
- `src/` - React components and application code
- `public/` - Static assets
- `dist/` - Production build output
- `.github/workflows/` - GitHub Actions CI/CD pipeline
- `staticwebapp.config.json` - Azure Static Web Apps routing configuration

## Troubleshooting
- **Build failures**: Check GitHub Actions logs in the Actions tab
- **Routing issues**: Update `staticwebapp.config.json` for custom routes
- **API calls**: Ensure CORS is configured if using external APIs
