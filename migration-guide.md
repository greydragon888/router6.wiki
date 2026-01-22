# Migration Guide: router5 to router6

## Overview

This guide helps you migrate from router5 to router6. While router6 maintains API compatibility for most common use cases, there are breaking changes that require attention.

## Quick Start

### 1. Update Package Names

```bash
# Remove old packages
npm uninstall router5 react-router5 router5-plugin-browser router5-plugin-logger router5-plugin-persistent-params

# Install new packages
npm install router6 router6-react router6-plugin-browser router6-plugin-logger router6-plugin-persistent-params
```

### 2. Update Imports

All packages now use **named exports** instead of default exports:

```typescript
// ❌ Old (router5)
import createRouter from "router5";
import browserPlugin from "router5-plugin-browser";
import useRoute from "react-router5";

// ✅ New (router6)
import { createRouter } from "router6";
import { browserPluginFactory } from "router6-plugin-browser";
import { useRoute } from "router6-react";
```

### 3. Update Null Checks

`null` is replaced with `undefined` throughout the API:

```typescript
// ❌ Old
if (previousRoute !== null) { ... }
if (state === null) { ... }

// ✅ New
if (previousRoute !== undefined) { ... }
if (state === undefined) { ... }
// Or simply use truthiness
if (previousRoute) { ... }
if (state) { ... }
```

## Package-by-Package Migration

### Core Router (router6)

#### Import Changes

```typescript
// ❌ Old
import createRouter from "router5";

// ✅ New
import { createRouter } from "router6";
```

#### API Changes

| Method               | Change                       | Migration                 |
| -------------------- | ---------------------------- | ------------------------- |
| `getState()`         | Returns `State \| undefined` | Add undefined checks      |
| `getPreviousState()` | Returns `State \| undefined` | Replace null checks       |
| `subscribe()`        | Only function callbacks      | Remove object observers   |
| `addRoute()`         | Returns `void`               | Remove return value usage |

#### Observer Pattern Removed

```typescript
// ❌ Old - Object observer (no longer supported)
router.subscribe({
  next: (state) => { ... },
  error: (err) => { ... }
});

// ✅ New - Function callback only
router.subscribe((state) => { ... });

// For RxJS-style observers, use Symbol.observable
import { from } from "rxjs";
from(router).subscribe({
  next: (state) => { ... },
  error: (err) => { ... }
});
```

---

### React Bindings (router6-react)

#### Import Changes

```typescript
// ❌ Old
import { RouterProvider } from "react-router5";
import useRouter from "react-router5";
import useRoute from "react-router5";
import useRouteNode from "react-router5";

// ✅ New
import {
  RouterProvider,
  useRouter,
  useRoute,
  useRouteNode,
} from "router6-react";
```

#### Hook Changes

| Hook           | Change                               | Migration                      |
| -------------- | ------------------------------------ | ------------------------------ |
| `useRoute`     | `route` is `State \| undefined`      | Add optional chaining          |
| `useRouteNode` | `route` is `undefined` when inactive | Use `route` for activity check |
| All hooks      | Throw if no provider                 | Ensure RouterProvider wraps    |

```typescript
// ❌ Old
const { route } = useRoute();
console.log(route.name); // route was always defined

// ✅ New
const { route } = useRoute();
console.log(route?.name); // route may be undefined
if (route) {
  console.log(route.name);
}
```

#### useRouteNode Behavior Change

```typescript
// ❌ Old - route was always defined
const { route } = useRouteNode("users");
const isActive = route.name.startsWith("users");

// ✅ New - route is undefined when node inactive
const { route } = useRouteNode("users");
const isActive = !!route; // Much simpler!
if (route) {
  // Node is active, render content
}
```

#### RouterProvider Changes

```typescript
// ❌ Old - previousRoute was null
const { previousRoute } = useRoute();
if (previousRoute !== null) { ... }

// ✅ New - previousRoute is undefined
const { previousRoute } = useRoute();
if (previousRoute) { ... }
```

#### Link Components

```typescript
// routeOptions prop is no longer supported in Link/ConnectedLink
// ❌ Old
<Link routeName="checkout" routeOptions={{ replace: true }}>

// ✅ New - Use BaseLink for routeOptions
<BaseLink
  router={router}
  routeName="checkout"
  routeOptions={{ replace: true }}
/>
```

---

### Browser Plugin (router6-plugin-browser)

#### Import Changes

```typescript
// ❌ Old
import browserPlugin from "router5-plugin-browser";

// ✅ New
import { browserPluginFactory } from "router6-plugin-browser";
```

#### Options Changes

```typescript
// ❌ Old - base could be null
browserPluginFactory({ base: null });

// ✅ New - base must be string
browserPluginFactory({ base: "" });
```

```typescript
// ❌ Old - conflicting options allowed
browserPluginFactory({ useHash: true, preserveHash: true });

// ✅ New - type error, options are mutually exclusive
browserPluginFactory({ useHash: true }); // preserveHash not available
```

#### matchUrl Return Type

```typescript
// ❌ Old
const state = router.matchUrl(url);
if (state === null) { ... }

// ✅ New
const state = router.matchUrl(url);
if (!state) { ... }
```

---

### Logger Plugin (router6-plugin-logger)

#### Import Changes

```typescript
// ❌ Old
import loggerPlugin from "router5-plugin-logger";

// ✅ New - Option 1: Named import
import { loggerPlugin } from "router6-plugin-logger";

// ✅ New - Option 2: Factory (recommended)
import { loggerPluginFactory } from "router6-plugin-logger";
router.usePlugin(loggerPluginFactory());
```

#### Log Format Changes

The new version adds context prefix to all messages and uses console instead of custom logger:

```
// Old
Router started
Transition started from state

// New (uses console.log/warn/error)
[router6-plugin-logger] Router started
[router6-plugin-logger] Transition: home → users
```

---

### Persistent Params Plugin (router6-plugin-persistent-params)

#### Import Changes

```typescript
// ❌ Old
import persistentParamsPlugin from "router5-plugin-persistent-params";

// ✅ New
import { persistentParamsPluginFactory } from "router6-plugin-persistent-params";
```

#### Validation Added

```typescript
// ❌ Old - silently ignored
persistentParamsPluginFactory(null);
persistentParamsPluginFactory({ key: null });

// ✅ New - throws TypeError
persistentParamsPluginFactory({}); // Use empty object
persistentParamsPluginFactory({ key: "value" }); // Only primitives
```

#### Double Initialization

```typescript
// ❌ Old - allowed (bug)
router.usePlugin(persistentParamsPluginFactory(["a"]));
router.usePlugin(persistentParamsPluginFactory(["b"]));

// ✅ New - throws Error
const unsub = router.usePlugin(persistentParamsPluginFactory(["a"]));
unsub(); // Must unsubscribe first
router.usePlugin(persistentParamsPluginFactory(["b"]));
```

---

## Complete Migration Checklist

### Imports

- [ ] Update `router5` → `router6`
- [ ] Update `react-router5` → `router6-react`
- [ ] Update `router5-plugin-browser` → `router6-plugin-browser`
- [ ] Update `router5-plugin-logger` → `router6-plugin-logger`
- [ ] Update `router5-plugin-persistent-params` → `router6-plugin-persistent-params`
- [ ] Change all default imports to named imports

### Type Changes

- [ ] Replace `null` checks with `undefined` checks
- [ ] Add optional chaining for `route?.name`, `state?.params`, etc.
- [ ] Update `previousRoute !== null` to `previousRoute !== undefined`
- [ ] Update `matchUrl` null checks

### API Changes

- [ ] Remove object observers from `subscribe()` (use function callbacks)
- [ ] Remove `routeOptions` prop from `Link`/`ConnectedLink` (use `BaseLink`)
- [ ] Update `useRouteNode` activity checks (use `!!route` instead of checking name)
- [ ] Remove `addRoute()` return value usage (now returns void)

### Plugin Options

- [ ] Replace `base: null` with `base: ""`
- [ ] Remove conflicting options (`preserveHash` with `useHash: true`)
- [ ] Add unsubscribe handling for persistent params plugin

### Testing

- [ ] Run existing tests to catch breaking changes
- [ ] Update tests for new return types
- [ ] Verify router starts correctly
- [ ] Verify navigation works
- [ ] Verify guards work
- [ ] Verify browser history works

## Need Help?

- See [Breaking Changes](breaking-changes) for complete list of breaking changes
- See [Error Codes](error-codes) for error handling
- Check individual API documentation for detailed migration notes
- Report issues at [GitHub Issues](https://github.com/router6/router6/issues)
