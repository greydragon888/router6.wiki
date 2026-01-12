# Navigation

**[Home](./Home)**

---

## Getting Started

- [createRouter](./createRouter)
- [Quick Start Guide](./Home#quick-start)
- [Installation](./Home#installation)

---

## Core Router (router6)

### Factory
- [createRouter](./createRouter)

### Router Lifecycle
- [start](./start)
- [stop](./stop)
- [isStarted](./isStarted)
- [isActive](./isActive)

### Navigation
- [navigate](./navigate)
- [navigateToDefault](./navigateToDefault)
- [isNavigating](./isNavigating)

### State Management
- [getState](./getState)
- [getPreviousState](./getPreviousState)
- [setState](./setState)
- [makeState](./makeState)
- [makeNotFoundState](./makeNotFoundState)
- [buildState](./buildState)
- [forwardState](./forwardState)
- [areStatesEqual](./areStatesEqual)
- [areStatesDescendants](./areStatesDescendants)

### Routes
- [addRoute](./addRoute)
- [removeRoute](./removeRoute)
- [clearRoutes](./clearRoutes)
- [getRoute](./getRoute)
- [hasRoute](./hasRoute)
- [updateRoute](./updateRoute)
- [forward](./forward)
- [clone](./clone)

### Root Path
- [setRootPath](./setRootPath)
- [getRootPath](./getRootPath)

### URL Utilities
- [buildPath](./buildPath)
- [matchPath](./matchPath)
- [isActiveRoute](./isActiveRoute)
- [shouldUpdateNode](./shouldUpdateNode)

### Route Lifecycle (Guards)
- [canActivate](./canActivate)
- [canDeactivate](./canDeactivate)
- [clearCanActivate](./clearCanActivate)
- [clearCanDeactivate](./clearCanDeactivate)
- [getLifecycleFactories](./getLifecycleFactories)
- [getLifecycleFunctions](./getLifecycleFunctions)

### Options
- [getOptions](./getOptions)
- [setOption](./setOption)

### Dependencies
- [getDependency](./getDependency)
- [getDependencies](./getDependencies)
- [setDependency](./setDependency)
- [setDependencies](./setDependencies)
- [hasDependency](./hasDependency)
- [removeDependency](./removeDependency)
- [resetDependencies](./resetDependencies)

### Middleware
- [useMiddleware](./useMiddleware)
- [clearMiddleware](./clearMiddleware)
- [getMiddlewareFactories](./getMiddlewareFactories)
- [getMiddlewareFunctions](./getMiddlewareFunctions)

### Plugins
- [usePlugin](./usePlugin)
- [getPlugins](./getPlugins)

### Events & Observable
- [subscribe](./subscribe)
- [addEventListener](./addEventListener)
- [removeEventListener](./removeEventListener)
- [invokeEventListeners](./invokeEventListeners)
- [Symbol.observable](./observable)

---

## React Integration (react-router6)

### Provider
- [RouterProvider](./RouterProvider)

### Hooks
- [useRouter](./useRouter)
- [useRoute](./useRoute)
- [useRouteNode](./useRouteNode)

### Components
- [Link](./Link)
- [BaseLink](./BaseLink)
- [ConnectedLink](./ConnectedLink)

---

## Plugins

### Browser Plugin
- [router6-plugin-browser](./router6-plugin-browser)

### Logger Plugin
- [router6-plugin-logger](./router6-plugin-logger)

### Persistent Params
- [router6-plugin-persistent-params](./router6-plugin-persistent-params)

---

## Reference

### Types
- [State](./types/State)
- [Route](./types/Route)
- [RouterOptions](./types/RouterOptions)
- [NavigationOptions](./types/NavigationOptions)

### Error Codes
- [RouterError](./types/RouterError)
- [Error Codes Reference](./error-codes)

---

## Migration

- [Migration from router5](./migration-guide)
- [Breaking Changes](./breaking-changes)
