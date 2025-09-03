This document describes all environment variables used in the FADA' application and how to configure them.

## Table of Contents

1. [Overview](#overview)
2. [Development Setup](#development-setup)
3. [Production Setup](#production-setup)
4. [Required Variables](#required-variables)
5. [Optional Variables](#optional-variables)
6. [Third-Party Integrations](#third-party-integrations)
7. [Security Best Practices](#security-best-practices)
8. [Troubleshooting](#troubleshooting)
9. [Deployment](#deployment)
10. [Example Files](#example-files)

## Overview

Environment variables are used to configure the application for different environments (development, staging, production) without changing code. They are loaded from `.env` files or set directly in the environment.

## Development Setup

1. Create a `.env` file in the project root:
   ```bash
   cp .env.example .env
   ```

2. Update the values in `.env` as needed

3. The application will automatically load these variables during development

## Production Setup

### Option 1: Environment Variables
Set the variables in your hosting environment:

- **Netlify**: Site settings > Build & deploy > Environment
- **Vercel**: Project settings > Environment Variables
- **Heroku**: Settings > Config Vars
- **Docker**: Use `-e` flag or `--env-file`

### Option 2: .env File
For self-hosted deployments, create a `.env` file in the deployment directory.

## Required Variables

### Application

| Variable | Description | Example |
|----------|-------------|---------|
| `NODE_ENV` | Application environment | `production` |
| `PORT` | Port to run the server | `3000` |
| `API_URL` | Base URL for API requests | `https://api.fadaa.app/v1` |
| `APP_URL` | Base URL for the application | `https://fadaa.app` |

### Authentication

| Variable | Description | Example |
|----------|-------------|---------|
| `JWT_SECRET` | Secret for JWT token signing | `your-secret-key-here` |
| `JWT_EXPIRES_IN` | JWT expiration time | `7d` |
| `COOKIE_SECRET` | Secret for signing cookies | `your-cookie-secret` |

## Optional Variables

### Application

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | `info` | Logging level (error, warn, info, debug) |
| `ENABLE_ANALYTICS` | `false` | Enable analytics tracking |
| `MAINTENANCE_MODE` | `false` | Enable maintenance mode |
| `CACHE_TTL` | `3600` | Cache TTL in seconds |

### Email

| Variable | Description | Example |
|----------|-------------|---------|
| `SMTP_HOST` | SMTP server host | `smtp.example.com` |
| `SMTP_PORT` | SMTP server port | `587` |
| `SMTP_USER` | SMTP username | `user@example.com` |
| `SMTP_PASS` | SMTP password | `your-password` |
| `EMAIL_FROM` | Sender email | `noreply@fadaa.app` |

## Third-Party Integrations

### Google

| Variable | Description | Example |
|----------|-------------|---------|
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | `your-client-id.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret | `your-client-secret` |
| `GOOGLE_ANALYTICS_ID` | Google Analytics ID | `UA-XXXXX-Y` |

### Sentry

| Variable | Description | Example |
|----------|-------------|---------|
| `SENTRY_DSN` | Sentry DSN | `https://key@sentry.io/project` |
| `SENTRY_ENVIRONMENT` | Environment name | `production` |

### AWS

| Variable | Description | Example |
|----------|-------------|---------|
| `AWS_ACCESS_KEY_ID` | AWS access key | `AKIAXXXXXXXXXXXXXXXX` |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key | `your-secret-key` |
| `AWS_REGION` | AWS region | `us-east-1` |
| `AWS_S3_BUCKET` | S3 bucket name | `fadaa-assets` |

## Security Best Practices

1. **Never commit sensitive data**
   - Add `.env` to `.gitignore`
   - Use `.env.example` for documentation

2. **Use strong secrets**
   - Generate strong random strings for secrets
   - Use a password manager to store them

3. **Limit access**
   - Only share credentials with team members who need them
   - Rotate credentials regularly

4. **Environment separation**
   - Use different credentials for development and production
   - Never use production credentials in development

## Troubleshooting

### Common Issues

1. **Variables not loading**
   - Check file permissions
   - Verify file is in the correct directory
   - Restart the development server

2. **Incorrect values**
   - Check for typos in variable names
   - Verify the value format (e.g., no quotes around strings)
   - Check for hidden characters

3. **Missing variables**
   - Check if the variable is defined in `.env`
   - Verify the variable is exported in the environment
   - Restart the terminal/shell

### Debugging

```bash
# Print all environment variables
printenv

# Check if a variable is set
echo $VARIABLE_NAME

# Check if .env is being loaded
DEBUG=dotenv node -r dotenv/config your_script.js
```

## Deployment

### Netlify

1. Go to Site settings > Build & deploy > Environment
2. Add each variable with its value
3. Redeploy the site

### Vercel

1. Go to Project settings > Environment Variables
2. Add each variable with its value
3. Select the appropriate environments
4. Redeploy the site

### Docker

```bash
# Using -e flag
docker run -e VARIABLE_NAME=value fadaa

# Using --env-file
docker run --env-file .env fadaa
```

### Kubernetes

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: fadaa-secrets
type: Opaque
data:
  JWT_SECRET: $(echo -n "your-secret" | base64)
  API_KEY: $(echo -n "your-api-key" | base64)
```

## Example Files

### .env.example

```ini
# Application
NODE_ENV=development
PORT=3000
API_URL=http://localhost:3000/api
APP_URL=http://localhost:4200

# Authentication
JWT_SECRET=your-jwt-secret
JWT_EXPIRES_IN=7d
COOKIE_SECRET=your-cookie-secret

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/fadaa

# Email
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=user@example.com
SMTP_PASS=your-password
EMAIL_FROM=noreply@fadaa.app

# Google
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret

# Sentry
SENTRY_DSN=your-sentry-dsn
SENTRY_ENVIRONMENT=development
```

### .gitignore

```
# Environment variables
.env
*.env.*
!.env.example

# Dependencies
node_modules/

# Build output
dist/
```

## Advanced Configuration

### Environment-Specific Files

Create separate files for different environments:
- `.env.development`
- `.env.staging`
- `.env.production`

Load them based on `NODE_ENV`:

```javascript
// In your configuration
require('dotenv').config({ 
  path: `.env.${process.env.NODE_ENV || 'development'}`
});
```

### Type Safety

Create a type definition file:

```typescript
// src/types/env.d.ts
namespace NodeJS {
  interface ProcessEnv {
    NODE_ENV: 'development' | 'production' | 'test';
    PORT: string;
    API_URL: string;
    JWT_SECRET: string;
    // Add other variables here
  }
}
```

### Validation

Use a validation library like `envalid`:

```typescript
import { cleanEnv, str, num } from 'envalid';

const env = cleanEnv(process.env, {
  NODE_ENV: str({ choices: ['development', 'test', 'production'] }),
  PORT: num({ default: 3000 }),
  JWT_SECRET: str(),
  API_URL: str(),
});

export default env;
```
