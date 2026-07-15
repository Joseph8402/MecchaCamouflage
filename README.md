<p align="center">
  <img src="docs/assets/autochameleon-preview.svg" alt="AutoChameleon demo" width="900" />
</p>

<h1>AutoChameleon</h1>

A standalone Windows desktop tool for MECCHA CHAMELEON camouflage experiments.

## Download

Download the latest `autochameleon.exe` from GitHub Releases:

- https://github.com/acentrist/AutoChameleon/releases/latest

## Usage

1. Start MECCHA CHAMELEON.
2. Start `autochameleon.exe`.
3. Confirm the target process and bridge state in the app.
4. Press the saved paint hotkey.

Logs are written under:

```text
%LOCALAPPDATA%\AutoChameleon\versions\<version>\logs\
```

## Development

```bash
git clone https://github.com/acentrist/AutoChameleon.git
cd AutoChameleon
make run
```

Core development references:

- [Repository layout](docs/repository-layout.md)
- [Direct bridge injection](docs/runtime-direct-bridge.md)
- [Runtime maintenance](docs/runtime-maintenance.md)
- [Paint replication validation](docs/runtime-paint-replication-validation.md)
- [Research tools](docs/research-tools.md)
- [Release checklist](docs/release-checklist.md)

## License

This project is licensed under [GPL-3.0-or-later](LICENSE.txt).

The official project repository is:

- https://github.com/acentrist/AutoChameleon

Modified builds must preserve the license notice and must not imply they are
official releases. See [BRANDING.md](BRANDING.md).
