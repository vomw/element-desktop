# Windows x64 Installer Workflow

This repository is configured with one GitHub Actions workflow:

`Windows x64 Installer` in `.github/workflows/windows-x64-installer.yaml`.

The workflow builds the Windows x64 Electron desktop app and uploads the generated installer files as the `windows-10-x64-installer` artifact. The default Windows installer target is now MSI only. The runtime auto-update feature has been removed, and the default artifact no longer contains the Squirrel setup executable, Squirrel `RELEASES` metadata, NuGet package, or Squirrel `Update.exe` helper.

## What `Update.exe` Was

If you downloaded an older artifact that contained an `.exe` setup package and unpacked it, the `Update.exe` file came from the Squirrel.Windows installer target. In a Squirrel package, `Update.exe` is the Squirrel helper executable. It can create and remove shortcuts during install/uninstall events, and Squirrel-based applications can also use it as part of a Squirrel update flow.

This app no longer uses the Squirrel target by default, and the app code no longer imports Squirrel install hooks. That means the default CI artifact should not include `Update.exe`. If `Update.exe`, `RELEASES`, `.nupkg`, or `Element Setup*.exe` appears in a new artifact, the workflow file was changed to build Squirrel artifacts, or another packaging path produced a Squirrel artifact.

## What the Workflow Runs

The workflow follows the build commands present in this repository:

1. Checks out the repository.
2. Sets up pnpm and Node.js using `.node-version`.
3. Installs dependencies with `pnpm install --frozen-lockfile`.
4. Downloads and packs Element Web with `pnpm run fetch --noverify -d "$CONFIG_DIR"`.
5. Copies `$CONFIG_DIR/build.json` to `variant.json`, which is read by `electron-builder.ts` through `VARIANT_PATH`.
6. Generates cache keys for Electron and native hak modules.
7. Restores or builds native hak modules for `x86_64-pc-windows-msvc`.
8. Builds the Windows x64 installer with `pnpm build --publish never --x64 -w $BUILD_TARGETS`.
9. Copies generated MSI files from `dist` into `artifacts/windows-x64`.
10. Uploads `artifacts/windows-x64` as the `windows-10-x64-installer` artifact.

## Repository Variables

Configure these in GitHub under:

`Settings` -> `Secrets and variables` -> `Actions` -> `Variables`.

### `ELEMENT_DESKTOP_CONFIG_DIR`

Optional.

Default:

```text
element.io/release
```

This directory must exist in the repository and must contain:

```text
config.json
build.json
```

`config.json` is copied into the downloaded Element Web package by `scripts/fetch-package.ts`. The shipped configs in this repository do not include `update_base_url`, PostHog analytics config, Sentry config, or rageshake bug-report endpoints.

`build.json` becomes `variant.json` and supplies Electron app metadata used by `electron-builder.ts`, including `appId`, `name`, `productName`, `description`, and `protocols`.

### `ELEMENT_WEB_VERSION`

Optional.

Default: empty.

When empty, `scripts/fetch-package.ts` uses the desktop version from `package.json` and downloads:

```text
https://github.com/element-hq/element-web/releases/download/v<package version>/element-v<package version>.tar.gz
```

Set this variable when you need a different Element Web source. Supported values are handled by `scripts/fetch-package.ts`:

```text
develop
v1.11.112
https://example.com/custom-element-web.tar.gz
```

### `ELEMENT_DESKTOP_VERSION`

Optional.

Default: empty.

When set, this value is exposed as `VERSION` during the Electron Builder step. `electron-builder.ts` reads `VERSION` and writes it into `extraMetadata.version`.

Use a valid semver-compatible value.

## Windows Build Target

The workflow sets:

```text
BUILD_TARGETS=msi
```

That value is passed to Electron Builder as:

```text
-w $BUILD_TARGETS
```

It matches the repository's Windows Electron Builder configuration:

```text
win.target = ["msi"]
```

The workflow does not read a repository variable for Windows targets. This prevents accidental Squirrel builds and prevents Squirrel artifacts such as `Update.exe`, `RELEASES`, and `.nupkg` from being uploaded.

## Repository Secrets

No repository secrets are required by the workflow.

The workflow builds unsigned Windows installers. The repository's `electron-builder.ts` only configures Windows certificate selection when both of these environment variables are present:

```text
ED_SIGNTOOL_SUBJECT_NAME
ED_SIGNTOOL_THUMBPRINT
```

The workflow does not set those variables. To add signing later, update the workflow to install or import a Windows code-signing certificate, set both variables before the `Build Windows x64 installers` step, and keep `VARIANT_PATH=variant.json`.

## Artifact Contents

After a successful run, download the artifact named:

```text
windows-10-x64-installer
```

With the default MSI-only target, the artifact should contain:

```text
*.msi
```

The MSI is the Windows Installer package for the x64 desktop app. It installs the packaged Electron application, the compiled main-process JavaScript from `lib`, the downloaded `webapp.asar`, native modules from `.hak/hakModules`, icons, and metadata from `package.json` plus `variant.json`.

The default artifact should not contain these Squirrel-specific files:

```text
Element Setup*.exe
*.nupkg
RELEASES
Update.exe
```

Those files are associated with the removed Squirrel packaging path. `Update.exe` is not an app feature in this repository anymore, but it is bundled by Squirrel setup packages when the Squirrel target is enabled.

## Removed Runtime Features

The desktop app no longer contains code that checks for, downloads, or installs app updates at runtime. Specifically, it does not configure Electron `autoUpdater`, does not expose update IPC channels to the renderer, and does not ship an update feed URL in the bundled config.

The desktop wrapper also no longer initializes Sentry in the Electron main process, and the bundled variant configs no longer include PostHog, Sentry, rageshake, or auto-rageshake endpoints.
