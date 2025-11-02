# docker context is from the root folder, not ./docker
# --- Build Stage ---
FROM jlesage/baseimage-gui:debian-11-v4 as build-stage

WORKDIR /app

# Install Go 1.25
RUN apt-get update && \
    apt-get install -y wget && \
    wget https://golang.org/dl/go1.25.0.linux-amd64.tar.gz && \
    tar -C /usr/local -xzf go1.25.0.linux-amd64.tar.gz && \
    rm go1.25.0.linux-amd64.tar.gz

# Add Go to PATH
ENV PATH="/usr/local/go/bin:${PATH}"

# Verify Go installation
RUN go version

# Copy go mod and sum files 
COPY daemon/go.mod daemon/go.sum ./

# Download all dependencies. 
# Dependencies will be cached if the go.mod and go.sum files are not changed 
RUN go mod download 

COPY daemon .

# Build the Go app
RUN go build -o game-daemon ./cmd/daemon/daemon.go

# --- Final Stage ---
FROM jlesage/baseimage-gui:debian-11-v4

ENV APP_NAME="StardewValley"
# set user to root
ENV USER_ID=0
ENV GROUP_ID=0
ENV TZ=America/New_York
ENV HOME=/root

RUN apt-get update \
    && apt-get install -y \
    wget unzip tar curl pulseaudio

# Copy Stardew Valley game files from local archive
# Users must provide StardewValley.tar.gz in the docker build context
COPY StardewValley.tar.gz /data/latest.tar.gz
RUN mkdir -p /data/Stardew && \
    mkdir -p /data/nexus && \
    tar xf /data/latest.tar.gz -C /data/Stardew && \
    rm /data/latest.tar.gz && \
    echo "=== Extracted tarball structure ===" && \
    ls -la /data/Stardew/ && \
    echo "=== Looking for Stardew Valley directory ===" && \
    find /data/Stardew -maxdepth 2 -type d 

RUN wget https://github.com/Pathoschild/SMAPI/releases/download/4.3.2/SMAPI-4.3.2-installer.zip -qO /data/nexus.zip && \
    unzip /data/nexus.zip -d /data/nexus/ && \
    /bin/bash -c "echo -e \"2\n\n\" | /data/nexus/SMAPI\ 4.3.2\ installer/internal/linux/SMAPI.Installer --install --game-path \"/data/Stardew\"" && \
    rm -rf "/data/Stardew/Mods/SaveBackup" && \
    echo "=== Verifying SMAPI installation ===" && \
    ls -la "/data/Stardew/" && \
    test -d "/data/Stardew/smapi-internal" || (echo "ERROR: smapi-internal directory not created" && exit 1)

# Install Steam and create required directories
RUN apt-get update && \
    apt-get install -y wget curl software-properties-common && \
    mkdir -p /root/.steam/sdk64 && \
    mkdir -p /tmp/steam_api

# Add Steam repository and install Steam (using bullseye for Debian 11)
RUN echo "deb http://deb.debian.org/debian/ bullseye main contrib non-free" > /etc/apt/sources.list.d/debian-contrib.list && \
    apt-get update && \
    apt-get install -y steam || true && \
    apt-get install -f -y

# Create a directory for Steam API files
RUN mkdir -p /opt/steam_api_files

# Download Steam runtime and extract necessary files
RUN cd /tmp && \
    wget https://repo.steampowered.com/steam/archive/precise/steam_latest.deb && \
    dpkg -i steam_latest.deb || true && \
    apt-get install -f -y

# Try to locate and copy the Steam API files from the installed Steam
RUN find / -name "steamclient.so" -type f -exec cp {} /root/.steam/sdk64/steamclient.so \; 2>/dev/null || \
    echo "Warning: Could not find steamclient.so"

# If the files weren't found, download them from a reliable source
RUN if [ ! -f "/root/.steam/sdk64/steamclient.so" ]; then \
        mkdir -p /root/.steam/sdk64 && \
        wget https://steamcdn-a.akamaihd.net/client/installer/steamcmd_linux.tar.gz -O /tmp/steamcmd.tar.gz && \
        tar -xvzf /tmp/steamcmd.tar.gz -C /tmp && \
        mkdir -p /tmp/steamcmd && \
        /tmp/steamcmd.sh +quit || true; \
    fi

COPY ["docker/config.user.json", "/data/Stardew/smapi-internal/"] 

# Copy the API files to the game directory with fallbacks (after game files are extracted)
# For steam_api64.dll
RUN find / -name "steam_api64.dll" -type f -exec cp {} /data/Stardew/steam_api64.dll \; 2>/dev/null || { \
    echo "Warning: Could not find steam_api64.dll, creating placeholder"; \
    touch "/data/Stardew/steam_api64.dll"; \
}

# For libsteam_api.so
RUN find / -name "libsteam_api.so" -type f -exec cp {} /data/Stardew/libsteam_api.so \; 2>/dev/null || { \
    echo "Warning: Could not find libsteam_api.so, creating placeholder"; \
    touch "/data/Stardew/libsteam_api.so"; \
}

# Create a note for the user about the Steam API files
RUN echo "If the game fails to launch, you may need to manually add the Steam API files to the container." > /data/STEAM_API_NOTE.txt

# Debug: List contents to see what executable files are present
RUN echo "=== Contents of /data/Stardew/ ===" && \
    ls -la "/data/Stardew/" && \
    echo "=== Looking for executable files ===" && \
    find "/data/Stardew/" -type f -executable -o -name "*.exe" -o -name "Stardew*" | head -10

# Make executable files executable (handle different possible names)
RUN find "/data/Stardew/" -name "StardewValley*" -type f -exec chmod +x {} \; && \
    find "/data/Stardew/" -name "Stardew Valley*" -type f -exec chmod +x {} \; && \
    chmod -R 777 /data/Stardew/ && \
    chown -R 1000:1000 /data/Stardew

# Remove audio files if they exist (optional cleanup)
RUN rm -f "/data/Stardew/Content/XACT/Wave Bank.xwb" "/data/Stardew/Content/XACT/Wave Bank(1.4).xwb"

COPY ["docker/mods", "/data/Stardew/Mods/"]
RUN chmod -R 777 /data/Stardew/Mods

COPY --from=build-stage /app/game-daemon /opt/game-daemon
RUN chmod +x /opt/game-daemon

COPY docker/docker-entrypoint.sh /startapp.sh
RUN chmod +x /startapp.sh