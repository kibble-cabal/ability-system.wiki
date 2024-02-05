This page describes how to install this extension in your project.

> [!IMPORTANT]
> Currently, there are only official builds for macOS. If you want to use this extension on another platform, you'll have to [build it yourself](#if-you-want-to-build-it-yourself). 
> 
> This will change by the first stable release.

## Table of contents
1. [If you want a release build](#if-you-want-a-release-build)
2. [If you want the latest development build](#if-you-want-the-latest-development-build)
3. [If you want to build it yourself](#if-you-want-to-build-it-yourself)

***

## If you want a release build
1. Head over to the [releases page](../releases)
2. Choose a release and download the zip file in the assets section
3. Unzip the file and copy the contents into your project files
4. Update `ability_system.gdextension` with the path to the `bin` folder and the `assets` folder in your project, if necessary
5. Open or restart Godot

***

## If you want the latest development build
1. Copy the following into your project files:
    * [`bin`](../tree/main/bin) folder
    * [`assets`](../tree/main/assets) folder (for the icons)
    * [`ability_system.gdextension`](../blob/main/ability_system.gdextension)
2. Update `ability_system.gdextension` with the path to the `bin` folder and the `assets` folder in your project, if necessary
3. Open or restart Godot

***

## If you want to build it yourself
1. Clone this repository somewhere into your project files
2. Update `ability_system.gdextension` with the path to the `bin` folder in your project, if necessary
3. Open or restart Godot