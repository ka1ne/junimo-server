# Junimo Mods

Stardew mods for JunimoHost

## Junimo Server

GRPC API & Game Manager

## Steam API Files

The mod requires certain Steam API files to function correctly:

- `steam_api64.dll` - Windows Steam API library
- `libsteam_api.so` - Linux Steam API library
- `steamclient.so` - Linux Steam client library

These files are normally provided by the Steam client installation. The Dockerfile attempts to obtain these files by:

1. Installing the Steam client in the container
2. Searching for the files in standard locations
3. Creating placeholder files if the actual libraries cannot be found

If the game fails to launch in the container, you may need to manually copy these files from a working Steam installation:

### Manual Installation

If you need to manually provide these files:

1. From a working Steam installation, locate:
   - `steam_api64.dll` (typically in the Steam installation directory or game folders)
   - `libsteam_api.so` (typically in ~/.steam/steam/ or game folders)
   - `steamclient.so` (typically in ~/.steam/sdk64/)

2. Copy these files to:
   - `/data/Stardew/Stardew Valley/steam_api64.dll`
   - `/data/Stardew/Stardew Valley/libsteam_api.so`
   - `/root/.steam/sdk64/steamclient.so`

These files are part of the Steamworks SDK and are required for the game's Steam integration.