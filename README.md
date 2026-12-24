<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.png">
    <img src="docs/images/banner-light.png" width="820" alt="Navigation Drawer: An Android/Kotlin user-interface demonstration of a Material navigation drawer.">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-3ddc84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Kotlin-7f52ff?logo=kotlin&logoColor=white" alt="Kotlin">
</p>

<p align="center">
  <a href="#see-it-in-action">See it in action</a> ·
  <a href="#main-features">Features</a> ·
  <a href="#build-and-run">Build and run</a>
</p>

An Android/Kotlin user-interface demonstration of a Material navigation drawer.

## See it in action

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/closed.png" width="240" alt="Closed: The main screen with its toolbar."></td>
    <td align="center" width="50%"><img src="docs/screenshots/open.png" width="240" alt="Open: Swiping in from the left edge brings out the menu."></td>
  </tr>
  <tr>
    <td align="center"><b>Closed.</b> The main screen with its toolbar.</td>
    <td align="center"><b>Open.</b> Swiping in from the left edge brings out the menu.</td>
  </tr>
</table>

<details>
<summary><b>About these pictures</b></summary>

- The pictures come from the real app, running on an Android emulator.

</details>

## Main features

- Defines a `DrawerLayout` with a toolbar and `NavigationView`.
- Provides menu entries for Profile, Email, Bookmark, Contact, and Settings.
- Includes vector icons and a reusable navigation header layout.

The project demonstrates the drawer structure only. Menu click handling, screen destinations, and toolbar drawer-toggle behavior are not implemented.

## Build and run

Open the project in Android Studio and run the `app` configuration.

```bash
./gradlew test
```

On Windows, use `gradlew.bat test`. The sanitized project was verified with this task successfully.

<details>
<summary><b>Technical notes</b></summary>

### Technology

- Kotlin
- Android Views, Material Components, and View Binding
- Android Gradle Plugin 8.8.2
- Minimum Android SDK 28; compile/target SDK 35

</details>
