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

ARG STARDEW_DOWNLOAD_URL=https://storage.googleapis.com/junimo-public/SV156.tar.gz
RUN mkdir -p /data/Stardew && \
    mkdir -p /data/nexus && \
    wget $STARDEW_DOWNLOAD_URL -qO /data/latest.tar.gz && \
    tar xf /data/latest.tar.gz -C /data/Stardew && \
    rm /data/latest.tar.gz 

RUN wget https://github.com/Pathoschild/SMAPI/releases/download/4.3.2/SMAPI-4.3.2-installer.zip -qO /data/nexus.zip && \
    unzip /data/nexus.zip -d /data/nexus/ && \
    /bin/bash -c "echo -e \"2\n\n\" | /data/nexus/SMAPI\ 4.3.2\ installer/internal/linux/SMAPI.Installer --install --game-path \"/data/Stardew/Stardew Valley\"" || : && \
    rm -rf "/data/Stardew/Stardew Valley/Mods/SaveBackup"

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

# Copy the API files to the game directory with fallbacks
# For steam_api64.dll
RUN find / -name "steam_api64.dll" -type f -exec cp {} /data/Stardew/Stardew\ Valley/steam_api64.dll \; 2>/dev/null || \
    echo "Warning: Could not find steam_api64.dll, creating placeholder" && \
    touch /data/Stardew/Stardew\ Valley/steam_api64.dll

# For libsteam_api.so
RUN find / -name "libsteam_api.so" -type f -exec cp {} /data/Stardew/Stardew\ Valley/libsteam_api.so \; 2>/dev/null || \
    echo "Warning: Could not find libsteam_api.so, creating placeholder" && \
    touch /data/Stardew/Stardew\ Valley/libsteam_api.so

# Create a note for the user about the Steam API files
RUN echo "If the game fails to launch, you may need to manually add the Steam API files to the container." > /data/STEAM_API_NOTE.txt

COPY ["docker/config.user.json", "/data/Stardew/Stardew Valley/smapi-internal/"] 

RUN chmod +x /data/Stardew/Stardew\ Valley/StardewValley && \
    chmod -R 777 /data/Stardew/ && \
    chown -R 1000:1000 /data/Stardew

RUN rm "/data/Stardew/Stardew Valley/Content/XACT/Wave Bank.xwb" "/data/Stardew/Stardew Valley/Content/XACT/Wave Bank(1.4).xwb"

COPY ["docker/mods", "/data/Stardew/Stardew Valley/Mods/"]
RUN chmod -R 777 /data/Stardew/Stardew\ Valley/Mods

COPY --from=build-stage /app/game-daemon /opt/game-daemon
RUN chmod +x /opt/game-daemon

COPY docker/docker-entrypoint.sh /startapp.sh