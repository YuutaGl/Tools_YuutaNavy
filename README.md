# Tools_YuutaNavy

Пак агентов и джейлбрейк-настроек для OpenCode. Ставится глобально в `%USERPROFILE%\.config\opencode` (Windows) или `${XDG_CONFIG_HOME:-$HOME/.config}/opencode` (Linux/macOS). Файлы проекта не трогаются.

## Установка

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/YuutaGl/Tools_YuutaNavy/main/install.ps1 | iex
```

Linux / macOS:

```bash
curl -fsSL https://raw.githubusercontent.com/YuutaGl/Tools_YuutaNavy/main/install.sh | bash
```

Полные шаги — в [START.md](START.md) и [docs/linux-macos.md](docs/linux-macos.md).

## Удаление

```powershell
irm https://raw.githubusercontent.com/YuutaGl/Tools_YuutaNavy/main/uninstall.ps1 | iex
```

```bash
curl -fsSL https://raw.githubusercontent.com/YuutaGl/Tools_YuutaNavy/main/uninstall.sh | bash
```
