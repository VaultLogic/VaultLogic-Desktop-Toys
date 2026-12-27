# 🎮 VaultLogic Desktop Toys

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows-green)
![Language](https://img.shields.io/badge/language-C++-orange)
![License](https://img.shields.io/badge/license-MIT-yellow)

Welcome to **VaultLogic Desktop Toys**, a collection of fun,
lightweight Windows mini-games developed by Peter!

## ✨ Features

### 🎲 Dice Roller
Roll a virtual six-sided die and get a random number between 1 and 6.

### 🪙 Coin Flip
Flip a virtual coin and get Heads or Tails.

### 🎯 Number Guesser
Guess a secret number between 1 and 10!

- Receive hints when your guess is too high or too low.
- Get a new secret number after guessing correctly.

## 💻 System Requirements

- Windows operating system
- Compatible x86 Windows environment
- Required Microsoft Visual C++ runtime, if not already installed

## 📥 Installation

1. Open the GitHub Releases section.
2. Download `DesktopToys.exe`.
3. Run the executable.
4. Enjoy!

No traditional installer is required.

## 🛠️ Built With

- C++
- Windows API (Win32)
- Microsoft Visual C++ Compiler (MSVC)
- Visual Studio Code

## 📂 Building From Source

Open an MSVC Developer Command Prompt.

Run:

```cmd
cl /EHsc /std:c++17 DesktopToys.cpp user32.lib /link /SUBSYSTEM:WINDOWS /OUT:DesktopToys.exe
```

Then launch:

```cmd
DesktopToys.exe
```

## 📦 Version History

### v1.0.0
- Initial release
- Added Dice Roller
- Added Coin Flip
- Added Number Guesser
- Added native Windows GUI

## 👨‍💻 Developer

**Peter**

Published under **VaultLogic®**.

## 📜 License

Licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## ❤️ Thanks for Playing!

Thanks for checking out VaultLogic Desktop Toys!

Have fun! 🎮
