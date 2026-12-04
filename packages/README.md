# Packages

Required applications by package manager.

## Winget

Run the following command to bootstrap a Windows environment with the applications defined in [winget.json][]. The
`--ignore-unavailable` flag has intentionally been omitted in order to fail loudly when a package is missing.

```powershell
winget import -i winget.json --accept-package-agreements --accept-source-agreements
```

[winget.json]: ./winget.json
