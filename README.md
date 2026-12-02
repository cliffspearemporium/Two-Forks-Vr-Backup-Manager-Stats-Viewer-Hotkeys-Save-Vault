# Two-Forks VR Backup Manager & Stats Viewer + Hotkeys Save Vault

**Author:** cliffspearemporium

**Category:** Games – Trainers & Mods

---

## Overview

Two-Forks is an open‑source companion for VR titles that helps you safely back up your game saves, view in‑game statistics, and manage custom hotkeys. All data is stored in an encrypted “save vault” to keep your progress protected while you experiment with settings or switch devices.

---

## Key Capabilities

| Area | What it does |
|------|--------------|
| **Backup & Restore** | Create snapshots of save files, export them, and restore previous versions with a single click. |
| **Statistics Viewer** | Parse common VR game logs and present player stats (playtime, score, achievements) in a clean UI. |
| **Hotkey Manager** | Define, edit, and enable custom key bindings for supported VR titles. |
| **Secure Save Vault** | Encrypts saved data using AES‑256 and stores it in a hidden folder, preventing accidental loss or tampering. |
| **Cross‑Platform Support** | Works on Windows 10/11 and Linux (via Wine) with minimal configuration. |
| **Open‑Source** | Fully transparent codebase under the MIT License – contributions welcome! |

---

## Getting Started

1. **Download** the latest release from the link below.
2. Extract the archive to a folder of your choice.
3. Run `TwoForks.exe` (Windows) or `TwoForks` (Linux).
4. Follow the on‑screen wizard to point the program at your VR game’s save directory.

## Contributing

We welcome pull requests, issue reports, and feature suggestions. Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑idea`).
3. Ensure code follows the existing style and passes all tests (`npm test` / `pytest`).
4. Submit a pull request with a clear description of your changes.

---

## License

This project is licensed under the **MIT License** – see `LICENSE` for details.

---

## Download / Live Demo

<a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Now-blue?style=for-the-badge" alt="Download"></a>

---

*Stay in control of your VR experience with Two-Forks!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```