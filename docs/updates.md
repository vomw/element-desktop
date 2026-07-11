# Updates

Runtime self-updates have been removed from this desktop build.

The application does not configure Electron autoUpdater, does not check an update feed, and does not download or install replacement desktop binaries at runtime. Windows builds use the MSI installer target only, so the Squirrel setup executable and its bundled Update.exe are not produced by the default GitHub Actions artifact.