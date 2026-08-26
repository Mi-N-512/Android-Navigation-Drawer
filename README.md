# Android Navigation Drawer

An Android/Kotlin user-interface demonstration of a Material navigation drawer.

## What it does

- Defines a `DrawerLayout` with a toolbar and `NavigationView`.
- Provides menu entries for Profile, Email, Bookmark, Contact, and Settings.
- Includes vector icons and a reusable navigation header layout.

The project demonstrates the drawer structure only. Menu click handling, screen destinations, and toolbar drawer-toggle behavior are not implemented.

## Technology

- Kotlin
- Android Views, Material Components, and View Binding
- Android Gradle Plugin 8.8.2
- Minimum Android SDK 28; compile/target SDK 35

## Run and test

Open the project in Android Studio and run the `app` configuration.

```bash
./gradlew test
```

On Windows, use `gradlew.bat test`. The sanitized project was verified with this task successfully.
