# spacetimedb-demo-app
Installing SpaceTimeDB in a native Windows environment (no WSL-2) and creating a demo app in C#

## Getting started (Windows)

> Note: mostly followed instructions at https://spacetimedb.com/docs/quickstarts/c-sharp/

1. Open powershell terminal, run below command to install CLI
```pwsh
iwr https://windows.spacetimedb.com -useb | iex
```

2. (Optional) Login & create spacetimedb.com account (requires GitHub account)
```
spacetime login 
```

3. If you don't do this you can run a spacetimedb instance locally with
```
spacetime start
```

4. Ran `dotnet workload install wasi-experimental`

5. Ran `spacetime dev --template basic-cs`

> [!WARNING]
> Unfortunately I recieved an error here, due to a dotnet version mismatch

```
Requested SDK version: 8.0.100
global.json file: C:\Users\david\Sync-macbook\Sandbox_Shared\spacetimedb\spacetimedb-demo-app\spacetimedb-demo-app\spacetimedb\global.json

Installed SDKs:

Install the [8.0.100] .NET SDK or update [C:\Users\david\Sync-macbook\Sandbox_Shared\spacetimedb\spacetimedb-demo-app\spacetimedb-demo-app\spacetimedb\global.json] to match an installed SDK.

Learn about SDK resolution:
https://aka.ms/dotnet/sdk-not-found
Error: Failed to build project

Caused by:
    command ["dotnet", "workload", "list"] exited with code -2147450725
```

   So it looks like `spacetime dev --template basic-cs` requires .NET 8 SDK and I only had .NET 10 SDK (you can verify with `dotnet --list-sdks`). Remedied by installing .NET 8 SDK via 
   `winget install Microsoft.DotNet.SDK.8` (I might have been able to proceed by editing `global.json` in the project dir but I didn't want to risk it.

6. Ran `spacetimedb dev --template basic-cs` again which did the following
- skeleton project compiled
- remote server/db provisioned
- built & published project to remote instance @ https://spacetimedb.com/@david-shepard/spacetimedb-app-demo-xxbgy

7. Play around with your instance ie.

```
  spacetime call add Alice
  spacetime sql "SELECT * FROM person"
  spacetime logs
```

### IDE Integration
> [!TIP]
> Most people recommend installing Visual Studio 2026 which is batteries-included (comes with .NET/C# support out of the box) but I figured Studio is overkill for a simple app. I installed [VSCodium](https://vscodium.com/) (streamlined version of VSCode, no telemetry or AI included)
> and the following extension: [C# – Open VSX Registry](https://open-vsx.org/extension/muhammad-sammy/csharp) and my code was immediately recognized as a .NET 8.0 project with functional code-completion ([intellisense](https://code.visualstudio.com/docs/editing/intellisense))

## TODO
- add instructions for local vs remote deployment
- create proper github repo
