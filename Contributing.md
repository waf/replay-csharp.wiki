## Reporting bugs or problems

Please don't hesitate to open an [issue on GitHub](https://github.com/waf/replay-csharp/issues) if you've found a problem. All bug reports or questions are welcome!

## Adding a feature or fix

Want to help make Replay even more awesome? If you'd like to add a feature or fix, please also open an issue to discuss it first. This way, we make sure we're not working at cross-purposes or duplicating effort.

## Technical documentation

Replay is divided into two projects: Replay.Services and Replay. "Replay.Services" contains all core REPL functionality, and "Replay" contains the WPF UI implementation. To better demonstrate this, let's consider the Syntax Highlighting functionality.

Syntax Highlighting has to answer two questions: "What color should this keyword be?" and "How do I display this text in this color?". In Replay, the answer to the first question is handled by `Replay.Services\SyntaxHighlighter.cs` as it's independent of WPF. However, the answer to the second question is dependent on the UI toolkit being used (WPF/AvalonEdit), so it's defined in `Replay\AvalonSyntaxHighlightTransformer.cs`. All components follow a similar separation.

### Replay's WPF UI Implementation

As mentioned, Replay's UI uses the excellent [AvalonEdit](https://github.com/icsharpcode/AvalonEdit) library to power the core editing experience. This toolkit was chosen because it's a mature, widely-used editor. Eventually, it might be able to be used cross-platform with the [AvaloniaEdit](https://github.com/AvaloniaUI/AvaloniaEdit) project and Avalonia toolkit.

Theming is done using `vssettings` files -- the same file format that Visual Studio uses. In theory this means Replay can use any theme that's available for Visual Studio -- in practice there may be some fiddling required to generalize the colors of the Intelliesense window. So far, everyone's been happy with the built-in [Dracula theme](https://draculatheme.com/visual-studio). However, if you'd like to add support for your favorite theme, we're happy to help with the generalization required.

### Replay.Services

Replay.Services has a single entry point: `ReplServices.cs`. This class is a thin facade over the other services defined in Replay.Services. This architecture allows `ReplServices` to tightly control the initialization and dependencies of services like roslyn code evaluation, syntax highlighting, and code completion. By managing these concerns inside ReplServices, there is a clear boundary between the UI and backend, and allows for some background initialization tricks that result in a fast startup time.

