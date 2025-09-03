This guide covers the testing strategy and practices for the FADA' project.

## Testing Stack

- **Unit Testing**: Jasmine + Karma
- **E2E Testing**: Protractor
- **Test Coverage**: Istanbul/nyc
- **Mocking**: Jasmine spies, Angular TestBed

## Running Tests

### Unit Tests

```bash
# Run all unit tests
ng test

# Run tests in watch mode
ng test --watch=true

# Run a specific test suite
ng test --include=**/example.service.spec.ts
```

### E2E Tests

```bash
# Run e2e tests
ng e2e

# Run e2e tests in headless mode
ng e2e --headless
```

### Coverage Report

```bash
# Generate coverage report
ng test --no-watch --code-coverage

# View coverage report
open coverage/fadaa/index.html
```

## Writing Tests

### Unit Tests

#### Test File Naming
- Place test files next to the component/service they test
- Use `.spec.ts` suffix (e.g., `user.service.spec.ts`)

#### Test Structure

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
    httpMock.verify(); // Verify no unmatched requests
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  describe('getUser', () => {
    it('should return user data', () => {
      const mockUser = { id: 1, name: 'Test User' };
      
      service.getUser(1).subscribe(user => {
        expect(user).toEqual(mockUser);
      });

      const req = httpMock.expectOne('api/users/1');
      expect(req.request.method).toBe('GET');
      req.flush(mockUser);
    });
  });
});
```

### Component Tests

```typescript
describe('UserProfileComponent', () => {
  let component: UserProfileComponent;
  let fixture: ComponentFixture<UserProfileComponent>;
  let userService: jasmine.SpyObj<UserService>;

  beforeEach(async () => {
    const userServiceSpy = jasmine.createSpyObj('UserService', ['getUser']);
    
    await TestBed.configureTestingModule({
      declarations: [ UserProfileComponent ],
      providers: [
        { provide: UserService, useValue: userServiceSpy }
      ]
    })
    .compileComponents();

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
    const user = { name: 'Test User' };
    userService.getUser.and.returnValue(of(user));
    
    component.ngOnInit();
    fixture.detectChanges();
    
    const el = fixture.nativeElement.querySelector('.user-name');
    expect(el.textContent).toContain('Test User');
  });
});
```

## E2E Testing

### Writing E2E Tests

```typescript
describe('User Profile', () => {
  beforeEach(() => {
    browser.get('/user/1');
  });

  it('should display user details', () => {
    const name = element(by.css('.user-name'));
    expect(name.getText()).toEqual('John Doe');
  });

  it('should update user details', () => {
    const nameInput = element(by.css('input[name="name"]'));
    nameInput.clear();
    nameInput.sendKeys('Jane Doe');
    
    const saveButton = element(by.buttonText('Save'));
    saveButton.click();
    
    const successMessage = element(by.css('.alert-success'));
    expect(successMessage.isDisplayed()).toBe(true);
  });
});
```

## Testing Best Practices

1. **Unit Tests**
   - Test one thing per spec
   - Keep tests independent and isolated
   - Use meaningful test descriptions
   - Mock external dependencies
   - Test both success and error cases

2. **Component Tests**
   - Test component initialization
   - Test template bindings
   - Test user interactions
   - Test lifecycle hooks
   - Test input/output bindings

3. **E2E Tests**
   - Test critical user journeys
   - Keep tests independent
   - Use page objects for maintainability
   - Run in headless mode in CI

## Continuous Integration

Add the following to your CI configuration:

```yaml
# .github/workflows/ci.yml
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
```

## Debugging Tests

### Debugging Unit Tests

1. Use `debugger` statements in your test or code
2. Run tests in Chrome with:
   ```bash
   ng test --browsers=Chrome
   ```
3. Open Chrome DevTools and refresh the test page

### Debugging E2E Tests

1. Add `browser.pause()` in your test
2. Run tests with debug port:
   ```bash
   node --inspect-brk ./node_modules/.bin/protractor protractor.conf.js
   ```
3. Open Chrome and navigate to `chrome://inspect`