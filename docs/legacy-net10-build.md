# Unofficial 2.0.147 legacy hardware compatibility candidate

The upstream tag `v2.0.147` (`0e4e362b15bec8139d76d6a592b40d93ba958f54`) targets .NET 11, whose x86-64-v2 minimum prevents startup on older hardware, including an HP MicroServer N54L. This isolated branch is a .NET 10 compatibility candidate, not an upstream release or a replacement for the official release pipeline. No release tags should be created from it.

The five projects target net10.0. Microsoft package versions and the explicit System.Text.Json reference follow the pre-.NET 11 upstream project files at `be0d440^`; the EF CLI tool follows the EF runtime version. The direct-download helper explicitly imports `System.Net.Http.Json` for the older SDK; the webhook behavior is unchanged. The additional migration/seed test uses disposable SQLite data and placeholder credentials. All other provider and local path code is retained from the upstream tag.

## Local build

Use SDK 10.0.405 (runtime 10.0.16). Run `dotnet restore server`, `dotnet build server -c Release`, and `dotnet test server -c Release`. The standard upstream CI/release workflows are not modified by this private compatibility candidate; use the local .NET 10 SDK for reproducibility. No official updater should be run on an incompatible CPU.

For the packaged candidate, copy the uncompressed `wwwroot` source assets from the official v2.0.147 release ZIP (SHA-256 `f0eee366a1b68a762a0021b985e4679b2c1f6037a69f4c1bf5cdbd2c25e0eb4a`) into `server/RdtClient.Web/wwwroot`. The backend is compiled from this branch; no upstream .NET 11 binaries are reused. The official web UI assets are unchanged byte for byte. Alternatively, the upstream UI source can be built with `npm ci` and `npm run build` in `client`.

```sh
dotnet publish server/RdtClient.Web/RdtClient.Web.csproj -c Release -r win-x64 \
  --self-contained true -p:RuntimeFrameworkVersion=10.0.16 -p:Version=2.0.147 \
  -p:AssemblyVersion=2.0.147 -p:InformationalVersion=2.0.147-legacy-net10 \
  -o /path/to/legacy-payload
```

The candidate is not yet a production upgrade. Test on the actual Windows/N54L host against a fresh database and an unused port, with no provider credentials or production directory mappings. Only after the native smoke test passes, stop RDT for a consistent full backup (including SQLite WAL/SHM if present), confirm paths and settings, and stage the upgrade with rollback. Never run two instances against the same production database or debrid account. Windows 10 Pro's support status is a separate concern.
