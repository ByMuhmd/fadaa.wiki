This document outlines the testing strategy and best practices for the FADA' project.

## Table of Contents

1. [Testing Pyramid](#testing-pyramid)
2. [Unit Testing](#unit-testing)
3. [Component Testing](#component-testing)
4. [Integration Testing](#integration-testing)
5. [E2E Testing](#e2e-testing)
6. [Test Coverage](#test-coverage)
7. [Testing Tools](#testing-tools)
8. [Best Practices](#best-practices)
9. [Test Data Management](#test-data-management)
10. [CI/CD Integration](#ci-cd-integration)

## Testing Pyramid

```
       /\
      /  \    E2E Tests (10%)
     /____\   
    /      \  Integration Tests (20%)
   /________\ 
  /          \ Unit Tests (70%)
 /____________\
```

## Unit Testing

### What to Test
- Services
- Pipes
- Directives
- Utility functions
- Pure functions

### Tools
- Jasmine
- Karma
- Angular Testing Utilities

### Example

```typescript
describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });
    
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should retrieve users', () => {
    const mockUsers = [{ id: '1', name: 'Test User' }];
    
    service.getUsers().subscribe(users => {
      expect(users).toEqual(mockUsers);
    });
    
    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers);
  });
});
```

## Component Testing

### What to Test
- Component initialization
- Template bindings
- User interactions
- Input/Output bindings
- Conditional rendering

### Tools
- Angular Testing Utilities
- TestBed
- Component Fixtures

### Example

```typescript
describe('UserProfileComponent', () => {
  let component: UserProfileComponent;
  let fixture: ComponentFixture<UserProfileComponent>;
  let userService: jasmine.SpyObj<UserService>;

  beforeEach(async () => {
    const userServiceSpy = jasmine.createSpyObj('UserService', ['getUser']);
    
    await TestBed.configureTestingModule({
      declarations: [UserProfileComponent],
      providers: [
        { provide: UserService, useValue: userServiceSpy }
      ]
    }).compileComponents();

    userService = TestBed.inject(UserService) as jasmine.SpyObj<UserService>;
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(UserProfileComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should display user name', () => {
    const user = { id: '1', name: 'Test User' };
    component.user = user;
    fixture.detectChanges();
    
    const el = fixture.nativeElement.querySelector('.user-name');
    expect(el.textContent).toContain('Test User');
  });
});
```

## Integration Testing

### What to Test
- Component interactions
- Service integration
- Module functionality
- Route guards
- Interceptors

### Example

```typescript
describe('UserModule Integration', () => {
  let fixture: ComponentFixture<UserListComponent>;
  let component: UserListComponent;
  let userService: UserService;
  let httpMock: HttpTestingController;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [
        HttpClientTestingModule,
        UserModule
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(UserListComponent);
    component = fixture.componentInstance;
    userService = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should load and display users', () => {
    const mockUsers = [
      { id: '1', name: 'User 1' },
      { id: '2', name: 'User 2' }
    ];
    
    fixture.detectChanges();
    
    const req = httpMock.expectOne('/api/users');
    req.flush(mockUsers);
    
    fixture.detectChanges();
    
    const items = fixture.nativeElement.querySelectorAll('li');
    expect(items.length).toBe(2);
    expect(items[0].textContent).toContain('User 1');
    expect(items[1].textContent).toContain('User 2');
  });
});
```

## E2E Testing

### What to Test
- Critical user journeys
- Happy paths
- Error scenarios
- Cross-browser compatibility
- Performance benchmarks

### Tools
- Protractor
- Cypress (alternative)
- TestCafe (alternative)

### Example (Protractor)

```typescript
describe('User Management', () => {
  const email = 'test@example.com';
  const password = 'password123';

  beforeAll(() => {
    browser.get('/login');
  });

  it('should login successfully', () => {
    element(by.css('input[type="email"]')).sendKeys(email);
    element(by.css('input[type="password"]')).sendKeys(password);
    element(by.buttonText('Login')).click();
    
    expect(browser.getCurrentUrl()).toContain('/dashboard');
  });

  it('should display user profile', () => {
    element(by.css('.user-menu')).click();
    element(by.linkText('Profile')).click();
    
    expect(element(by.css('h1')).getText()).toEqual('User Profile');
  });
});
```

## Test Coverage

### Goals
- Minimum 80% code coverage
- 100% coverage for critical paths
- Regular coverage reports

### Generating Reports

```bash
# Generate coverage report
ng test --no-watch --code-coverage

# View coverage report
open coverage/fadaa/index.html
```

### Coverage Thresholds

```json
{
  "coverageThreshold": {
    "global": {
      "statements": 80,
      "branches": 75,
      "functions": 85,
      "lines": 80
    }
  }
}
```

## Testing Tools

### Core Tools
- **Jasmine**: Test framework
- **Karma**: Test runner
- **Protractor**: E2E testing
- **Jest**: Alternative test runner
- **Cypress**: Alternative E2E testing

### Utilities
- **jasmine-marbles**: Testing RxJS
- **ng-mocks**: Mocking Angular
- **@testing-library/angular**: Better component testing
- **Husky**: Git hooks
- **Lint-staged**: Run tests on staged files

## Best Practices

### Writing Tests
- One assertion per test
- Test behavior, not implementation
- Use descriptive test names
- Follow Arrange-Act-Assert pattern
- Keep tests independent
- Mock external dependencies
- Test edge cases

### Test Structure
```typescript
describe('Component/Service Name', () => {
  // Setup
  beforeEach(() => {
    // Arrange
  });

  afterEach(() => {
    // Cleanup
  });

  describe('Method/Behavior', () => {
    it('should do something', () => {
      // Act
      // Assert
    });
  });
});
```

### Performance
- Keep tests fast
- Use fakeAsync when appropriate
- Avoid unnecessary DOM manipulation
- Run tests in parallel when possible

## Test Data Management

### Factories
```typescript
export function createTestUser(overrides: Partial<User> = {}): User {
  return {
    id: '1',
    name: 'Test User',
    email: 'test@example.com',
    ...overrides
  };
}
```

### Mocks
```typescript
const mockUserService = {
  getUsers: jasmine.createSpy('getUsers').and.returnValue(of([])),
  getUser: jasmine.createSpy('getUser').and.returnValue(of({ id: '1', name: 'Test User' }))
};
```

### Fixtures
```typescript
const TEST_USERS = [
  { id: '1', name: 'User 1' },
  { id: '2', name: 'User 2' }
];
```

## CI/CD Integration

### GitHub Actions
```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Use Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16.x'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run lint
      run: npm run lint
    
    - name: Run unit tests
      run: npm test -- --watch=false --browsers=ChromeHeadless
    
    - name: Run e2e tests
      run: npm run e2e -- --headless
    
    - name: Upload coverage
      uses: codecov/codecov-action@v2
      with:
        token: ${{ secrets.CODECOV_TOKEN }}
        file: ./coverage/coverage-final.json
```

### Test Commands
```json
{
  "scripts": {
    "test": "ng test",
    "test:ci": "ng test --watch=false --browsers=ChromeHeadless",
    "test:coverage": "ng test --code-coverage",
    "e2e": "ng e2e",
    "e2e:ci": "ng e2e --headless",
    "lint": "ng lint"
  }
}
```

## Debugging Tests

### Unit Tests
```bash
# Run tests in Chrome
ng test --browsers=Chrome

# Run with source maps
ng test --source-map=true

# Run a specific test
fdescribe('My Test Suite', () => { ... });
fit('should do something', () => { ... });
```

### E2E Tests
```bash
# Run in debug mode
node --inspect-brk ./node_modules/.bin/protractor protractor.conf.js

# Run specific suite
describe.only('Critical Feature', () => { ... });

# Pause test execution
browser.pause();
```

## Performance Testing

### Lighthouse CI
```yaml
- name: Run Lighthouse CI
  run: |
    npm install -g @lhci/cli@0.7.x
    lhci autorun --upload.target=temporary-public-storage
```

### Web Vitals
```typescript
// In your application code
import { getCLS, getFID, getLCP } from 'web-vitals';

function sendToAnalytics(metric) {
  // Send to your analytics
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getLCP(sendToAnalytics);
```

## Accessibility Testing

### Tools
- axe-core
- pa11y
- Lighthouse

### Example Test
```typescript
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

it('should have no accessibility violations', async () => {
  const { container } = render(<MyComponent />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

## Security Testing

### OWASP ZAP
```bash
docker run -v $(pwd):/zap/wrk/:rw \
  -t owasp/zap2docker-stable zap-baseline.py \
  -t http://localhost:4200 \
  -r testreport.html
```

### Security Headers
```typescript
// server.js
const helmet = require('helmet');
app.use(helmet());
```

## Load Testing

### Artillery
```yaml
config:
  target: "https://api.example.com"
  phases:
    - duration: 60
      arrivalRate: 20
scenarios:
  - name: "Load test"
    flow:
      - get:
          url: "/api/users"
```

## Visual Regression Testing

### Tools
- Percy
- Applitools
- Happo

### Example (Percy)
```typescript
import { percyScreenshot } from '@percy/protractor';

describe('Homepage', () => {
  it('should look good', async () => {
    await browser.get('/');
    await percyScreenshot('Homepage');
  });
});
```

## Testing Checklist

### Before Committing
- [ ] All tests pass
- [ ] New code is covered by tests
- [ ] Test names are descriptive
- [ ] No commented-out tests
- [ ] No console errors in test output
- [ ] No flaky tests

### Before PR
- [ ] All CI checks pass
- [ ] Test coverage meets requirements
- [ ] New tests for new features
- [ ] Updated tests for bug fixes
- [ ] Documentation updated
- [ ] Performance impact considered
