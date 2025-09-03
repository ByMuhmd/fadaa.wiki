## Prerequisites
- All requirements from [Installation Guide](Installation-Guide)
- A code editor (VS Code or WebStorm recommended)
- Git for version control

## Recommended VS Code Extensions
- **Angular Language Service** - Enhanced Angular templates editing
- **ESLint** - JavaScript/TypeScript linting
- **Prettier** - Code formatter
- **GitLens** - Git supercharged
- **Angular Console** - UI for the Angular CLI
- **SCSS IntelliSense** - Enhanced SCSS support
- **Auto Close Tag** - Automatically close HTML/XML tags
- **Auto Rename Tag** - Automatically rename paired HTML/XML tags
- **Path Intellisense** - File path autocompletion

## Project Structure

```
src/
├── app/
│   ├── about/          # About page components
│   ├── home/           # Homepage components
│   ├── tracks/         # Learning tracks components
│   ├── tracks-pages/   # Individual track pages
│   ├── services/       # Application services
│   ├── navbar/         # Navigation components
│   ├── newsletter/     # Newsletter subscription
│   └── not-found/      # 404 page
├── assets/             # Static assets
└── styles/             # Global styles
```

## Development Workflow

1. **Branching Strategy**
   - `main` - Production-ready code (protected)
   - `develop` - Integration branch for features (default branch)
   - `feature/*` - New features
   - `bugfix/*` - Bug fixes
   - `hotfix/*` - Critical production fixes
   - `docs/*` - Documentation updates

2. **Commit Message Format**
   Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
   ```
   <type>(<scope>): <short summary>
   <BLANK LINE>
   <body>
   <BLANK LINE>
   <footer>
   ```
   
   **Types**:
   - `feat`: New feature
   - `fix`: Bug fix
   - `docs`: Documentation changes
   - `style`: Code style changes (formatting, etc.)
   - `refactor`: Code changes that neither fix bugs nor add features
   - `perf`: Performance improvements
   - `test`: Adding or modifying tests
   - `chore`: Changes to build process or auxiliary tools

3. **Development Commands**
   ```bash
   # Start development server with live reload
   ng serve
   
   # Build for production
   ng build --configuration production
   
   # Run unit tests
   ng test
   
   # Run end-to-end tests
   ng e2e
   
   # Run linter
   ng lint
   
   # Format code
   npm run format
   ```

## Code Style Guidelines

### TypeScript/JavaScript
- Use TypeScript strict mode
- Follow [Angular Style Guide](https://angular.io/guide/styleguide)
- Use `PascalCase` for class names
- Use `camelCase` for variables and functions
- Use `UPPER_CASE` for constants
- Use meaningful and descriptive names
- Keep functions small and focused

### HTML Templates
- Use kebab-case for component selectors
- Use one-way data binding when possible
- Avoid complex expressions in templates
- Use the `async` pipe for observables
- Keep templates simple and readable

### SCSS/CSS
- Follow BEM (Block Element Modifier) methodology
- Use meaningful class names
- Keep selectors shallow (avoid nesting > 3 levels)
- Use variables for colors, spacing, and typography
- Mobile-first responsive design approach

## Testing

### Unit Tests
- Write tests for all services and components
- Use `describe` blocks to group related tests
- Use `it` for individual test cases
- Follow the "Arrange-Act-Assert" pattern
- Keep tests isolated and independent

### E2E Tests
- Test critical user journeys
- Use page object pattern
- Keep tests focused and fast
- Run in headless mode in CI

## Performance Best Practices
- Lazy load feature modules
- Use OnPush change detection strategy
- Unsubscribe from observables
- Use trackBy with *ngFor
- Optimize bundle size
- Implement proper caching strategies

## Code Review Process
1. Create a feature branch from `develop`
2. Make your changes with atomic commits
3. Push your branch and create a pull request
4. Request review from at least one team member
5. Address all review comments
6. Ensure all tests pass
7. Squash and merge when approved
