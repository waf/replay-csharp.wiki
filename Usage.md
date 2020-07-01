# Usage

### Minimum Requirements

- Windows 10
- [.NET Core SDK](https://dotnet.microsoft.com/download)

### Installation

1. Download Replay-win10-x64.zip from [the releases page](https://github.com/waf/replay-csharp/releases).
1. Unzip the archive and run Replay.exe
    - Replay will do some first time setup and take a few seconds to start up. Subsequent starts will be faster.

### Commands

- `#nuget mypackagename` – search for and install a nuget package.
- `#r "path/to/lib.dll"` – reference a DLL.
- `exit` – exit the application.
- `help` – display in-application help

### Keyboard Shortcuts

#### Entering Code

- <kbd>Enter</kbd> – Evaluate the current line.
- <kbd>Shift-Enter</kbd> – Insert a "soft newline."
- <kbd>Ctrl-Enter</kbd> – Reevaluate the current line.
- <kbd>Ctrl-Space</kbd> or <kbd>Tab</kbd> – Open intellisense.

#### Navigating around

- Arrow keys - Up and down moves between lines
- <kbd>Alt-Up</kbd> or <kbd>Alt-Down</kbd> – Cycle through previous lines.
- <kbd>PageUp</kbd> or <kbd>Ctrl-Up</kbd> – Go to the first line of the session.
- <kbd>PageDown</kbd> or <kbd>Ctrl-Down</kbd> – Go to the last line of the session.
- <kbd>Ctrl-L</kbd> – Clear the screen.

#### Other features

- <kbd>Ctrl-S</kbd> – Export your session (as a C# or Markdown file).
- <kbd>Ctrl-Shift-V</kbd> – Paste clipboard contents and extract unbound variables. This is useful when copying code from outside of Replay -- you'll often need to set initial values for a referenced variable. For example, if you paste the code `var x = y + 5` into Replay with <kbd>Ctrl-Shift-V</kbd>, Replay will write:
    ```csharp
    var y = |; // cursor is placed at |
    var x = y + 5
    ```
