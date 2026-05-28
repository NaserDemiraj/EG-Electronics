# MVC Architecture Structure

This project has been restructured to follow the Model-View-Controller (MVC) pattern:

## Structure

```
mvc/
├── models/                  # Data layer and business logic
│   ├── lib/                # Database connections, utilities
│   ├── types/              # TypeScript type definitions
│   ├── context/            # React context for state management
│   └── hooks/              # Custom React hooks
├── views/                   # Presentation layer
│   ├── components/         # Reusable UI components
│   └── pages/              # Application pages and layouts
└── controllers/             # Business logic and API handlers
    ├── api/                # Next.js API routes
    └── actions/            # Server actions and data fetching

app/ -> mvc/views/pages/     # Next.js routing (symlinked)
components/ -> mvc/views/components/  # UI components (symlinked)
```

## MVC Layers

### Models (`/mvc/models/`)
- **Data Management**: Database operations, data validation
- **State Management**: React contexts for global state
- **Types**: TypeScript definitions for data structures
- **Hooks**: Custom React hooks for data fetching and state management

### Views (`/mvc/views/`)
- **Components**: Reusable UI components
- **Pages**: Application pages and layouts
- **Presentation Logic**: UI state, form handling, display logic

### Controllers (`/mvc/controllers/`)
- **API Routes**: REST API endpoints
- **Actions**: Server-side business logic
- **Request Handling**: Input validation, response formatting

## Import Path Mappings

The `tsconfig.json` has been updated with path mappings:
- `@/models/*` → `./mvc/models/*`
- `@/views/*` → `./mvc/views/*`
- `@/controllers/*` → `./mvc/controllers/*`
- `@/components/*` → `./mvc/views/components/*`
- `@/lib/*` → `./mvc/models/lib/*`
- `@/types/*` → `./mvc/models/types/*`
- `@/context/*` → `./mvc/models/context/*`
- `@/hooks/*` → `./mvc/models/hooks/*`

## Benefits

1. **Separation of Concerns**: Clear distinction between data, presentation, and business logic
2. **Maintainability**: Easier to locate and modify specific functionality
3. **Testability**: Each layer can be tested independently
4. **Scalability**: Clean architecture supports growth
5. **Team Development**: Different developers can work on different layers

## Next.js Integration

The Next.js `app` directory structure is preserved through symbolic links, ensuring:
- File-based routing continues to work
- Hot reloading functions normally
- Build process remains unchanged
- All existing functionality is preserved