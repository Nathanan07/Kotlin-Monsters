# Kotlin-Monsters

A Kotlin/JVM game project structured around a monster-themed game domain. The source is separated into packages for the game, world, monsters, items and the player/trainer (dressseur) concepts, with supporting art assets.

## Technology stack

- Kotlin
- JVM
- Gradle

## Prerequisites

- JDK 25
- Git

## Getting started

Clone the repository:

```bash
git clone https://github.com/Nathanan07/Kotlin-Monsters.git
cd Kotlin-Monsters
```

Build the project:

```bash
./gradlew build
```

On Windows:

```powershell
.\gradlew.bat build
```

Run the project from the IDE using the `Main.kt` entry point. The repository's Gradle configuration currently declares the Kotlin test dependency; use the available test task with:

```bash
./gradlew test
```

## Project structure

- `src/main/kotlin/Main.kt` — application entry point
- `src/main/kotlin/Jeu/` — game-related classes
- `src/main/kotlin/monstre/` — monster domain
- `src/main/kotlin/item/` — item domain
- `src/main/kotlin/monde/` — world/domain logic
- `src/main/kotlin/dressseur/` — trainer/player-related classes
- `src/main/resources/art/` — game artwork
- `build.gradle.kts` — Gradle build configuration

## Status

This repository is a learning/game development project. Consult the Kotlin source for the current rules and playable features.

## Author

[Nathanan07](https://github.com/Nathanan07)
