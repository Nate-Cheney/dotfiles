# Packages

Required applications by package manager.

## DNF

Run the following commands to bootstrap a Linux distro that uses dnf.

```bash
sudo dnf copr enable -y atim/starship
sudo dnf install -y $(grep -vE '^\s*(#|$)' "$(dirname "$0")/pkgs.txt")
```

## Winget

Run the following command to bootstrap a Windows environment. The `--ignore-unavailable` flag has been intentionally
omitted in order to fail loudly when a package is missing.

```powershell
winget import -i winget.json --accept-package-agreements --accept-source-agreements
```

[winget.json]: ./winget.json
