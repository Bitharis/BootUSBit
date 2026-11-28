# BootUSBit

A YUMI/Ventoy-style multiboot USB creator for Windows: pick one or more ISOs, pick a USB drive, and it
formats the drive, installs a bootloader that works on both legacy BIOS and UEFI firmware, and builds a
boot menu that chains into each ISO.

## Requirements

- Windows 10/11
- [.NET 10 SDK](https://dotnet.microsoft.com/) to build/run from source
- Administrator privileges at runtime (the app writes raw disk sectors and runs `diskpart`/`syslinux`)

## Solution layout

| Project | Purpose |
|---|---|
| `src/BootUSBit.Core` | Disk enumeration/formatting, bootloader install, ISO mounting + boot-menu templates, orchestration (`UsbBuilder`) |
| `src/BootUSBit.Wpf` | WPF desktop UI |
| `tests/BootUSBit.Tests` | xUnit tests |

## Building and testing

```powershell
dotnet build BootUSBit.sln
dotnet test tests/BootUSBit.Tests/BootUSBit.Tests.csproj
```

Run the app (elevation prompt is expected — it's required by the app manifest):

```powershell
dotnet run --project src/BootUSBit.Wpf/BootUSBit.Wpf.csproj
```

## CI/CD

GitHub Actions workflows live in [.github/workflows](.github/workflows):

- **`build-test-sbom.yml`** — reusable workflow: restores/builds/tests the solution, checks for known-
  vulnerable NuGet packages (`dotnet list package --vulnerable`), generates a CycloneDX SBOM, and scans it
  with Grype (fails on high/critical vulnerabilities; results are also uploaded to the repo's Code Scanning
  tab).
- **`ci.yml`** — runs the above on every push/PR to `main` or `beta`.
- **`release.yml`** — runs only when manually dispatched from `main` or `beta`, uses Conventional Commits
  to determine the next version, then publishes a self-contained `win-x64` build with its SBOM attached to
  the generated GitHub Release. Runs dispatched from `beta` create prereleases.
- **`dotnet-release.yml`** — reusable .NET release workflow used by `release.yml`; it can also be called
  by other repositories.
- **`conventional-commits.yml`** — lints every commit message and the PR title against Conventional
  Commits on every pull request and enforces feature PRs into `beta` with only `beta` allowed to target
  `main`; see [Commit message format](#commit-message-format) below.

Dispatch the Release workflow manually from `main` to cut a stable release or from `beta` to cut a beta
prerelease. Every Conventional Commit type creates at least a patch release; `feat` commits create a minor
release, and `BREAKING CHANGE` commits create a major release.

### Reusing the .NET release workflow

After these workflow changes are available on this repository's `main` branch, add a caller such as the
following to `.github/workflows/release.yml` in another repository:

```yaml
name: Release
on:
  workflow_dispatch:

permissions:
  contents: write
  issues: write
  security-events: write

jobs:
  release:
    uses: Bitharis/BootUSBit/.github/workflows/dotnet-release.yml@main
    with:
      runner: ubuntu-latest
      dotnet-version: "10.0.x"
      solution: MyApp.sln
      test-project: tests/MyApp.Tests/MyApp.Tests.csproj
      project: src/MyApp/MyApp.csproj
      runtime: linux-x64
      package-name: MyApp
      archive-format: tar.gz
      required-files: MyApp
```

Replace the example paths and names with those in the calling repository. The test project must be part
of the solution. For a Windows build, use a Windows runner, a matching runtime such as `win-x64`, and
`archive-format: zip`. Linux packages should use `tar.gz` to preserve executable permissions. The
workflow publishes one runtime per release; it does not build a multi-platform release in a single run.
It publishes self-contained, single-file builds by default; set `single-file: false` if the project needs
multiple output files. `required-files` optionally lists paths relative to the publish directory, one per
line; `reject-debug-files: true` rejects DLL and PDB files.

The workflow checks out and releases the calling repository, using its own commit history and
semantic-release configuration. To match BootUSBit's `main`/`beta` branches and release rules, add a
configuration based on [`.releaserc.json`](.releaserc.json) to that repository. Configure any different
branch or versioning rules there. The caller must allow the referenced workflow in its Actions settings
and grant the permissions shown above; SARIF upload also requires code scanning to be available and
enabled in the calling repository. No additional token is required for these steps.

The example tracks `main`; once the shared workflow is published, pin it to a full commit SHA (or a
managed release tag) to avoid unexpected changes. The release is created before the package is built and
attached, as in BootUSBit's original workflow; if publishing fails, the release may need manual repair.

## Commit message format

This repo enforces [Conventional Commits](https://www.conventionalcommits.org/) — `<type>(<scope>): <description>`,
e.g. `feat(core): add Fedora dracut template` or `fix(wpf): handle cancelled builds`. Common types: `feat`,
`fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`, `perf`. `conventional-commits.yml` lints every
commit message in a PR (via commitlint, config in [commitlint.config.js](commitlint.config.js)) and the PR
title itself, failing the check if either doesn't conform.

## Bundled bootloader binaries

`assets/bootloaders/` ships the syslinux binaries the app needs to make a drive bootable (BIOS boot sector,
MBR code, and syslinux's own UEFI application). Every file is checksum-verified against
`assets/bootloaders/manifest.sha256` before each disk write — see
[assets/bootloaders/README.txt](assets/bootloaders/README.txt) for what's there and how to regenerate the
manifest if you replace a file.

## How booting works

- **BIOS**: `syslinux64.exe` installs the boot sector on the USB's FAT32 partition; a generic MBR
  (`mbr.bin`) is written to the disk's first 440 bytes.
- **UEFI**: syslinux's own prebuilt EFI64 application is staged at `\EFI\BOOT\BOOTX64.EFI` on the same
  partition. Since syslinux's BIOS and EFI builds read the identical `syslinux.cfg` format/search path, one
  config drives both boot modes — no GRUB2 needed.
- **ISO templates** (`src/BootUSBit.Core/Isos/Templates`) copy the kernel/initrd (and, for live distros,
  the whole ISO for `iso-scan/filename`) onto the drive and append a menu entry. Built-in templates cover
  Ubuntu/Debian (`casper`), Fedora (`dracut`), and memtest86+. ISOs none of these recognize can instead be
  written raw to the whole disk (single ISO, no multiboot menu) via the "Write raw ISO image" option.

## Logging

The app logs to both the UI and a rolling file, configured in
[src/BootUSBit.Wpf/appsettings.json](src/BootUSBit.Wpf/appsettings.json):

```json
{
  "Logging": {
    "MinimumLevel": "Info",
    "FilePath": "logs/bootusbit.log",
    "MaxFileSizeBytes": 5242880,
    "RetainedFileCount": 5
  }
}
```

`MinimumLevel` accepts `Trace`, `Debug`, `Info` (default), `Warn`, `Error`, or `Fatal`.

## Safety notes

- Only USB-attached, removable disks are ever listed or written to; the app re-verifies a disk is still a
  USB drive immediately before wiping it.
- All external process calls (`diskpart`, `syslinux64.exe`, PowerShell disk-image cmdlets) use explicit
  argument lists or environment variables — never string-concatenated shell commands — to avoid injection
  via file paths.
- Bundled bootloader binaries are checksum-verified before use; the app refuses to proceed if a file is
  missing or doesn't match `manifest.sha256`.

## Known limitations

- Distro template coverage is currently limited to Ubuntu/Debian (casper), Fedora (dracut), and
  memtest86+; other distros will fall back to raw/DD mode unless a matching template is added.
- Not yet verified against real hardware/VM boots — treat as unverified until you've tested it on your own
  target machines.
