# Overworld

Overworld is a private web dashboard for a small group of friends who play Minecraft Java Edition. The owner can manage the server from a computer or phone, check how the game is running, manage the whitelist and make world backups.

## CurseForge integration

We use the CurseForge app to play. The goal is to find a compatible mod or server pack in Overworld and install it on our private server without having to move files by hand.

The planned API integration will search CurseForge projects, show the authors and original project links, and check releases against the Minecraft version and mod loader. The dashboard will request downloads through the official API only when the author allows third-party distribution. When a file is unavailable, players can visit the original CurseForge project.

The API key will stay on the backend. Overworld will not mirror the catalog, rehost files publicly or offer a public download service.

## Project access

This repository contains the project description only. The dashboard and application source are private.
