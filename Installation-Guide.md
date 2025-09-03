## Prerequisites
- Node.js (v16 or higher)
- npm (comes with Node.js) or yarn
- Angular CLI (v16 or higher)
- Git for version control
- A code editor (recommended: WebStorm or VS Code)

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/unshreif/fadaa.git
   cd fadaa
   ```

2. **Install frontend dependencies**
   ```bash
   # Navigate to the app directory
   cd src/app
   
   # Install dependencies
   npm install
   
   # Install Angular CLI globally if not already installed
   npm install -g @angular/cli@20.2.1
   ```

3. **Install backend dependencies** (if applicable)
   ```bash
   # Navigate back to project root
   cd ../../
   npm install
   ```

4. **Start the development server**
   ```bash
   # Start frontend development server
   ng serve
   
   # In a new terminal, start backend server (if applicable)
   # npm run start:dev
   ```

5. **Access the application**
   Open your browser and navigate to: `http://localhost:4200`

## Development Scripts

- `ng serve` - Start development server
- `ng build` - Build the project
- `ng test` - Run unit tests
- `ng e2e` - Run end-to-end tests
- `ng lint` - Run linting

## Common Issues

### Dependency Issues
If you encounter dependency issues:
```bash
# Remove node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Clear npm cache
npm cache clean --force

# Reinstall dependencies
npm install
```

### Version Mismatches
Ensure your local environment matches the required versions:
- Node.js: v16+
- Angular CLI: v20.2.1
- npm: v8+

### Port Conflicts
If port 4200 is already in use:
```bash
# Find and kill the process
lsof -i :4200
kill -9 <PID>
```

Or use a different port:
```bash
ng serve --port 4201
```
