# Orion internals & startup

As Orion re-uses some ideas from other solutions (like Sponge, Forge and Glowstone), then some similiarities are noticeable. (Not yet, but at some point)

## Step 1: Server bootstrap

As Orion Launcher tries to be as small as it can be, then it downloads [all required dependencies](https://github.com/mikroskeem/Orion/blob/master/launcher/src/main/java/eu/mikroskeem/orion/launcher/Bootstrap.java#L86) from Maven using [tiny client written by me](https://github.com/mikroskeem/PicoMaven).

Paper server [must be set up manually right now](https://github.com/mikroskeem/Orion/issues/2), though workaround can be done now, because [this got accepted](https://github.com/PaperMC/Paperclip/pull/9).

Libraries are loaded to system classloader (as some libraries are required in step 2)

Bootstrap invokes LegacyLauncher to proceed to step 2

## Step 2: OrionTweakClass

In this step, logger gets initialized (*@mikroskeem yells at CraftBukkit authors*) and mixins get set up.

Tweak class deals with mods (**NOTE:** Coremods can not touch game in any other way than bytecode modifying (transformers etc.), use plugins if you want to modify game)

After that CraftBukkit jar's `main(String[] args)` will be called.

## Step 3: Server start

In this step, you see normal server startup. Except it utilizes modified classes now.