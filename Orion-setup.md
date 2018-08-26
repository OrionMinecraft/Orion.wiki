# Setting up the Orion

This guide is more meant for dummies, e.g who just want to get thing up and running.

## 1. Messing with the source code

### 1.1. Obtaining it

You need to clone the repository, using `git` (See [Git for Windows](https://git-scm.com/download/win), Linux and Mac users know what they have to do).

### 1.2. Building it

After you've cloned it, you need to build the source to get Orion ready.

In Windows (assuming you have cmd or PowerShell open), you do `gradlew.bat build`, in Linux or Mac you do `./gradlew build` in terminal.

It might take a while and make your computer slow/heat up, but if everything goes right you can grab the launcher from `directory-you-cloned-the-orion/Orion/OrionLauncher/build/libs/OrionLauncher-x.x.x-all.jar` (where x.x.x stands for current project version).

## 2. Installation

### 2.1. Installing the Orion

Installation is simple, drop the launcher into server directory and point your launch scripts/panel to use OrionLauncher jar.

### 2.2. Installing mods

There will be a new directories named `mods` and `modconfigs` in your server directory.
You can only use mods meant for Orion there.

## 3. Enjoy

Now you have installed Orion. As a server administrator you can start enjoying mods what others have written or as a developer you can start cooking mixins.

## 3.1. Automatic Paper server downloading.

If you delete `paperclip.jar` from the server directory, then OrionLauncher will download a new latest successful build from https://destroystokyo.com/ci/job/Paper/.