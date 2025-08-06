# Ilmversity Errors Module

A React module providing error pages (404, 500) for the Ilmversity portal.

## Structure

```
errors-module/
├── index.ts              # Main exports
├── package.json          # Module configuration
├── README.md            # This file
├── ErrorsPage.tsx       # Main routing component
├── ErrorsLayout.tsx     # Layout wrapper
└── components/
    ├── Error404.tsx     # 404 error page
    └── Error500.tsx     # 500 error page
```

## Usage

### Import in main application:
```typescript
import {ErrorsPage} from 'app/modules/errors'
```

### Available exports:
- `ErrorsPage` - Main routing component for error pages
- `ErrorsLayout` - Layout wrapper for error pages
- `Error404` - 404 error page component
- `Error500` - 500 error page component

## Dependencies

This module depends on:
- React 19.1.0+
- React Router 7.6.0+
- _metronic helpers (for toAbsoluteUrl)
- _metronic partials (for useThemeMode)

## Development

This module is designed to be used as a Git submodule in the main Ilmversity portal project.

## License

MIT 