# RouterOptions

## Overview

The `Options` interface defines configuration options for the router. These options control default behavior, URL handling, query parameter parsing, and other router-wide settings.

## Type Definition

```typescript
interface Options {
  defaultRoute: string;
  defaultParams: Params;
  trailingSlash: "strict" | "never" | "always" | "preserve";
  caseSensitive: boolean;
  urlParamsEncoding: "default" | "uri" | "uriComponent" | "none";
  queryParamsMode: QueryParamsMode;
  queryParams?: QueryParamsOptions;
  allowNotFound: boolean;
  rewritePathOnMatch: boolean;
}
```

## Properties

### defaultRoute

| Property       | Type     | Default | Description                                                           |
| -------------- | -------- | ------- | --------------------------------------------------------------------- |
| `defaultRoute` | `string` | `""`    | Route to navigate to when no initial path provided or route not found |

```typescript
const router = createRouter(routes, {
  defaultRoute: "home",
});

// On start without path, navigates to "home"
router.start();
```

### defaultParams

| Property        | Type     | Default | Description                              |
| --------------- | -------- | ------- | ---------------------------------------- |
| `defaultParams` | `Params` | `{}`    | Default parameters for the default route |

```typescript
const router = createRouter(routes, {
  defaultRoute: "users",
  defaultParams: { page: "1", sort: "name" },
});
```

### trailingSlash

| Property        | Type                                            | Default      | Description                            |
| --------------- | ----------------------------------------------- | ------------ | -------------------------------------- |
| `trailingSlash` | `"strict" \| "never" \| "always" \| "preserve"` | `"preserve"` | How to handle trailing slashes in URLs |

| Value        | Behavior                            |
| ------------ | ----------------------------------- |
| `"strict"`   | Route must match exactly as defined |
| `"never"`    | Always remove trailing slash        |
| `"always"`   | Always add trailing slash           |
| `"preserve"` | Keep as provided                    |

```typescript
const router = createRouter(routes, {
  trailingSlash: "never",
});

// /users/ becomes /users
```

### caseSensitive

| Property        | Type      | Default | Description                            |
| --------------- | --------- | ------- | -------------------------------------- |
| `caseSensitive` | `boolean` | `false` | Whether route names are case-sensitive |

```typescript
const router = createRouter(routes, {
  caseSensitive: true,
});

// "Users" and "users" are different routes
```

### urlParamsEncoding

| Property            | Type                                             | Default     | Description                  |
| ------------------- | ------------------------------------------------ | ----------- | ---------------------------- |
| `urlParamsEncoding` | `"default" \| "uri" \| "uriComponent" \| "none"` | `"default"` | How to encode URL parameters |

| Value            | Behavior                                  |
| ---------------- | ----------------------------------------- |
| `"default"`      | Standard encoding                         |
| `"uri"`          | URI encoding (`encodeURI`)                |
| `"uriComponent"` | Component encoding (`encodeURIComponent`) |
| `"none"`         | No encoding                               |

### queryParamsMode

| Property          | Type              | Default   | Description                    |
| ----------------- | ----------------- | --------- | ------------------------------ |
| `queryParamsMode` | `QueryParamsMode` | `"loose"` | How to handle query parameters |

```typescript
type QueryParamsMode = "default" | "strict" | "loose";
```

| Value       | Behavior                              |
| ----------- | ------------------------------------- |
| `"default"` | Standard query param handling         |
| `"strict"`  | Only declared query params are parsed |
| `"loose"`   | All query params are parsed           |

### queryParams

| Property      | Type                 | Default     | Description                     |
| ------------- | -------------------- | ----------- | ------------------------------- |
| `queryParams` | `QueryParamsOptions` | `undefined` | Query parameter parsing options |

```typescript
interface QueryParamsOptions {
  arrayFormat?: "none" | "brackets" | "index" | "comma";
  booleanFormat?: "none" | "string" | "empty-true";
  nullFormat?: "default" | "hidden";
}
```

#### arrayFormat

| Value        | Example URL      | Parsed Result       |
| ------------ | ---------------- | ------------------- |
| `"none"`     | `?a=1&a=2`       | `{ a: ["1", "2"] }` |
| `"brackets"` | `?a[]=1&a[]=2`   | `{ a: ["1", "2"] }` |
| `"index"`    | `?a[0]=1&a[1]=2` | `{ a: ["1", "2"] }` |
| `"comma"`    | `?a=1,2`         | `{ a: ["1", "2"] }` |

#### booleanFormat

| Value          | Example URL  | Parsed Result      |
| -------------- | ------------ | ------------------ |
| `"none"`       | `?flag=true` | `{ flag: "true" }` |
| `"string"`     | `?flag=true` | `{ flag: true }`   |
| `"empty-true"` | `?flag`      | `{ flag: true }`   |

### allowNotFound

| Property        | Type      | Default | Description                             |
| --------------- | --------- | ------- | --------------------------------------- |
| `allowNotFound` | `boolean` | `true`  | Allow navigation to non-existent routes |

```typescript
const router = createRouter(routes, {
  allowNotFound: true,
});

// Navigation to unknown route creates "@@router6/UNKNOWN_ROUTE" state
// instead of throwing ROUTE_NOT_FOUND error
```

### rewritePathOnMatch

| Property             | Type      | Default | Description                      |
| -------------------- | --------- | ------- | -------------------------------- |
| `rewritePathOnMatch` | `boolean` | `false` | Rewrite path on successful match |

## Usage Examples

### Basic Configuration

```typescript
import { createRouter } from "router6";

const router = createRouter(routes, {
  defaultRoute: "home",
  trailingSlash: "never",
  allowNotFound: true,
});
```

### Full Configuration

```typescript
const router = createRouter(routes, {
  defaultRoute: "dashboard",
  defaultParams: { view: "overview" },
  trailingSlash: "never",
  caseSensitive: false,
  urlParamsEncoding: "default",
  queryParamsMode: "loose",
  queryParams: {
    arrayFormat: "brackets",
    booleanFormat: "string",
    nullFormat: "hidden",
  },
  allowNotFound: true,
  rewritePathOnMatch: false,
});
```

### Getting/Setting Options

```typescript
// Get all options
const options = router.getOptions();

// Set individual option
router.setOption("defaultRoute", "dashboard");
router.setOption("trailingSlash", "always");
```

## Related Methods

| Method                           | Description                 |
| -------------------------------- | --------------------------- |
| [`getOptions()`](getOptions)     | Get current router options  |
| [`setOption()`](setOption)       | Set individual option value |
| [`createRouter()`](createRouter) | Create router with options  |
