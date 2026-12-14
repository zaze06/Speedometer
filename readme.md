# Speedometer
This is a simple mod for Forge, Fabric, and NeoForged that displays your current speed


[![Build Status](https://github.com/zaze06/Speedometer/actions/workflows/gradle.yml/badge.svg?branch=master)](https://github.com/zaze06/Speedometer/actions/workflows/gradle.yml)

## Version for 26.1.X is now available!
Check GitHub releases [Latest](https://github.com/zaze06/Speedometer/releases/latest)<br>
Or [Modrinth](https://modrinth.com/mod/speedometer/versions)



## Credits to
[org.json](https://www.json.org/json-en.html) *Included via Gradle and MavenCenter*

## Compile your own version?
1. Download source code
   * Run `git clone https://github.com/zaze06/Speedometer`
   * Download the source code from GitHub page [master.zip](https://github.com/zaze06/Speedometer/archive/refs/heads/master.zip)
     * unzip the folder
2. Open the folder
3. Run `gradlew shadowjar`(Windows cmd) or `./gradlew shadowjar`(Linux, MacOS, Windows powershell)
4. the compiled version will be in
   * Fabic: `fabric/build/libs`
   * NeoForge: `neoforged/build/libs`
   * Forge: `forge/build/libs` (No longer being built/updated)

## Forge Support Transition
As of version 1.21 I chose to no longer support Forge in fevour of NeoForged


# This mod is a newer version of [speedometer-forge](https://github.com/zaze06/speedometer-forge)

## Changes from old forge version?
This was just a project I choose for trying the Architectury API for abstraction.
So changes are that now Architectury APi is required for this mod to work
