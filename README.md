# Bank Management System

A Windows console application written in **C++20** to simulate the day-to-day operations of a bank. The project demonstrates object-oriented programming, menu-driven workflows, input validation, permission checks, and file-based persistence.

<p align="center">
  <img width="760" alt="Bank Management System project banner" src="https://github.com/user-attachments/assets/5b84e9b5-427a-4c30-b4a5-8f2096086235" />
</p>

## Features

| Module | Capabilities |
| --- | --- |
| Client management | List, add, find, update, and delete clients; assign account numbers |
| Transactions | Deposit, withdraw, transfer funds between clients, view total balances and transfer history |
| User management | List, add, find, update, and delete system users; assign menu permissions |
| Authentication | Login, logout, three-attempt login limit, and login activity records |
| Currency exchange | Browse and search currencies, update stored rates, and calculate conversions |
| Persistence | Read and write local text files without an external database |

Currency conversions use the locally stored rates in `Currencies.txt`, not a live exchange-rate service.

## Getting started

### Requirements

- Windows
- Visual Studio with the **Desktop development with C++** workload
- MSVC toolset **v145** (or retarget the project to a compatible installed MSVC toolset)
- Windows SDK and C++20 support

The application uses MSVC-specific properties and Windows console commands, so the supplied project is intended for Windows/MSVC.

### 1. Clone the repository

```powershell
git clone https://github.com/Mostafa-1-Abdo/bank-system.git
cd bank-system
```

### 2. Initialize the local demo files

Run these commands from the repository root in PowerShell. They create any missing files without overwriting an existing demo database.

```powershell
if (-not (Test-Path Users.txt)) {
    Copy-Item Users.txt.template Users.txt
}
if (-not (Test-Path Clients.txt)) {
    New-Item Clients.txt -ItemType File | Out-Null
}
if (-not (Test-Path 'Last Account Number.txt')) {
    Set-Content 'Last Account Number.txt' 'A000000' -Encoding ASCII
}
```

The included `Users.txt.template` provides a demo administrator:

| Username | Password |
| --- | --- |
| `Admin` | `1234` |

### 3. Build and run

1. Open [`Bank-System.slnx`](Bank-System.slnx) in Visual Studio, or open [`bank-system.vcxproj`](bank-system.vcxproj) directly.
2. If needed, select **Project > Retarget Projects** to use your installed toolset and SDK.
3. Set the application working directory to the project root (in the project's **Debugging > Working Directory** settings, use `$(ProjectDir)`) so that the data files can be found.
4. Select a configuration such as **Debug / x64**, build, and run with **Ctrl+F5**.
5. Sign in with the demo administrator account.

## Code organization

| File or group | Responsibility |
| --- | --- |
| [`Bank-System.cpp`](Bank-System.cpp) | Application entry point |
| [`clBankSystem.h`](clBankSystem.h) | Login and main-menu workflow |
| [`clPerson.h`](clPerson.h), [`clClient.h`](clClient.h), [`clUser.h`](clUser.h), [`clCurrency.h`](clCurrency.h) | Domain models and their data operations |
| `cl*Screen.h` | Menu screens and user interaction |
| [`clInputValidation.h`](clInputValidation.h), [`clString.h`](clString.h), [`clDate.h`](clDate.h), [`clUtil.h`](clUtil.h) | Validation, strings, dates, and helpers |
| [`clFile.h`](clFile.h) | File-writing utility |
| [`Currencies.txt`](Currencies.txt), [`Users.txt.template`](Users.txt.template) | Included currency data and demo-account template |

## Local data

The application uses files relative to its working directory. Account data, client information, the account-number counter, and activity logs are local runtime files; they should not be committed to version control.

| File | Purpose |
| --- | --- |
| `Users.txt` | System user records (created from the template) |
| `Clients.txt` | Client and account records |
| `Last Account Number.txt` | Account-number counter |
| `Login Log.txt` | Login activity records |
| `Trasnfer Log.txt` | Transfer history (the historical filename used by the code) |
| `Currencies.txt` | Bundled currency data and stored exchange rates |

## Scope and limitations

This is an educational prototype, not production banking software. It uses local flat files, floating-point balances, and reversible password obfuscation; the login history also contains password information. Use only synthetic demo data and never reuse real credentials or store real financial or personal information.

## Author

[Mostafa Abdo](https://github.com/Mostafa-1-Abdo)
