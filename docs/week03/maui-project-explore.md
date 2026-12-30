# Week 3 – Explore a MAUI Project

**Date:** 29 December 2026
**Workshop activity:** Explore a MAUI solution (Week 3 lecture checklist)
**Example project:** [dotnet/maui-samples – BeginnersTask](https://github.com/dotnet/maui-samples/tree/main/10.0/Beginners-Series/BeginnersTask) (browsed on GitHub)

| ✓ | Item | What does it do? |
|---|---|---|
| ☑ | `Platforms/` | This folder contains separate folders for Android, iOS, MacCatalyst, Windows and Tizen, where platform-specific code is stored to support different devices. |
| ☑ | `Resources/` | This folder stores shared app resources such as fonts, images, icons, colours and styles, which can be used across different platforms like Android, iOS and Windows. |
| ☑ | `MauiProgram.cs` | This file configures the MAUI app at startup, registers fonts, pages and ViewModels, and prepares the services needed by the application. |
| ☑ | `App.xaml` / `App.xaml.cs` | App.xaml contains global resources such as colours and styles, while App.xaml.cs sets up the application and decides which page or Shell appears first when the app starts. |
| ☑ | `AppShell.xaml` / `AppShell.xaml.cs` | These files define the app's navigation structure, including pages, routes, tabs and menus, and help users move between different screens. |
| ☑ | `.csproj` – `TargetFrameworks` | The TargetFrameworks setting specifies which platforms the .NET MAUI project can be built for, such as Android, iOS, MacCatalyst, Windows and Tizen. |

## Notes

- There are two `Resources` folders: `Platforms/Android/Resources/` is for Android only (e.g. `colors.xml`), while the root `Resources/` is shared by all platforms.
- Fonts placed in `Resources/Fonts/` are registered in `MauiProgram.cs` with `ConfigureFonts` (e.g. `OpenSans-Regular.ttf`).
