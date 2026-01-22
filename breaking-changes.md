# Breaking Changes

## Overview

This document lists all breaking changes between router5 and router6, organized by severity and package.

## Severity Levels

| Level        | Description                                        |
| ------------ | -------------------------------------------------- |
| **CRITICAL** | Code will definitely break, requires immediate fix |
| **HIGH**     | Code will likely break in common scenarios         |
| **MEDIUM**   | Code may break in some cases                       |
| **LOW**      | Backward compatible, but needs attention           |

---

## Core Router (router6)

### CRITICAL: Export Type Changed

All packages now use named exports instead of default exports.

```typescript
// ❌ Old
import createRouter from "router5";

// ✅ New
import { createRouter } from "router6";
```

### HIGH: subscribe() Object Observer Removed

Object observers with `next`/`error` methods are no longer supported.

```typescript
// ❌ Old - No longer works
router.subscribe({
  next: (state) => { ... },
  error: (err) => { ... }
});

// ✅ New - Function callback only
router.subscribe((state) => { ... });

// ✅ Or use Symbol.observable for RxJS
import { from } from "rxjs";
from(router).subscribe({ next, error });
```

### HIGH: State Types Changed

`route` and `previousRoute` now use `undefined` instead of `null`.

| Property        | Old Type        | New Type             |
| --------------- | --------------- | -------------------- |
| `route`         | `State`         | `State \| undefined` |
| `previousRoute` | `State \| null` | `State \| undefined` |

```typescript
// ❌ Old
if (previousRoute !== null) { ... }

// ✅ New
if (previousRoute !== undefined) { ... }
// Or simply
if (previousRoute) { ... }
```

### MEDIUM: addRoute() Return Type

`addRoute()` now returns `void` instead of `Router`.

```typescript
// ❌ Old - chaining worked
router.addRoute(route1).addRoute(route2);

// ✅ New - call separately
router.addRoute(route1);
router.addRoute(route2);
```

### MEDIUM: addEventListener Duplicate Prohibition

Adding the same listener twice now throws an error.

```typescript
// ❌ Old - duplicates silently ignored
router.addEventListener("TRANSITION_SUCCESS", handler);
router.addEventListener("TRANSITION_SUCCESS", handler); // OK

// ✅ New - throws Error
router.addEventListener("TRANSITION_SUCCESS", handler);
router.addEventListener("TRANSITION_SUCCESS", handler); // Error!
```

### LOW: Listener Storage Changed

Internal change from Array to Set-based storage. Only affects code that relied on listener ordering or Array-specific behavior.

---

## React Bindings (router6-react)

### CRITICAL: Export Type Changed

```typescript
// ❌ Old
import useRoute from "react-router5";
import useRouter from "react-router5";
import useRouteNode from "react-router5";

// ✅ New
import { useRoute, useRouter, useRouteNode } from "router6-react";
```

### CRITICAL: useRouteNode Behavior Changed

`route` is now `undefined` when the subscribed node is inactive.

```typescript
// ❌ Old - route was always defined
const { route } = useRouteNode("users");
const isActive = route.name.startsWith("users");

// ✅ New - route is undefined when inactive
const { route } = useRouteNode("users");
const isActive = !!route;
```

### HIGH: Context Validation

Hooks now throw an error if called outside `RouterProvider` instead of returning `undefined`.

```typescript
// ❌ Old - returned undefined, failed silently later
const { router } = useRouter(); // undefined if no provider

// ✅ New - throws immediately
const { router } = useRouter(); // Error: "useRouter must be used within RouterProvider"
```

### HIGH: BaseLink CSS Class Order

The order of CSS classes changed from `activeClassName + className` to `className + activeClassName`.

```typescript
// ❌ Old - "active nav-link"
// ✅ New - "nav-link active"
```

CSS selectors relying on class order (like `:first-child`) may break.

### MEDIUM: RouterProvider State Type

`previousRoute` changed from `null` to `undefined`.

```typescript
// ❌ Old
if (previousRoute !== null) { ... }

// ✅ New
if (previousRoute) { ... }
```

### LOW: routeOptions Not Supported in Link/ConnectedLink

The `routeOptions` prop is filtered out from `Link` and `ConnectedLink`.

```typescript
// ❌ Old - routeOptions passed through
<Link routeName="checkout" routeOptions={{ replace: true }}>

// ✅ New - Use BaseLink
<BaseLink router={router} routeName="checkout" routeOptions={{ replace: true }}>
```

### LOW: New Data Attributes on Links

`BaseLink` now adds `data-route` and `data-active` attributes.

```html
<a href="/users" data-route="users" data-active="true">Users</a>
```

---

## Browser Plugin (router6-plugin-browser)

### CRITICAL: Export Type Changed

```typescript
// ❌ Old
import browserPlugin from "router5-plugin-browser";

// ✅ New
import { browserPluginFactory } from "router6-plugin-browser";
```

### MEDIUM: base Option Type

`base` no longer accepts `null`.

```typescript
// ❌ Old
browserPluginFactory({ base: null });

// ✅ New
browserPluginFactory({ base: "" });
```

### MEDIUM: Options Type Safety

Conflicting options now cause TypeScript errors (discriminated union).

```typescript
// ❌ Old - silently ignored
browserPluginFactory({ useHash: true, preserveHash: true });

// ✅ New - TypeScript error
browserPluginFactory({ useHash: true }); // preserveHash not available in hash mode
```

### LOW: matchUrl Return Type

Returns `undefined` instead of `null`.

```typescript
// ❌ Old
if (state === null) { ... }

// ✅ New
if (state === undefined) { ... }
// Or simply
if (!state) { ... }
```

---

## Logger Plugin (router6-plugin-logger)

### CRITICAL: Export Type Changed

```typescript
// ❌ Old
import loggerPlugin from "router5-plugin-logger";

// ✅ New
import { loggerPlugin } from "router6-plugin-logger";
// Or use factory
import { loggerPluginFactory } from "router6-plugin-logger";
```

### MEDIUM: Log Format Changed

All messages now include context prefix.

```
// Old: "Router started"
// New: "[router6-plugin-logger] Router started"

// Old: "Transition started from state"
// New: "[router6-plugin-logger] Transition: home → users"
```

---

## Persistent Params Plugin (router6-plugin-persistent-params)

### CRITICAL: Export Type Changed

```typescript
// ❌ Old
import persistentParamsPlugin from "router5-plugin-persistent-params";

// ✅ New
import { persistentParamsPluginFactory } from "router6-plugin-persistent-params";
```

### HIGH: Parameter Validation

Invalid configurations now throw `TypeError`.

```typescript
// ❌ Old - silently ignored
persistentParamsPluginFactory(null);
persistentParamsPluginFactory({ key: null });
persistentParamsPluginFactory({ key: [1, 2] });

// ✅ New - throws TypeError
persistentParamsPluginFactory({});
persistentParamsPluginFactory({ key: "value" });
```

### MEDIUM: Double Initialization Prevention

Re-initializing without unsubscribing now throws an error.

```typescript
// ❌ Old - allowed (bug)
router.usePlugin(persistentParamsPluginFactory(["a"]));
router.usePlugin(persistentParamsPluginFactory(["b"]));

// ✅ New - throws Error
const unsub = router.usePlugin(persistentParamsPluginFactory(["a"]));
unsub();
router.usePlugin(persistentParamsPluginFactory(["b"]));
```

### MEDIUM: null Values Prohibited

`null` is no longer accepted as a parameter value.

```typescript
// ❌ Old - silently converted
{
  key: null;
}

// ✅ New - throws TypeError
{
  key: undefined;
} // Use undefined to remove
{
  key: "value";
} // Or use actual value
```

---

## Summary by Package

| Package                            | Maximum Severity | Main Changes                                   |
| ---------------------------------- | ---------------- | ---------------------------------------------- |
| `router6`                          | CRITICAL         | Export type, subscribe API, state types        |
| `router6-react`                    | CRITICAL         | Export type, useRouteNode behavior, validation |
| `router6-plugin-browser`           | CRITICAL         | Export type, options types                     |
| `router6-plugin-logger`            | CRITICAL         | Export type, log format                        |
| `router6-plugin-persistent-params` | CRITICAL         | Export type, validation, double init           |

## Related

- [Migration Guide](migration-guide) - Step-by-step migration instructions
- [Error Codes](error-codes) - Error handling reference
