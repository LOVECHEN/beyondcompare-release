# Beyond Compare Release Mirror

This repository mirrors the current public Beyond Compare installers from Scooter Software into GitHub Releases.

The workflow runs once per day and can also be started manually from the GitHub Actions tab. When Scooter Software publishes a new current version/build, the workflow creates a new release named after that version/build and uploads every matching installer it discovers from:

- `https://www.scootersoftware.com/download`
- `https://www.scootersoftware.com/download/user_translations`
- `https://www.scootersoftware.com/download/user_translations_mac`
- `https://www.scootersoftware.com/kb/dl5_winalternate`

Release tags use this format:

```text
v<version>.<build>
```

For example:

```text
v5.2.1.32035
```

Each release also includes `manifest.json`, which records the version, build, source pages, and original download URLs.

