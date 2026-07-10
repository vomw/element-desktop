# Windows x64 Installer Workflow

This repository is configured with one GitHub Actions workflow:

`Windows x64 Installer` in `.github/workflows/windows-x64-installer.yaml`.

The workflow builds a Windows x64 installer package from this Electron desktop repository and uploads the generated installer files as the `windows-10-x64-installer` artifact.

## What the Workflow Runs

The workflow follows the build commands present in this repository:

1. Installs dependencies with `pnpm install --frozen-lockfile`.
2. Downloads and packs Element Web with `pnpm run fetch --noverify -d "$CONFIG_DIR"`.
3. Copies `$CONFIG_DIR/build.json` to `variant.json`, which is read by `electron-builder.ts` through `VARIANT_PATH`.
4. Builds native hak modules with `pnpm build:native --target x86_64-pc-windows-msvc`.
5. Builds Windows x64 installers with `pnpm build --publish never --x64 -w $BUILD_TARGETS`.
6. Uploads the Squirrel installer, MSI, NuGet package, and `RELEASES` file from `dist`.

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

`config.json` is copied into the downloaded Element Web package by `scripts/fetch-package.ts`.

`build.json` becomes `variant.json` and supplies the Electron app metadata used by `electron-builder.ts`, including `appId`, `name`, `productName`, `description`, and `protocols`.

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

### `ELEMENT_DESKTOP_WINDOWS_TARGETS`

Optional.

Default:

```text
squirrel msi
```

This value is passed to Electron Builder as:

```text
-w $BUILD_TARGETS
```

The default matches the repository's Windows Electron Builder configuration, which defines:

```text
win.target = ["squirrel", "msi"]
```

## Repository Secrets

No repository secrets are required by the workflow.

The workflow builds unsigned Windows installers. The repository's `electron-builder.ts` only configures Windows certificate selection when both of these environment variables are present:

```text
ED_SIGNTOOL_SUBJECT_NAME
ED_SIGNTOOL_THUMBPRINT
```

The workflow does not set those variables. To add signing later, update the workflow to install or import a Windows code-signing certificate, set both variables before the `Build Windows x64 installers` step, and keep `VARIANT_PATH=variant.json`.

## Artifact

After a successful run, download the artifact named:

```text
windows-10-x64-installer
```

It contains the generated installer files copied from `dist`, including the Squirrel setup executable and MSI when both default targets are enabled.
