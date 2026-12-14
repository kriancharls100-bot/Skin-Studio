# Custom Skin Studio

Minecraft Java Edition **1.21.1 / NeoForge** source project.

## Build the mod

1. Upload the original file **`CustomSkinStudio-source.zip`** to the root of this repository.
2. Open the **Actions** tab and select **Build Custom Skin Studio**.
3. Choose **Run workflow**. A push of the ZIP to `main` also starts the build automatically.
4. Open the completed workflow run and download the **CustomSkinStudio-jar** artifact.

The workflow extracts the source archive and runs a Gradle build with Java 21 and Gradle 8.10.2. The expected output is:

`CustomSkinStudio/build/libs/CustomSkinStudio-1.21.1-neoforge.jar`

## Important

The source archive's own README marks the project as **not yet compiled or tested in-game**. A successful Gradle build only confirms compilation and packaging; the GUI, skin rendering, animations, multiplayer sync, and runtime compatibility still need in-game testing.

The mod declares NeoForge **21.1.172** for Minecraft **1.21.1** as its required platform. No additional mod-library dependency is declared in the source metadata.
