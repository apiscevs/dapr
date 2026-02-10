# Dapr Counter

A simple .NET app that increments a counter using Dapr state management.

## Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download)
- [Dapr CLI](https://docs.dapr.io/getting-started/install-dapr-cli/)
- Dapr initialized locally (`dapr init`)

## Debugging Locally

To debug with an IDE (Rider, VS Code, Visual Studio), run the Dapr sidecar separately from your app:

### 1. Start the Dapr sidecar

```bash
dapr run --app-id DaprCounter --dapr-grpc-port 50001 -- sleep 999999
```

This starts the sidecar on a fixed gRPC port with a placeholder process to keep it alive.

### 2. Set the environment variable

Add `DAPR_GRPC_PORT=50001` to your IDE's run/debug configuration so the Dapr SDK knows which port to connect to.

### 3. Run/debug your app

Launch the app from your IDE as usual. Breakpoints and step-through debugging will work normally.

### 4. Stop the sidecar when done

```bash
dapr stop --app-id DaprCounter
```
