# Installing MCA and Minecraft mods

The most important rule when installing MCA is to match both the **Minecraft version** and the **mod loader**. A mod built for a different Minecraft version or loader will not work correctly.

# Minecraft 1.20.1

MCA is available for **Fabric** and **Forge** on Minecraft 1.20.1.

For MCA **7.7.0 and newer on 1.20.1, Architectury API is no longer required**.

## Fabric 1.20.1

Install:

* Fabric Loader for Minecraft 1.20.1
* Fabric API for Minecraft 1.20.1
* the Fabric 1.20.1 build of MCA

Minecraft 1.20.1 uses Java 17.

## Forge 1.20.1

Install:

* Forge for Minecraft 1.20.1
* the Forge 1.20.1 build of MCA

Architectury API is not required by MCA 7.7.0 and newer.

# Minecraft 1.21.1

MCA is available for **Fabric** and **NeoForge** on Minecraft 1.21.1.

Do not install a Forge build on NeoForge or a NeoForge build on Forge. Always use the MCA file made for your loader.

## Fabric 1.21.1

Install:

* Fabric Loader for Minecraft 1.21.1
* Fabric API for Minecraft 1.21.1
* the Fabric 1.21.1 build of MCA

## NeoForge 1.21.1

Install:

* NeoForge for Minecraft 1.21.1
* the NeoForge 1.21.1 build of MCA

Architectury API is not required on 1.21.1.

Minecraft 1.21.1 uses Java 21.

# Setting up a launcher profile

If you use the vanilla launcher, install your chosen loader and create a separate profile for that Minecraft version and loader.

Using a separate game directory keeps worlds, configs, mods, and logs from different modded profiles from being mixed together.

![Minecraft launcher profile settings](https://github.com/user-attachments/assets/cc137b36-eafa-4ec7-adcb-a08d06be307a)

In the vanilla launcher profile settings:

1. Select the loader version you installed.
2. Use a separate game directory for the profile.
3. Under More Options, around **6 GB of allocated memory** is a reasonable starting point for a larger modded profile. Do not allocate more memory than your system can comfortably spare.

![Minecraft launcher More Options settings](https://github.com/user-attachments/assets/874f7b25-3f51-480c-833d-af879cf8a1de)

Start the profile once before adding a large mod list. This creates the normal folders such as `mods`, `config`, and `logs`.

# Adding mods

Put mod `.jar` files in the profile's `mods` folder.

Good places to get Minecraft mods are:

* https://modrinth.com/mods
* https://www.curseforge.com/minecraft/mc-mods

Mods are executable code. Avoid unofficial download mirrors and make sure every file matches your Minecraft version and loader.

# Troubleshooting

When MCA or another mod fails to start, first check that:

1. Minecraft versions match.
2. The loader matches the mod file.
3. Required dependencies such as Fabric API are installed.
4. You are using the Java version required by that Minecraft version.

The main game log is normally at:

```text
logs/latest.log
```

If Minecraft creates a crash report, also check:

```text
crash-reports/
```

When asking for help, provide the full `latest.log` instead of only a screenshot of the final error message.

# Launcher apps

Apps such as the [Modrinth App](https://modrinth.com/app) can create isolated profiles and install dependencies for you. They are often easier once you understand that Minecraft version, loader, and mod versions still need to match.
