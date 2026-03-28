---
description: How to build and release MSIX installers for Charmy
---

# Build and Release MSIX Installers

This workflow builds signed MSIX installer packages for Charmy and publishes them as GitHub Release assets.

## How It Works

The workflow at `.github/workflows/build-release.yml` does the following:

1. **Builds** the `HotCorner.Package.wapproj` (WAP project) for x64 and ARM64
2. **Signs** the MSIX packages with a self-signed certificate
3. **Creates** a GitHub Release with the MSIX files and signing certificate attached

## Triggering a Release

### Option 1: Push a version tag
```bash
# Tag the current commit
git tag v1.2.0

# Push the tag (triggers the workflow)
git push origin v1.2.0
```

### Option 2: Manual dispatch
1. Go to **Actions** tab on GitHub
2. Select **Build and Release MSIX Installers**
3. Click **Run workflow**
4. Choose whether to create a release

## Release Assets

Each release will contain:
| File | Description |
|------|-------------|
| `Charmy-Setup-x64.exe` | **Recommended:** Fully automated installer for x64 systems |
| `Charmy-Setup-ARM64.exe` | **Recommended:** Fully automated installer for ARM64 systems |
| `Charmy-x64.msix` | Manual installer for x64 (Intel/AMD) systems |
| `Charmy-ARM64.msix` | Manual installer for ARM64 (Snapdragon/ARM) systems |
| `Charmy-SigningCert.cer` | Certificate to trust for manual sideloading |

## Installing the App

### Option 1: Using Setup.exe (Recommended)
1. Download `Charmy-Setup-x64.exe` (or ARM64 equivalent depending on your device)
2. Run the executable and accept the Administrator prompt.
3. The setup will automatically trust the self-signed certificate and install the MSIX app natively.

### Option 2: Manual Installation (Sideloading)

### First time (install certificate)
1. Download `Charmy-SigningCert.cer`
2. Double-click → **Install Certificate** → **Local Machine**
3. Choose **Place all certificates in the following store** → **Trusted People**
4. Click **Finish**

### Install the app
1. Download the `.msix` for your architecture
2. Double-click to install

### Alternative: Developer Mode
If Developer Mode is enabled in Windows Settings, skip the certificate step.

## Using a Proper Signing Certificate

For production releases, replace the self-signed certificate with a real code-signing certificate:

1. **Encode the `.pfx` as Base64**:
   ```powershell
   $pfx = Get-Content '.\YourCert.pfx' -Encoding Byte
   [System.Convert]::ToBase64String($pfx) | Out-File 'cert_encoded.txt'
   ```

2. **Add GitHub Secrets**:
   - `BASE64_ENCODED_PFX` – contents of `cert_encoded.txt`
   - `PFX_PASSWORD` – password for the `.pfx` file
   - `CERT_SUBJECT` – subject of the certificate (e.g., `CN=YourOrdinaryCat`)

3. **Update the workflow** to decode and use the secret certificate instead of self-signing.

## Build Requirements

The workflow runs on `windows-latest` GitHub-hosted runners which include:
- Visual Studio 2022 (MSBuild, Windows SDK)
- NuGet CLI
- vcpkg (pre-installed at `$VCPKG_INSTALLATION_ROOT`)

No additional setup is required.
