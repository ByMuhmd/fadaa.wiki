This document defines the coding standards and best practices for the FADA' project.

## Table of Contents

1. [General Principles](#general-principles)
2. [TypeScript](#typescript)
3. [Angular](#angular)
4. [HTML](#html)
5. [SCSS/CSS](#scsscss)
6. [File Structure](#file-structure)
7. [Naming Conventions](#naming-conventions)
8. [Testing](#testing)
9. [Documentation](#documentation)
10. [Code Review](#code-review)

## General Principles

- **KISS**: Keep It Simple, Stupid
- **DRY**: Don't Repeat Yourself
- **YAGNI**: You Aren't Gonna Need It
- **SOLID** principles
- Follow the Boy Scout Rule: "Always leave the code better than you found it"

## TypeScript

### Types

- Always use explicit types
- Prefer `interface` over `type` for object shapes
- Use `readonly` for immutable properties
- Use `enum` for fixed sets of constants
- Avoid `any` type

```typescript
// Good
interface User {
  readonly id: string;
  name: string;
  email: string;
}

// Bad
type User = {
  id: string;
  name: string;
  email: string;
}
```

### Variables and Constants

- Use `const` by default
- Use `let` only when reassignment is needed
- Use `UPPER_SNAKE_CASE` for constants
- One variable per declaration

```typescript
// Good
const MAX_RETRIES = 3;
let attemptCount = 0;

// Bad
var MAX_RETRIES = 3, attemptCount = 0;
```

### Functions

- Use named functions
- Keep functions small and focused
- Maximum 3 parameters
- Use default parameters instead of `||`
- Use object destructuring for multiple parameters

```typescript
// Good
function formatName({ firstName, lastName, middleName = '' }: User): string {
  return `${lastName}, ${firstName} ${middleName}`.trim();
}

// Bad
function formatName(firstName, lastName, middleName) {
  middleName = middleName || '';
  return lastName + ', ' + firstName + ' ' + middleName;
}
```

### Error Handling

- Use custom error classes
- Don't catch errors unless you can handle them
- Always log unexpected errors
- Use `try/catch` for async/await

```typescript
// Good
try {
  const result = await someAsyncOperation();
  return result;
} catch (error) {
  logger.error('Failed to perform operation', error);
  throw new CustomError('Operation failed', { cause: error });
}
```

## Angular

### Components

- Use the `OnPush` change detection strategy
- Keep components small and focused
- Use `async` pipe for observables
- Unsubscribe from observables
- Use `trackBy` with `*ngFor`

```typescript
// Good
@Component({
  selector: 'app-user-list',
  template: `
    <ul>
      <li *ngFor="let user of users$ | async; trackBy: trackByUserId">
        {{ user.name }}
      </li>
    </ul>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserListComponent {
  users$ = this.userService.getUsers();
  
  constructor(private userService: UserService) {}
  
  trackByUserId(index: number, user: User): string {
    return user.id;
  }
}
```

### Services

- Use `providedIn: 'root'` for singleton services
- Keep services focused and single-responsibility
- Use `@Injectable()` decorator
- Handle errors in services, not components

```typescript
@Injectable({
  providedIn: 'root'
})
export class UserService {
  private readonly apiUrl = '/api/users';
  
  constructor(private http: HttpClient) {}
  
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl).pipe(
      catchError(error => {
        console.error('Failed to fetch users', error);
        return throwError(() => new Error('Failed to fetch users'));
      })
    );
  }
}
```

## HTML

### General

- Use semantic HTML5 elements
- Use kebab-case for attributes
- Use double quotes for attributes
- Keep line length under 100 characters
- Indent with 2 spaces

### Accessibility

- Use proper ARIA attributes
- Ensure keyboard navigation works
- Add alt text to images
- Use semantic elements
- Test with screen readers

```html
<!-- Good -->
<button type="button" (click)="save()" [disabled]="isSaving" aria-label="Save changes">
  <span aria-hidden="true">💾</span> Save
</button>

<!-- Bad -->
<div onclick="save()" [ngClass]="{'disabled': isSaving}">
  <span>💾</span> Save
</div>
```

## SCSS/CSS

### Organization

- Follow BEM methodology
- Use variables for colors, spacing, and typography
- Keep nesting to a maximum of 3 levels
- Use mobile-first approach
- Group related styles

```scss
// Variables
$primary-color: #007bff;
$spacing-unit: 1rem;

// Component styles
.user-card {
  padding: $spacing-unit;
  
  &__header {
    display: flex;
    align-items: center;
    margin-bottom: $spacing-unit;
  }
  
  &--featured {
    border: 2px solid $primary-color;
  }
  
  @media (min-width: 768px) {
    display: grid;
    grid-template-columns: 1fr 2fr;
  }
}
```

## File Structure

### Feature Modules

```
feature/
├── feature.module.ts
├── components/
│   └── feature-component/
│       ├── feature-component.component.ts
│       ├── feature-component.component.html
│       └── feature-component.component.scss
├── services/
│   └── feature.service.ts
└── models/
    └── feature.interface.ts
```

### Shared Module

```
shared/
├── shared.module.ts
├── components/
│   └── button/
│       ├── button.component.ts
│       ├── button.component.html
│       └── button.component.scss
├── directives/
│   └── tooltip.directive.ts
└── pipes/
    └── truncate.pipe.ts
```

## Naming Conventions

### Files

- Use kebab-case for file names
- Suffix with type (e.g., `.component.ts`, `.service.ts`)
- Match file name to the main class name

### Classes and Interfaces

- Use PascalCase
- Suffix interfaces with 'Interface' if needed
- Use descriptive names

### Variables and Functions

- Use camelCase
- Be descriptive
- Prefix booleans with is/has/should

## Testing

### Unit Tests

- Test one thing per spec
- Follow Arrange-Act-Assert pattern
- Use descriptive test names
- Test edge cases
- Keep tests independent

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
    const mockUsers: User[] = [{ id: '1', name: 'Test User' }];
    
    service.getUsers().subscribe(users => {
      expect(users).toEqual(mockUsers);
    });
    
    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers);
  });
});
```

### E2E Tests

- Test critical user journeys
- Use page object pattern
- Keep tests independent
- Run in headless mode in CI

## Documentation

### JSDoc for Functions

```typescript
/**
 * Calculates the total price including tax
 * @param price - The base price
 * @param quantity - Number of items
 * @param taxRate - Tax rate as a decimal (e.g., 0.2 for 20%)
 * @returns The total price including tax
 * @throws {InvalidPriceError} If price is negative
 */
function calculateTotal(price: number, quantity: number, taxRate: number): number {
  if (price < 0) {
    throw new InvalidPriceError('Price cannot be negative');
  }
  
  const subtotal = price * quantity;
  return subtotal + (subtotal * taxRate);
}
```

### Component Documentation

```typescript
/**
 * Displays a user profile card with basic information
 * @example
 * <app-user-profile [user]="currentUser" (select)="onUserSelect($event)"></app-user-profile>
 */
@Component({
  selector: 'app-user-profile',
  templateUrl: './user-profile.component.html',
  styleUrls: ['./user-profile.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserProfileComponent {
  /** The user to display */
  @Input() user: User;
  
  /** Emits when the user is selected */
  @Output() select = new EventEmitter<User>();
  
  /** Handles the click event */
  onSelect(): void {
    this.select.emit(this.user);
  }
}
```

## Code Review

### What to Look For

- Code quality and readability
- Adherence to coding standards
- Test coverage
- Performance implications
- Security considerations
- Error handling
- Documentation

### Review Process

1. Create a PR with a clear description
2. Request review from at least one team member
3. Address all review comments
4. Update documentation if needed
5. Ensure all tests pass
6. Get approval before merging

### PR Template

```markdown
## Description

[Description of changes]

## Related Issues

- Fixes #123
- Related to #456

## Checklist

- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Code follows coding standards
- [ ] No new linting errors
- [ ] No console errors in development
- [ ] All existing tests pass

## Screenshots (if applicable)

[Add screenshots if relevant]
```
