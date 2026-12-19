# TowerFall Browser initialization failure report

## Root cause

The original Windows Steam `TowerFall.exe` is an XNA 4.0 build. Its assembly manifest references:

```text
Microsoft.Xna.Framework.Game, Version=4.0.0.0, Culture=neutral, PublicKeyToken=842cf8be1de50553
```

The browser project deployed only `FNA.dll`, whose managed identity is:

```text
FNA, Version=26.10.0.0, Culture=neutral, PublicKeyToken=null
```

FNA contains the same namespaces and types (`Microsoft.Xna.Framework.*`), but its **assembly
name is `FNA`**, not `Microsoft.Xna.Framework.Game` (or the other XNA assembly names). The .NET
runtime resolves assembly references by assembly name. It cannot use an assembly named `FNA` to
satisfy a reference to an assembly named `Microsoft.Xna.Framework.Game`.

The browser host had no compatibility layer for this:

- The host references FNA directly at compile time (this works for the host itself).
- `BrowserHost.Init()` in the plain/vanilla branch called `Assembly.LoadFrom(GameAssembly)` and then
  `towerFall.GetType("TowerFall.TFGame", throwOnError: true)`.
- Loading the `TowerFall.TFGame` type makes the runtime load its base type
  `Microsoft.Xna.Framework.Game`. That assembly name was not present in the app's `_framework/`
  assembly list, so `Assembly.GetType` threw `FileNotFoundException`.
- No `AssemblyLoadContext.Resolving` handler, binding redirect, XNA compatibility facade, or
  relinking step existed on the vanilla path.

The request for `Microsoft.Xna.Framework.Game` comes from **`TowerFall.exe` itself** (its assembly
reference), surfaced during reflection-based type lookup
`towerFall.GetType("TowerFall.TFGame")`. It does not come from `BrowserHost`, FortRise, the FNA
assembly, OPFS/storage, or a stale build artifact.

FortRise's own Windows patch normally rewrites XNA references to FNA:
`TowerFall.FortRise.mm/MonoModRules.cs` has `ReplaceAssemblyRefs` / `RelinkAgainstFNA`, called from
`MonoModRules.Game.cs` when `RuntimeInformation.IsOSPlatform(OSPlatform.Windows)`. That explains
why FortRise-patched Windows games on desktop work. It does not help the plain browser path, which
loads the original executable unpatched. It also does not reliably help inside the browser if
FortRise's patch-time OS check does not report Windows.

This is **not** caused by the uploaded Steam installation. It is an assembly compatibility and
deployment gap in the browser project: the required XNA ABI facades were never built or published.

## Evidence

### Repository code

1. `web/BrowserHost.cs` vanilla branch:

   ```csharp
   towerFall = Assembly.LoadFrom(GameAssembly);
   Type tfGame = towerFall.GetType("TowerFall.TFGame", throwOnError: true);
   ```

   The reported stack ends at `System.Reflection.Assembly.GetType(String)` from
   `BrowserHost.Init`, matching this line exactly. The FortRise branch goes through
   `FortRiseLauncher.Start`, which does not appear in the reported stack, so the failure was in the
   plain path (`fortriseVersion == null`; no mods enabled or `?vanilla`).

2. `web/TowerFallBrowser.csproj` referenced only `vendor/FNA/FNA.Core.csproj` (plus the
   `Steamworks.NET` stub). FNA's `FNA.Core.csproj` sets `<AssemblyName>FNA</AssemblyName>`, matching
   the reported deployed identity `FNA, Version=26.10.0.0`.

3. `web/wwwroot/main.js` uses the custom .NET 10 browser bootstrap (no Blazor boot JSON). Published
   assembly resources are in the runtime config embedded in `dotnet.js`. Fetching the deployed
   `_framework/dotnet.js` showed resources for `FNA`, `TowerFallBrowser` and `Steamworks.NET`, but
   **no** `Microsoft.Xna.Framework*` assembly.

4. `web/wwwroot/gamefiles.js` `locateGame()` copies `TowerFall.exe`, `Content/**` and
   `DarkWorldContent/**` (hidden files excluded). The console showed OPFS mounted successfully and
   no storage/copy error, and the failure occurred after `LoadFrom` while resolving `TFGame`. This
   rules out Hypothesis A (missing uploaded dependencies) as the immediate cause.

5. The three 404s are non-fatal:
   - `/_framework/blazor.boot.json` and `/_framework/dotnet.runtimeconfig.json` are not used by this
     project's .NET 10 boot path (runtime config is in `dotnet.js`).
   - `/towerfall-browser/preview.json` is fetched by `main.js` only to show branch-preview notes;
     its 404 is ignored.

6. `tools/RefCheck/Program.cs` already reports every unresolved type/member reference and prints
   the missing assembly in the exception message. It resolves references using
   `DefaultAssemblyResolver` over the supplied directories, and Cecil follows type-forwarding
   facades (confirmed by test below).

### Reproduction with a synthetic executable

The real Steam `TowerFall.exe` is not in this workspace (it is on the user's machine). I created an
equivalent synthetic .NET assembly with:

- a type `TowerFall.TFGame` deriving from `Microsoft.Xna.Framework.Game`;
- an assembly reference `Microsoft.Xna.Framework.Game, Version=4.0.0.0, Culture=neutral,
  PublicKeyToken=842cf8be1de50553`.

Running RefCheck against the replacement directory containing only `FNA.dll` produced the same
identity failure as the browser error:

```text
consumer, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null (v4.0.30319)
  references System.Runtime, Version=10.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a
  references Microsoft.Xna.Framework.Game, Version=4.0.0.0, Culture=neutral, PublicKeyToken=842cf8be1de50553

Microsoft.Xna.Framework.Game: 2 unresolved
  System.Void Microsoft.Xna.Framework.Game::.ctor() (AssemblyResolutionException: Failed to resolve assembly: 'Microsoft.Xna.Framework.Game, Version=4.0.0.0, Culture=neutral, PublicKeyToken=842cf8be1de50553')
  type Microsoft.Xna.Framework.Game (AssemblyResolutionException)
```

Running RefCheck against the same executable with `FNA.dll` **plus the new facades** produced:

```text
All type and member references resolve.
```

A simulated runtime load (registering `AssemblyLoadContext.Resolving` to feed assemblies by name,
loading the synthetic executable, then `Assembly.GetType("TowerFall.TFGame", throwOnError: true)`)
logged:

```text
[resolve] requested Microsoft.Xna.Framework.Game, Version=4.0.0.0, Culture=neutral, PublicKeyToken=842cf8be1de50553 -> candidate ...\Microsoft.Xna.Framework.Game.dll
[resolve] loaded Microsoft.Xna.Framework.Game, Version=4.0.0.0, Culture=neutral, PublicKeyToken=null
[resolve] requested FNA, Version=26.10.0.0, Culture=neutral, PublicKeyToken=null -> candidate ...\FNA.dll
[resolve] loaded FNA, Version=26.10.0.0, Culture=neutral, PublicKeyToken=null
type TowerFall.TFGame, base Microsoft.Xna.Framework.Game from FNA, Version=26.10.0.0, Culture=neutral, PublicKeyToken=null
```

This confirms that:
- .NET Core/Mono ignores the strong-name public key token mismatch for binding (documented
  .NET behavior; the requested version is 4.0.0.0 as in XNA, and the facade is unsigned);
- the facade forwards `Microsoft.Xna.Framework.Game` to FNA;
- `TFGame` then resolves with base type `Microsoft.Xna.Framework.Game` from `FNA` 26.10.

The subsequent construction of `TFGame` in the desktop test failed only with
`DllNotFoundException: SDL3`, because native SDL3 is not present on this Windows desktop test host;
that is expected outside the WASM build and is unrelated to assembly resolution.

## Origin of the problem

The problem originated in **the browser project's assembly compatibility and deployment
configuration**:

- No XNA ABI compatibility facades were built or published.
- No resolver mapped the XNA assembly names to FNA.
- The vanilla path loads the original executable without the XNA-to-FNA relinking that FortRise
  performs on Windows.

The uploaded Steam files are not missing or broken. The 404 JSONs are optional/unused. OPFS mount
and game file copy are not the failure point.

## RefCheck investigation

- **Syntax:**

  ```text
  RefCheck <TowerFall.exe> <dir with replacement assemblies>...
  ```

  (from `tools/RefCheck/Program.cs`).

- **SDK requirement:** `net10.0` SDK (project targets `net10.0`, uses `Mono.Cecil` 0.11.6).
- **Expected replacement assemblies:** the directory must contain the assemblies named by the
  executable's references:
  - `FNA.dll` (FNA 26.10, identity `FNA, Version=26.10.0.0`)
  - the XNA ABI facades: `Microsoft.Xna.Framework.dll`, `.Game.dll`, `.Graphics.dll`,
    `.Input.Touch.dll`, `.Storage.dll`, `.Video.dll`, `.Xact.dll` (version 4.0.0.0, type forwarders
    to FNA)
  - `Steamworks.NET.dll` (the project's 7.0.0.0 stub)
- **Can it detect unresolved `Microsoft.Xna.Framework.Game`?** Yes. It reports the unresolved type
  and member and names the missing assembly in `AssemblyResolutionException`.
- **Missing dependency vs incompatible type/member:** it distinguishes them by the reported error.
  A missing assembly gives `AssemblyResolutionException: Failed to resolve assembly: '<full name>'`;
  a resolved assembly with a missing type/member gives a resolution failure for the type/member
  itself (with `e.GetType().Name` / message).
- **This repository has no user `TowerFall.exe`:** I could not run RefCheck against the actual
  Steam executable. The synthetic executable above is the equivalent diagnostic: it carries the
  exact XNA strong-named `Microsoft.Xna.Framework.Game` reference and the same `TFGame` base type.
  To run it on the real file:

  ```text
  dotnet run --project tools/RefCheck -- <copy-of-TowerFall.exe> <replacement-dir>
  ```

  where `<replacement-dir>` contains `FNA.dll`, the seven facade DLLs, and `Steamworks.NET.dll`
  (copy the plain DLLs from the publish `_framework` after build; do not modify the Steam install).

## Files changed

- `web/TowerFallBrowser.csproj` — added ProjectReferences to the XNA ABI facades.
- `web/XnaAbi/Facade.props` — shared build settings for the facades (targets `net10.0`, uses FNA's
  `abi/*.cs` sources from `vendor/FNA/abi`, references `vendor/FNA/FNA.Core.csproj`).
- `web/XnaAbi/Microsoft.Xna.Framework/Microsoft.Xna.Framework.csproj`
- `web/XnaAbi/Microsoft.Xna.Framework.Game/Microsoft.Xna.Framework.Game.csproj`
- `web/XnaAbi/Microsoft.Xna.Framework.Game/Facade.cs`
- `web/XnaAbi/Microsoft.Xna.Framework.Graphics/Microsoft.Xna.Framework.Graphics.csproj`
- `web/XnaAbi/Microsoft.Xna.Framework.Input.Touch/Microsoft.Xna.Framework.Input.Touch.csproj`
- `web/XnaAbi/Microsoft.Xna.Framework.Storage/Microsoft.Xna.Framework.Storage.csproj`
- `web/XnaAbi/Microsoft.Xna.Framework.Video/Microsoft.Xna.Framework.Video.csproj`
- `web/XnaAbi/Microsoft.Xna.Framework.Xact/Microsoft.Xna.Framework.Xact.csproj`
- `docs/TOWERFALL_BROWSER_INIT_FAILURE_REPORT.md` — this report.

No files in the user's Steam installation were touched.

## Exact changes

1. Added seven small facade assemblies built from FNA's official `abi/` XNA compatibility sources
   (`vendor/FNA/abi` at the pinned FNA 26.10 commit):
   - Each facade has `AssemblyName` equal to its XNA assembly name and
     `[assembly: AssemblyVersion("4.0.0.0")]` (FNA's own abi source does this).
   - Each forwards its public types to `FNA.dll` using `TypeForwardedToAttribute`; no XNA
     implementation is fabricated or renamed.
   - `Microsoft.Xna.Framework.Game/Facade.cs` is FNA's `abi/Microsoft.Xna.Framework.Game.cs` minus
     the `GamerServicesComponent` forward, because that type belongs to `FNA.NetStub`, which is not
     shipped and is not used by TowerFall's PC/Xbox Live service code.
2. Added ProjectReferences to all seven facades in `web/TowerFallBrowser.csproj`, so the normal
   `dotnet publish` / `tools/build.sh` includes them in `_framework/` and the .NET WebAssembly
   resource list alongside `FNA.dll` and `Steamworks.NET.dll`.
3. No runtime patching or changes to `BrowserHost` were needed: the runtime loads the facade by the
   requested XNA assembly name, and the facade forwards the type to FNA. This also covers the
   FortRise path if the patched executable retains XNA references.

## Build and test results

- Built all seven facade projects with .NET SDK 10.0.404 in Release against FNA 26.10:
  all succeeded (the first test output included the facade DLLs and their PDBs).
- Built `tools/RefCheck` successfully.
- RefCheck on the synthetic executable with `FNA.dll` only: failed with the exact
  `Microsoft.Xna.Framework.Game, Version=4.0.0.0, PublicKeyToken=842cf8be1de50553` resolution error
  (matches the browser error).
- RefCheck on the same executable with `FNA.dll` + the seven facades: `All type and member
  references resolve.`
- Simulated runtime resolution test: facade loaded by name, forwarded to FNA, `TFGame` resolved
  with base type from `FNA` 26.10.
- The project's normal wasm publish could not be run here: this machine has no `wasm-tools`
  workload installed (`dotnet workload list` is empty) and no native `vendor/statics`/FortRise
  vendor dependencies fetched. So the full browser build and an actual upload of the user's
  Steam folder were not executed in this environment.

## Remaining uncertainties and limitations

- The actual Steam `TowerFall.exe` and the user's file tree were not available here, so I could
  not enumerate its exact assembly references with RefCheck. The reported reference is
  `Microsoft.Xna.Framework.Game`; Windows TowerFall also normally references
  `Microsoft.Xna.Framework`, `.Graphics`, and `.Input.Touch` (and Windows XNA builds may include
  the others); all non-Xbox XNA 4 assemblies are covered by the added facades. If a reference to
  `Microsoft.Xna.Framework.GamerServices`, `.Net`, or `.Avatar` exists, those types are Xbox Live
  services not implemented by FNA; TowerFall's PC game does not use them, but no facades for them
  were added because they would require FNA.NetStub.
- The published GitHub Pages site still has the old deployment until the maintainer (belacmu)
  merges this change and the Deploy workflow runs. Nothing can be fixed on the published site from
  a player's browser or local Steam folder; the fix is in the upstream project.
- I did not test the full WebAssembly runtime because the build workload and native Emscripten
  libraries are not installed in this environment.

## Steps to test the fix

1. Build/deploy the patched project (maintainer or local test):

   ```bash
   tools/fetch-deps.sh
   tools/build.sh
   python3 tools/serve.py
   ```

   Confirm `web/bin/Release/net10.0/publish/wwwroot/_framework/` contains hashed DLLs for
   `FNA`, `Steamworks.NET`, and the seven `Microsoft.Xna.Framework*` facades, and that the build
   log lists them.

2. In Chrome/Edge open `http://localhost:8080/` (or the deployed site after deployment).
3. Click **Change** (or choose the start screen's upload option) and select your original Steam
   TowerFall folder containing `TowerFall.exe` and `Content/Atlas/atlas.xml` (and
   `DarkWorldContent/Atlas/atlas.xml`). Do not modify the folder.
4. Click **Play** (or use `?vanilla` to force the plain path with no mods). The console should no
   longer show `FileNotFoundException` for `Microsoft.Xna.Framework.Game`; it should print the
   `TowerFall ... Dark World: ...` line and start ticking the game.
5. For FortRise, enable a mod and click Play; the same facades also resolve any XNA references left
   in `TowerFall.Patch.dll`.
6. To verify the exact executable locally without touching Steam:

   ```text
   cp /path/to/Steam/steamapps/common/TowerFall/TowerFall.exe /tmp/TowerFall.exe
   dotnet run --project tools/RefCheck -- /tmp/TowerFall.exe <replacement-dir>
   ```

   Use a `<replacement-dir>` containing plain-named `FNA.dll`, the seven facades, and
   `Steamworks.NET.dll`. It should print `All type and member references resolve.`
