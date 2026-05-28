# Contributing to MVC Electronic

Thank you for your interest in contributing to MVC Electronic! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

## Getting Started

### Prerequisites
- Node.js 18+
- pnpm or npm
- Git
- Basic understanding of Next.js and TypeScript

### Setup Development Environment

1. **Fork the repository**
   ```bash
   # Visit https://github.com/yourusername/MVC-Electronic
   # Click "Fork" button
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/MVC-Electronic.git
   cd MVC-Electronic
   ```

3. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/ORIGINAL-OWNER/MVC-Electronic.git
   ```

4. **Install dependencies**
   ```bash
   pnpm install
   ```

5. **Create environment file**
   ```bash
   cp .env.example .env.local
   # Configure with your local database URL
   ```

6. **Start development server**
   ```bash
   pnpm run dev
   ```

## Development Workflow

### Creating a Feature Branch

```bash
# Update from upstream
git fetch upstream
git rebase upstream/main

# Create feature branch
git checkout -b feature/your-feature-name
# or for bug fixes
git checkout -b fix/bug-name
```

### Branch Naming Conventions

- `feature/description` - New features
- `fix/description` - Bug fixes
- `docs/description` - Documentation updates
- `refactor/description` - Code refactoring
- `test/description` - Tests and test coverage
- `chore/description` - Dependency updates, configuration changes

### Commit Messages

Follow conventional commits format:

```
type(scope): subject

body

footer
```

**Types:**
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that don't affect code meaning (formatting, missing semicolons, etc.)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `perf`: Code change that improves performance
- `test`: Adding missing or correcting existing tests
- `chore`: Changes to build process, dependencies, or tooling

**Examples:**
```
feat(admin): add bulk discount management

fix(cart): resolve quantity update issue

docs(readme): update installation instructions

test(products): add filtering test cases
```

## Coding Standards

### TypeScript

- Use strict mode: `"strict": true` in `tsconfig.json`
- Provide explicit type annotations
- Avoid `any` types
- Use interfaces for object shapes
- Use enums for fixed sets of values

```typescript
// ✅ Good
interface Product {
  id: string;
  name: string;
  price: number;
  categories: string[];
}

// ❌ Avoid
const product: any = {};
```

### React/Next.js

- Use functional components with hooks
- Use TypeScript for component props
- Memoize expensive computations with `useMemo` and `useCallback`
- Keep components focused and single-responsibility

```typescript
// ✅ Good
interface ProductCardProps {
  id: string;
  name: string;
  price: number;
  image: string;
}

export const ProductCard: React.FC<ProductCardProps> = ({
  id,
  name,
  price,
  image,
}) => (
  // Component content
);

// ❌ Avoid
export const ProductCard = (props) => (
  // Component content
);
```

### File Organization

Follow the MVC structure:

```
mvc/
├── models/
│   ├── lib/
│   ├── types/
│   ├── context/
│   └── hooks/
├── views/
│   ├── components/
│   └── pages/
└── controllers/
    ├── api/
    └── actions/
```

### Naming Conventions

- **Files**: Use kebab-case for files and folders
  - `user-profile.tsx`
  - `product-service.ts`
- **Components**: Use PascalCase
  - `UserProfile`
  - `ProductCard`
- **Functions/Variables**: Use camelCase
  - `getUserById`
  - `isProductAvailable`
- **Constants**: Use UPPER_SNAKE_CASE
  - `MAX_PRODUCT_NAME_LENGTH`
  - `DEFAULT_PAGE_SIZE`

### Code Quality

- **Linting**: Run `pnpm run lint` before committing
- **No console logs**: Remove debug logs before committing
- **Comments**: Use meaningful comments for complex logic

```typescript
// ✅ Good - explains why
// Retry API call up to 3 times due to occasional network timeouts
const retryFetch = async (url: string) => {
  // Implementation
};

// ❌ Avoid - explains what is obvious
// Loop through products
for (const product of products) {
  // Implementation
}
```

## Testing

- Write tests for new features
- Ensure existing tests pass: `pnpm run test`
- Test edge cases
- Maintain test coverage above 80%

```typescript
// Example test
describe('Product Filter', () => {
  it('should filter products by category', () => {
    const products = [...];
    const filtered = filterByCategory(products, 'electronics');
    expect(filtered).toHaveLength(3);
  });

  it('should handle empty categories', () => {
    const filtered = filterByCategory([], 'electronics');
    expect(filtered).toEqual([]);
  });
});
```

## Pull Request Process

### Before Submitting

1. **Update from main branch**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Run tests and linting**
   ```bash
   pnpm run lint
   pnpm run test
   pnpm run build
   ```

3. **Test your changes locally**
   - Verify functionality works as expected
   - Test on multiple screen sizes (responsive design)
   - Check console for warnings/errors

### Submitting a Pull Request

1. **Push to your fork**
   ```bash
   git push origin your-feature-branch
   ```

2. **Create Pull Request on GitHub**
   - Use the provided PR template
   - Link related issues: `Fixes #123`
   - Provide clear description of changes
   - Include screenshots/GIFs for UI changes

3. **PR Title Format**
   ```
   [TYPE] Brief description (50 chars max)
   ```
   Examples:
   - `[FEATURE] Add product filtering by price range`
   - `[FIX] Resolve cart total calculation bug`
   - `[DOCS] Update API endpoint documentation`

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Point 1
- Point 2
- Point 3

## Testing
Describe how to test these changes

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests added/updated
- [ ] Tests pass locally
```

## Review Process

- Maintainers will review your PR
- Constructive feedback will be provided
- Be responsive to review comments
- Update your branch based on feedback
- Maintainers will merge when approved

## Documentation

### Updating Documentation

- Keep documentation in sync with code changes
- Use clear, concise language
- Include examples where helpful
- Update relevant files:
  - `README.md` - project overview
  - `MVC-ARCHITECTURE.md` - architecture details
  - Inline code comments - complex logic
  - JSDoc comments - function documentation

### JSDoc Comments

```typescript
/**
 * Retrieves products filtered by category and price range
 * @param categoryId - The category identifier
 * @param minPrice - Minimum price filter
 * @param maxPrice - Maximum price filter
 * @returns Promise resolving to filtered products array
 * @throws Error if database query fails
 */
export async function getFilteredProducts(
  categoryId: string,
  minPrice: number,
  maxPrice: number,
): Promise<Product[]> {
  // Implementation
}
```

## Issues

### Reporting Issues

- **Search first**: Check if issue already exists
- **Be specific**: Include reproduction steps
- **Include context**: OS, browser, Node version
- **Attach logs**: Error messages, screenshots

### Claiming Issues

Comment on the issue to express interest. Maintainers will assign if available.

## Questions?

- Open a discussion in GitHub Discussions
- Check existing documentation
- Review closed issues and PRs

## Recognition

Contributors will be recognized in:
- Project README
- Release notes for contributions
- GitHub contributor graph

---

Thank you for contributing to MVC Electronic! 🎉
