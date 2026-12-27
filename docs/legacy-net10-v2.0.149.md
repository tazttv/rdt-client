# Windows x64 legacy candidate: v2.0.149

This branch is based on upstream v2.0.149 (ab6b7b3f2d21537f3c77eee04bafb6ddd6c1d12f). It carries forward the .NET 10 compatibility approach from the separately validated v2.0.147 legacy branch. It preserves the upstream local-path implementation and is not an official release.

- Target: .NET 10; pin runtime 10.0.16 and SDK 10.0.405 for this candidate.
- Run the full backend suite, including upstream AllDebrid selection, qBittorrent paths, managed local paths, and migration regression tests.
- Frontend: copy only wwwroot from the official v2.0.149 release ZIP after its SHA-256 matches 43edafe569a6929d1a017a2133b5d8c73b76a5a32af6465e5170c901912752b4.
- Produce a self-contained win-x64 artifact; no official-release tag, automatic updater, or deployment is part of this workflow. Use manual upgrades only.

The artifact remains a candidate even if all CI tests pass. Before deployment, run an isolated smoke test on the actual legacy CPU, and a read-only online backup and migration validation with a disposable copy of the active database. Confirm old settings and record counts, migration history, SQLite integrity and foreign keys. Do not upload databases or secrets. Stop and fully back up production before an explicitly approved deployment. Verify runtime, HTTP, app settings, and integration behavior afterward; retain the old installation for rollback. Do not install the official .NET 11 package on a CPU that previously failed its native runtime feature check.
