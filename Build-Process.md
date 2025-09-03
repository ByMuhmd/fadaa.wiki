This document outlines the build and deployment process for the FADA' application.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Development Build](#development-build)
3. [Production Build](#production-build)
4. [Build Configuration](#build-configuration)
5. [Environment Configuration](#environment-configuration)
6. [Optimization Techniques](#optimization-techniques)
7. [Build Troubleshooting](#build-troubleshooting)
8. [CI/CD Integration](#cicd-integration)
9. [Docker Build](#docker-build)
10. [Performance Budget](#performance-budget)

## Prerequisites

- Node.js 16.x or later
- npm 8.x or later
- Angular CLI 15.x or later
- Git

## Development Build

To start a development server with live reload:

```bash
# Install dependencies
npm install

# Start development server
ng serve

# Access the app at http://localhost:4200/
```

### Development Build Options

```bash
# Specify a different port
ng serve --port 4201

# Open the app in the default browser
ng serve --open

# Use a specific configuration
ng serve --configuration=staging

# Enable source maps for debugging
ng serve --source-map
```

## Production Build

To create a production build:

```bash
# Production build with AOT compilation
ng build --configuration production

# The build artifacts will be stored in the `dist/fadaa` directory
```

### Production Build Options

```bash
# Enable production mode
ng build --configuration production

# Enable production mode with budget warnings
ng build --configuration production --stats-json

# Analyze bundle size
npx webpack-bundle-analyzer dist/fadaa/stats.json

# Build with a specific environment file
ng build --configuration production --environment=staging
```

## Build Configuration

The build configuration is defined in `angular.json`:

```json
{
  "projects": {
    "fadaa": {
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:browser",
          "options": {
            "outputPath": "dist/fadaa",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": ["zone.js"],
            "tsConfig": "tsconfig.app.json",
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": ["src/styles.scss"],
            "scripts": []
          },
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kb",
                  "maximumError": "1mb"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "2kb",
                  "maximumError": "4kb"
                }
              ],
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
                }
              ],
              "outputHashing": "all"
            },
            "development": {
              "buildOptimizer": false,
              "optimization": false,
              "vendorChunk": true,
              "extractLicenses": false,
              "sourceMap": true,
              "namedChunks": true
            }
          },
          "defaultConfiguration": "production"
        }
      }
    }
  }
}
```

## Environment Configuration

Environment-specific configuration is managed in `src/environments/`:

```typescript
// environment.ts (development)
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  version: '1.0.0-dev',
  enableDebug: true
};

// environment.prod.ts (production)
export const environment = {
  production: true,
  apiUrl: 'https://api.fadaa.app/v1',
  version: '1.0.0',
  enableDebug: false
};
```

### Using Environment Variables

```typescript
import { environment } from '../environments/environment';

@Injectable()
export class ApiService {
  private readonly apiUrl = environment.apiUrl;
  
  constructor(private http: HttpClient) {}
  
  getData() {
    return this.http.get(`${this.apiUrl}/data`);
  }
}
```

## Optimization Techniques

### Lazy Loading

```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: 'dashboard',
    loadChildren: () => import('./dashboard/dashboard.module')
      .then(m => m.DashboardModule)
  },
  // ...
];
```

### Preloading Strategy

```typescript
// app-routing.module.ts
import { PreloadAllModules } from '@angular/router';

@NgModule({
  imports: [
    RouterModule.forRoot(routes, {
      preloadingStrategy: PreloadAllModules
    })
  ],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

### Bundle Analysis

1. Generate stats file:
   ```bash
   ng build --stats-json
   ```

2. Analyze bundle:
   ```bash
   npx webpack-bundle-analyzer dist/fadaa/stats.json
   ```

### Build Optimizer

Enable build optimizer in production:

```json
{
  "configurations": {
    "production": {
      "optimization": true,
      "buildOptimizer": true,
      "aot": true,
      "extractLicenses": true,
      "vendorChunk": false,
      "namedChunks": false
    }
  }
}
```

## Build Troubleshooting

### Common Issues

1. **Memory Issues**
   ```bash
   # Increase Node.js memory limit
   export NODE_OPTIONS="--max-old-space-size=4096"
   ng build --configuration production
   ```

2. **Cache Issues**
   ```bash
   # Clear npm cache
   npm cache clean --force
   
   # Delete node_modules and reinstall
   rm -rf node_modules
   npm install
   ```

3. **Version Mismatches**
   ```bash
   # Check Angular version
   ng version
   
   # Update Angular CLI
   npm install -g @angular/cli@latest
   ```

### Debugging Builds

```bash
# Verbose build output
ng build --verbose

# Generate source maps for debugging
ng build --source-map

# Disable optimizations for debugging
ng build --configuration=development
```

## CI/CD Integration

### GitHub Actions Example

```yaml
name: CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Use Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16.x'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Lint
      run: npm run lint
    
    - name: Unit tests
      run: npm test -- --watch=false --browsers=ChromeHeadless
    
    - name: Build
      run: npm run build:prod
    
    - name: E2E tests
      run: npm run e2e
```

## Docker Build

### Dockerfile

```dockerfile
# Stage 1: Build the application
FROM node:16-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build --configuration production

# Stage 2: Serve the application
FROM nginx:alpine
COPY --from=build /app/dist/fadaa /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Enable gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    gzip_min_length 1000;
    gzip_comp_level 6;
    gzip_proxied any;
    gzip_vary on;
}
```

### Building and Running with Docker

```bash
# Build the Docker image
docker build -t fadaa .

# Run the container
docker run -p 8080:80 fadaa

# Access the app at http://localhost:8080
```

## Performance Budget

Set performance budgets in `angular.json`:

```json
{
  "budgets": [
    {
      "type": "initial",
      "maximumWarning": "500kb",
      "maximumError": "1mb"
    },
    {
      "type": "anyComponentStyle",
      "maximumWarning": "2kb",
      "maximumError": "4kb"
    }
  ]
}
```

### Monitoring Bundle Size

1. Install the webpack bundle analyzer:
   ```bash
   npm install --save-dev webpack-bundle-analyzer
   ```

2. Add a script to package.json:
   ```json
   {
     "scripts": {
       "analyze": "ng build --stats-json && webpack-bundle-analyzer dist/fadaa/stats.json"
     }
   }
   ```

3. Run the analyzer:
   ```bash
   npm run analyze
   ```
