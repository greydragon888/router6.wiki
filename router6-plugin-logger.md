# router6-plugin-logger

## 1. Overview

- **Name**: Logger Plugin
- **Package**: `router6-plugin-logger`
- **Purpose**: Logging router events using native console API for debugging and navigation monitoring.
- **Typical scenarios**: Debugging transitions in development mode; monitoring navigation performance; analyzing route parameter changes.
- **Note**: Uses native `console` methods (log, warn, error) instead of external logger package.

## 2. Installation and Setup

```bash
npm install router6-plugin-logger
# or
pnpm add router6-plugin-logger
```

```typescript
import { createRouter } from "router6";
import { loggerPluginFactory, loggerPlugin } from "router6-plugin-logger";

const router = createRouter(routes);

// Option 1: Using factory (recommended)
router.usePlugin(loggerPluginFactory());

// Option 2: Ready-made instance (for backward compatibility)
router.usePlugin(loggerPlugin);
```

## 3. Default Behavior

The plugin uses fixed default configuration:

| Behavior         | Default                   | Description                                               |
| ---------------- | ------------------------- | --------------------------------------------------------- |
| Timing           | Enabled                   | Shows transition execution time (μs/ms)                   |
| Params diff      | Enabled                   | Shows diff of changed parameters within same route        |
| Context prefix   | `"router6-plugin-logger"` | All messages prefixed with context                        |
| Console grouping | Enabled                   | Groups transition messages using `console.group`          |

**Note**: Current implementation does not support runtime configuration. All behavior is fixed.

## 4. Lifecycle Hooks

The plugin implements **all** lifecycle hooks:

| Hook                  | Implemented | Description                                                   |
| --------------------- | ----------- | ------------------------------------------------------------- |
| `onStart`             | ✅          | Logs "Router started"                                         |
| `onStop`              | ✅          | Logs "Router stopped", closes open groups                     |
| `onTransitionStart`   | ✅          | Opens console.group, logs transition start, shows params diff |
| `onTransitionSuccess` | ✅          | Logs success with timing, closes group                        |
| `onTransitionError`   | ✅          | Logs error with code and timing, closes group                 |
| `onTransitionCancel`  | ✅          | Logs cancellation with timing, closes group                   |
| `teardown`            | ✅          | Closes open groups, resets timing                             |

### Hook Implementation Details

#### onStart

- Logs "Router started"

#### onStop

- Closes open console groups
- Logs "Router stopped"

#### onTransitionStart

- Opens console.group "Router transition"
- Records start time for timing
- Logs "Transition: {from} → {to}" with from/to objects
- Calls logParamsDiff if route hasn't changed

#### onTransitionSuccess

- Logs "Transition success (X.XXms)"
- Closes console.group
- Resets timing

#### onTransitionCancel

- Logs warning "Transition cancelled (X.XXms)"
- Closes console.group
- Resets timing

#### onTransitionError

- Logs error "Transition error: {code} (X.XXms)" with error/stack
- Closes console.group
- Resets timing

#### teardown

- Closes open console groups
- Resets transitionStartTime

## 5. Router Interaction

### Router Interface Extension

The plugin **does not extend** the Router interface. It's a purely observational plugin.

### Used Router Methods

| Method | Purpose                            |
| ------ | ---------------------------------- |
| -      | Plugin doesn't call router methods |

### Data Received from Router

| Data        | Description                       |
| ----------- | --------------------------------- |
| `toState`   | Target transition state           |
| `fromState` | Source transition state           |
| `err`       | Error object in onTransitionError |

## 6. Side Effects

### Console APIs

- **console.log**: For regular messages (router start/stop, transitions)
- **console.warn**: For transition cancellations and warnings
- **console.error**: For transition errors
- **console.group / console.groupEnd**: Grouping transition messages

### Console Groups Logic

- Group opens on `onTransitionStart`
- Group closes on `onTransitionSuccess`, `onTransitionCancel`, `onTransitionError`, `onStop`, `teardown`
- Double group opening is prevented
- Closing unclosed group is prevented

## 7. Integration with Other Plugins

| Plugin                             | Interaction                                              |
| ---------------------------------- | -------------------------------------------------------- |
| `router6-plugin-browser`           | Works correctly, logs all transitions including popstate |
| `router6-plugin-persistent-params` | Shows persistent params in diff                          |
| Custom plugins                     | Logs all transitions regardless of source                |

### Execution Order

Logger plugin is usually registered first to capture all events:

```typescript
router.usePlugin(loggerPluginFactory()); // First
router.usePlugin(browserPlugin());
router.usePlugin(persistentParamsPlugin(["lang"]));
```

## 8. Behavior

### Main Scenarios

- **Router start/stop**: Logged with context prefix
- **Transition success**: Logged with timing and states
- **Transition error**: Logged with error code, stack trace and timing
- **Transition cancel**: Logged as warning with timing
- **Nested routes**: Full route name (e.g., "users.view")
- **Parameters**: Included in logged state objects

### Timing Format

- Microseconds (`μs`) for time < 0.1ms
- Milliseconds (`ms`) for time ≥ 0.1ms
- Format: `(X.XXμs)` or `(X.XXms)`
- `(?)` for invalid time

### Params Diff Format

When navigating within same route with different parameters:

```
Changed: { id: "123" → "456" }
Added: {"newParam": "value"}
Removed: {"oldParam": "value"}
```

### Edge Cases

- **Missing console.group**: Graceful degradation, logging continues
- **Missing console**: Doesn't cause errors
- **Rapid transitions**: Correctly handles multiple transitions
- **Router restart**: Correctly logs repeated start
- **100 transitions**: Stable operation without leaks

### Guarantees

- **No side effects on router**: Plugin only reads, doesn't modify router
- **Group balance**: Groups always close (success, error, cancel, stop, teardown)
- **Timing reset**: Timing resets after each transition
- **Single group**: Multiple groups don't open for one transition

## 9. Limitations and Known Issues

- **Production**: Recommended to disable in production for performance
- **No runtime configuration**: All behavior is fixed at compile time
- **Shallow diff**: Params diff performs only shallow comparison

## 10. Usage Examples

### Basic Example

```typescript
import { createRouter } from "router6";
import { loggerPluginFactory } from "router6-plugin-logger";

const routes = [
  { name: "home", path: "/" },
  { name: "users", path: "/users" },
  { name: "users.view", path: "/:id" },
];

const router = createRouter(routes);

router.usePlugin(loggerPluginFactory());
router.start();

router.navigate("users");
// Console output:
// ▼ Router transition
//   [router6-plugin-logger] Transition: home → users {from: {...}, to: {...}}
//   [router6-plugin-logger] Transition success (0.15ms) {to: {...}, from: {...}}

router.navigate("users.view", { id: "123" });
// Console output:
// ▼ Router transition
//   [router6-plugin-logger] Transition: users → users.view {from: {...}, to: {...}}
//   [router6-plugin-logger] Transition success (0.12ms) {to: {...}, from: {...}}

router.navigate("users.view", { id: "456" });
// Console output:
// ▼ Router transition
//   [router6-plugin-logger] Transition: users.view → users.view {from: {...}, to: {...}}
//   [router6-plugin-logger]   Changed: { id: "123" → "456" }
//   [router6-plugin-logger] Transition success (0.08ms) {to: {...}, from: {...}}
```

### Backward Compatibility

```typescript
import { loggerPlugin } from "router6-plugin-logger";

// Ready-made instance with default configuration
router.usePlugin(loggerPlugin);
```

## 11. Internal Structure

### Modules

| Module                       | Purpose                                              |
| ---------------------------- | ---------------------------------------------------- |
| `plugin.ts`                  | Main plugin logic                                    |
| `types.ts`                   | TypeScript types (internal)                          |
| `constants.ts`               | DEFAULT_CONFIG                                       |
| `internal/console-groups.ts` | Console.group management                             |
| `internal/formatting.ts`     | Route names and timing formatting                    |
| `internal/params-diff.ts`    | Calculating and logging params diff                  |
| `internal/timing.ts`         | High-resolution timing (performance.now or Date.now) |

### Exports

```typescript
// Public API
export { loggerPluginFactory, loggerPlugin } from "./plugin";
```

---

## 12. Migration from router5

> Comparison of plugin versions (master → current).

### Version Comparison

|                       | Master                                  | Current                                        |
| --------------------- | --------------------------------------- | ---------------------------------------------- |
| **Factory signature** | `loggerPlugin` (constant PluginFactory) | `loggerPluginFactory()` + `loggerPlugin`       |
| **Export**            | `export default loggerPlugin`           | `export { loggerPluginFactory, loggerPlugin }` |
| **Structure**         | Single file index.ts                    | Modular structure (plugin.ts, internal/\*)     |

### 1. Breaking Changes

#### Severity Levels:

- CRITICAL — Plugin will definitely break
- HIGH — Plugin will likely break
- MEDIUM — Plugin may break in some cases
- LOW — Backward compatible, but needs attention

#### Changes Table

| Severity | What Changed   | Was                                                   | Now                                                        | Impact                     |
| -------- | -------------- | ----------------------------------------------------- | ---------------------------------------------------------- | -------------------------- |
| CRITICAL | Export method  | `export default loggerPlugin`                         | `export { loggerPluginFactory, loggerPlugin }`             | Import will break          |
| LOW      | Message format | `"Router started"`, `"Transition started from state"` | `"[router6-plugin-logger] Router started"`, etc. (context) | Log appearance will change |

#### Examples

```typescript
// ❌ Code that will break (import)
import loggerPlugin from "router6-plugin-logger";

// ✅ Code after migration
import { loggerPlugin } from "router6-plugin-logger";
// or
import { loggerPluginFactory } from "router6-plugin-logger";
router.usePlugin(loggerPluginFactory());
```

### 2. Implementation Changes

#### Lifecycle Hook Changes

| Hook                  | Master                                      | Current         | Change                                                    |
| --------------------- | ------------------------------------------- | --------------- | --------------------------------------------------------- |
| `onStart`             | ❌ Not implemented (logging in constructor) | ✅ Implemented  | Added hook                                                |
| `onStop`              | ✅ `console.info("Router stopped")`         | ✅ Restructured | + context prefix                                          |
| `onTransitionStart`   | ✅ Basic log                                | ✅ Extended     | + Timing, params diff, improved format                    |
| `onTransitionSuccess` | ✅ `console.log("Transition success")`      | ✅ Extended     | + Timing, states in object                                |
| `onTransitionCancel`  | ✅ `console.warn("Transition cancelled")`   | ✅ Extended     | + Timing, states                                          |
| `onTransitionError`   | ✅ `console.warn("...code")`                | ✅ Extended     | + Timing, stack trace, console.error                      |
| `teardown`            | ❌ Not implemented                          | ✅ Added        | Closing groups, resetting timing                          |

#### New Features

- **Timing measurement**: Transition execution time with adaptive units (μs/ms)
- **Params diff**: Showing parameter changes when navigating within same route
- **Context prefix**: All messages prefixed with `[router6-plugin-logger]`
- **Console groups management**: Protection from double open/close
- **Teardown hook**: Proper resource cleanup
- **Modular structure**: Split into internal modules

#### Fixed Bugs

- **Group balance**: In master group was closed before `onTransitionStart` (wrong), now correct lifecycle
- **Console.groupCollapsed**: In master groupCollapsed was preferred, now group is used
- **Missing onStart hook**: In master "Router started" logging was in constructor, not in hook

#### Performance Improvements

- **Lazy group detection**: console.group support check once on creation

### 3. Dependency Changes

| Dependency | Was             | Now           |
| ---------- | --------------- | ------------- |
| `router6`  | peer dependency | `workspace:^` |

### 4. Migration Guide

#### Checklist

- [ ] Update import: `import { loggerPlugin } from "router6-plugin-logger"`
- [ ] Or use factory: `import { loggerPluginFactory } from "router6-plugin-logger"`
- [ ] Account for log format change (context at message start)
- [ ] Account for new timing messages

#### Step-by-Step Migration

1. **Update import**

   ```typescript
   // Was
   import loggerPlugin from "router6-plugin-logger";

   // Now (option 1 - minimal changes)
   import { loggerPlugin } from "router6-plugin-logger";

   // Now (option 2 - recommended)
   import { loggerPluginFactory } from "router6-plugin-logger";
   router.usePlugin(loggerPluginFactory());
   ```

2. **Adapt log parsing (if used)**

   ```typescript
   // Was
   // "Router started"
   // "Transition started from state"

   // Now
   // "[router6-plugin-logger] Router started"
   // "[router6-plugin-logger] Transition: home → users"
   ```

### 5. Summary

| Category         | Status                              |
| ---------------- | ----------------------------------- |
| Breaking Changes | CRITICAL (import)                   |
| Hook changes     | ✅ Significant (all hooks extended) |
| New hooks        | ✅ onStart, teardown                |
| Optimizations    | ✅ Lazy detection                   |

> **Maximum severity**: CRITICAL — Import change required
