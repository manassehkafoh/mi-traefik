# Traefik Codebase Guide

## Overview

Traefik is a modern HTTP reverse proxy and load balancer. This guide documents its high-level architecture, configuration loading, component wiring, and dynamic routing updates based on an analysis of its core codebase.

## 1. Startup and Configuration (`cmd/traefik/traefik.go`)

The entry point of the Traefik binary is defined in `cmd/traefik/traefik.go`.

- **Initialization**: Traefik builds its static configuration struct (`static.Configuration`) by utilizing a combination of file, CLI flags, environment variables, and deprecation loaders through `paerser/cli`.
- **Server Setup (`setupServer`)**:
  - Traefik initializes **Provider Aggregators** which pull dynamic configuration from various backends (Docker, Kubernetes, file, etc.).
  - It creates **EntryPoints** (TCP/UDP) bound to specific ports.
  - **Plugins and Observability** (tracing, metrics, access logs) are configured.
  - The **Manager Factories** (Service and Router) are created. `ManagerFactory` acts as a builder for handling routing components.
  - Finally, a `ConfigurationWatcher` is created and instantiated with listeners. When the `ConfigurationWatcher` notifies of a change, Traefik re-evaluates the active Router using `switchRouter` and updates server transports and TLS stores.

## 2. Server Architecture (`pkg/server/server.go`)

The `Server` struct in `pkg/server/server.go` coordinates the main server operations:

- **Components**: It houses the `TCPEntryPoints`, `UDPEntryPoints`, `ConfigurationWatcher`, and `ObservabilityMgr`.
- **Lifecycle**:
  - `Start(ctx)` launches the TCP and UDP EntryPoints and begins listening to the configuration watcher for updates.
  - `Stop()` and `Close()` gracefully shutdown the proxies and the configuration watcher, signaling the end of the server execution cycle.

## 3. Dynamic Configuration Watcher (`pkg/server/configurationwatcher.go`)

The `ConfigurationWatcher` is responsible for hot-reloading configurations.

- **Data Flow**:
  1. The watcher aggregates configuration signals from multiple providers (`providerAggregator.Provide`).
  2. `receiveConfigurations` constantly listens on a channel. If a new configuration from a provider is detected and differs from the cached state (`reflect.DeepEqual`), it applies transformations and queues it.
  3. `applyConfigurations` processes the aggregated configurations. It merges them, handles TLS options, and loops over registered `configurationListeners` (like updating TLS certs, metrics, transports, and router switches).

## 4. Router Factory and Wiring (`pkg/server/routerfactory.go`)

When a new configuration state is verified, the configuration watcher triggers the `switchRouter` function which relies on `RouterFactory`.

- **RouterFactory (`CreateRouters`)**:
  - This factory parses the new configuration (`rtConf`) and generates both TCP and UDP router instances.
  - **Middleware & Services**: For HTTP, the `ServiceManager` constructs internal services, and the `MiddlewareBuilder` compiles the middleware chain.
  - **Router Manager**: Uses the syntax parser to translate route rules, compiling `handlersNonTLS` and `handlersTLS` based on the given entrypoints.
  - **TCP & UDP**: Separate managers (`tcpsvc.Manager`, `udpsvc.Manager`) are used to construct TCP and UDP routes similarly.
  - **Switching**: The newly built handler maps are returned to `switchRouter`, which safely swaps the underlying connection handlers in the active TCP and UDP EntryPoints without dropping connections.

## Summary

1. **Start**: `traefik.go` loads static configuration.
2. **Setup**: The `server.Server` is wired with entrypoints and observability.
3. **Listen**: The `ConfigurationWatcher` starts polling configuration providers.
4. **Update**: Upon detecting a dynamic change, `RouterFactory` recompiles the routing table (Routers, Middlewares, Services).
5. **Hot-Reload**: The new routers are cleanly switched into the running `EntryPoints`, allowing continuous proxying without restarts.
