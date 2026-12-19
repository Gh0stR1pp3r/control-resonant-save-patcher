# Building and releasing

Repository: [Gh0stR1pp3r/control-resonant-save-patcher](https://github.com/Gh0stR1pp3r/control-resonant-save-patcher).

## v1.4.3 release status

Game update 1.5 compatibility for [issue #10](https://github.com/Gh0stR1pp3r/control-resonant-save-patcher/issues/10). Supports header versions 16 and 18 and outfit container versions 1 and 2. Both builds compiled. The Windows artifact was verified on disposable old and current Steam save copies and generated Epic-style fixtures. See [findings](findings.md) for test details. The [original issue reporter](https://github.com/Gh0stR1pp3r/control-resonant-save-patcher/issues/10#issuecomment-7852941940) confirmed the fix worked on December 18, 2026 (UTC). Their platform and save format were unspecified. Independent in-game verification, Linux execution, actual Epic/WGS update 1.5 saves and cloud persistence are pending. The 15 supported rewards and 11 applied-entitlement IDs are retained from v1.4.2. Version 1.4.3 is the latest stable release (`prerelease: false`, `make_latest: true`), promoted with the original executable assets and tag. Updated downloadable instructions have a refreshed checksum.

Executable SHA-256 values:

```text
d009c4a186ce218373a60fc9867f8ff4cde65a2fb4dab9cdee76a18282bd972f  CosmeticSavePatcher.exe
4cfc161659dafd6dcb9709ac400a4e7bcc02c02358aa2d3e4980e00e25f70f9a  CosmeticSavePatcher-linux-x64
```

## v1.4.2 release status

Published as a prerelease on October 16, 2026 and promoted to the latest stable release on October 27, 2026, after the repository owner confirmed it working. This version addresses the Windows 260-character path limitation reported in [issue #8](https://github.com/Gh0stR1pp3r/control-resonant-save-patcher/issues/8). The Windows entry point opts out of legacy .NET Framework path handling before I/O and uses an extended-length local/UNC save root for all descendant operations. Requires .NET Framework 4.6.2 or later; it remains a single EXE without a companion configuration file or system-wide long-path setting. Existing filename-component and filesystem limits still apply.

Backup locations, reward flags, entitlement behavior, validation, full-backup checks and rollback logic are retained. Linux only receives the version bump. Both artifacts compiled. The repository owner confirmed v1.4.2 working on October 27, 2026. The confirmation did not specify platform, save format, game build or path length; no independent post-test save inspection or rollback/cloud validation was performed. The map/autosave workaround remains applicable.

Version 1.4.2 was the latest stable release before v1.4.3. Promotion changed documentation and release status only. Preserve both executable assets and the original v1.4.2 tag; refresh downloadable instructions and their checksum when updating documentation.

Published executable SHA-256 values:

```text
6deb0a996ea80cb19c21c97f0aba1385ae753b5f2b9b7d8319e45d7a55e392f3  CosmeticSavePatcher.exe
7801e1dfdecf9be890c05e48685e724b9b1ef2dc54de5b5de4914e82cfb3c6b3  CosmeticSavePatcher-linux-x64
```

The documented baseline is [v1.4.3](https://github.com/Gh0stR1pp3r/control-resonant-save-patcher/releases/tag/v1.4.3). Inspect the current branch, tags, release, and task instructions before publishing. Local scripts used by the original maintainer are not part of this repository and should not be assumed available to a future agent.

## v1.4.1 release status

Version 1.4.1 adds Deathadder Jacket (Razer): world-fact key `0x3EE727291BFE7B2B` and applied-entitlement item ID `0x48A1D491`. It retains whole-save backups and Steam/Epic/WGS storage handling. The repository owner tested the exact Windows release artifact and reported that it works as expected on October 1, 2026, using game file version `0.564.208.5`. No independent post-test save inspection was performed. Linux v1.4.1 compiled successfully; execution, Epic/WGS in-game behavior and cloud persistence remain unconfirmed.

The Windows executable retains full product/company metadata and remains unsigned. This release is not an established fix for reported map delay or launch failures. Preserve the tested Windows hash when publishing; do not silently replace it with a rebuild.

Published executable SHA-256 values:

```text
4296a85ff974583f27a40f247c1ecc843d5bd43712656467067a3c72e2dca4ad  CosmeticSavePatcher.exe
6a785a1d9416fbd45ab7f16212c9e28388de053ca7d68403809cd8e94fb22b48  CosmeticSavePatcher-linux-x64
```

## Build

### Windows

From the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

`build.ps1` uses `%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`, compiles `Program.cs` with optimization and `System.Core.dll`, and outputs `CosmeticSavePatcher.exe`. Preserve compatibility with this compiler and .NET Framework when changing shared source. Windows 10/11 provides the runtime used by this build.

### Linux x64

With .NET 8 SDK or later:

```sh
dotnet publish CosmeticSavePatcher.Linux.csproj -c Release -o publish/linux-x64
```

Output: `publish/linux-x64/CosmeticSavePatcher-linux-x64`. Cross-building on Windows is supported. The project targets `net8.0` / `linux-x64`, pins runtime `8.0.31`, bundles the runtime in a compressed single file, includes native libraries for extraction, and uses invariant globalization. It targets glibc x64 Linux. Do not assume support for ARM or musl/Alpine.

The build may download official runtime packages. `DOTNET-NOTICES.txt` is embedded and distributed with the release. If changing the runtime, review the matching licenses/notices and describe the new compatibility requirements. A build alone is not a runtime test.

## Prepare a new version

1. Confirm the requested scope and examine the current remote branch. Preserve unrelated remote edits.
2. Update `Version`, `AssemblyVersion`, `AssemblyFileVersion`, and `AssemblyInformationalVersion` in `Program.cs`, plus `<Version>` in `CosmeticSavePatcher.Linux.csproj`.
3. Update `README.md`, `README.txt`, and relevant technical documents. Keep item counts, names, grant sources, and supported layouts consistent with source.
4. Build both artifacts. Keep the specific artifact hashes that were provided for user testing. Do not silently replace a tested build with different code.
5. If testing was requested, use disposable save copies and preserve backups. Useful cases include absent/false/already-true facts, an already-patched save, malformed checksums, timestamp ties, an incomplete newest set, and fallback selections. Never run a patcher on personal saves merely to validate a documentation change.
6. Record who confirmed which platform, which version, and what was observed. Do not carry old confirmation claims forward to untested behavior.

## Publish when authorized

An explicit user request to publish authorizes publication. Otherwise obtain authorization before changing GitHub. Posting issue comments is a separate external communication; do not infer that permission from reading or fixing an issue.

Use existing GitHub authentication or a token supplied through the environment, with only the required permissions. Never print the token, put it in a URL, commit it, or upload local environment files. The original workflow used `GH_TOKEN`; no token value belongs in this repository.

1. Commit the intended source and documentation using an explicit file list. Check for remote changes before updating `main`; do not force-push.
2. Create a new version tag on the intended source commit. Do not move a previously published tag to include later documentation edits.
3. Prepare release notes covering changes, full or linked item/source list, installation instructions, platform status, and material limitations.
4. Create a draft release and upload the assets below. Check uploaded sizes and SHA-256 digests against the prepared files before publishing it.
5. Publish as stable only with the intended confirmation status, and set it as latest when requested. Check that the tag resolves to the intended source and that download links point to the intended release.

### Release assets

| Asset | Purpose |
| --- | --- |
| `CosmeticSavePatcher.exe` | Windows executable |
| `CosmeticSavePatcher-linux-x64` | Linux executable |
| `README.txt` | Standalone player instructions |
| `DOTNET-NOTICES.txt` | Runtime notices |
| `SHA256SUMS.txt` | SHA-256 for both executables, README.txt, and notices |

Checksum-file format: lowercase hexadecimal digest, two spaces, asset basename, newline. To calculate a digest locally, use PowerShell `Get-FileHash -Algorithm SHA256 -LiteralPath <path>` or Linux `sha256sum <path>`.

The v1.2.0 binaries originally published with the owner's confirmation have these SHA-256 values:

```text
af4b97526e35d2e8074375f2cb8497a549a20189a6158cf0411fd501442bee27  CosmeticSavePatcher.exe
9061554985abb7ece66c6e7952048efb14d0605e0ebb006fa56de73711440fa9  CosmeticSavePatcher-linux-x64
```

These identify the published artifacts; they are not a guarantee that a fresh build will be byte-for-byte reproducible.

## Documentation-only publication

Commit the documentation changes without rebuilding executables or moving tags. When `README.txt` changes, update its downloadable release asset and its entry in `SHA256SUMS.txt`. Preserve the binary and notice assets and their digests. When correcting an installation path, check the README, downloadable instructions, and current release notes for the same error.

The released tag's automatic source archives remain a snapshot of that tag; `main` may contain later documentation corrections. The original v1.1.0 tag predates the Linux project. Use the appropriate source revision for the version/platform being built.

## Repository boundaries

Source, build files, project documentation, and runtime notices belong in the repository. Executables belong in release assets. Personal saves, game binaries, extracted archives, analysis dumps containing private data, access tokens, and publication journals do not belong in either public location.

## WGS release status

Version 1.3.0 includes Windows and Linux executables with WGS support contributed by [hdfyeg35](https://github.com/hdfyeg35), with integration fixes. Both builds compiled successfully; v1.3.0 runtime testing and WGS in-game/cloud validation remain outstanding. Preserve contributor credit and distinguish the earlier v1.2.0 confirmations from the new release.

Published v1.3.0 executable SHA-256 values:

```text
ac96b88578623c2d11e0d3681f0de13bf51f273ea132dd24e1126788e14ee4db  CosmeticSavePatcher.exe
9d43c64f78698e50cfaf42222bb554d619e8437bd09dcf445378352f3773089d  CosmeticSavePatcher-linux-x64
```

## v1.4.0 release status

Version 1.4.0 publishes the full-backup builds, including Epic `.chunk` support. A user-run Windows/Steam result was inspected: only seven header markers changed, all 14 supported flags were already enabled, and the 70-file original backup was byte-identical. This establishes that run, not fresh unlock behavior or Epic/WGS/cloud compatibility. Linux v1.4.0 compiled but execution remains unconfirmed. Repeated cleanup of markers re-added by the game is documented and remains unchanged in this release.

Published v1.4.0 executable SHA-256 values:

```text
2e46643cce2db21906a2cd8d9cafbb7dab64b3f1aea0ddd738291a415448f409  CosmeticSavePatcher.exe
db0183622a6b625e6317f6f06c67d948f884d8a394e6550813dceba9a529ab76  CosmeticSavePatcher-linux-x64
```
