# Dev Container

This directory contains the development container setup for the DSO Wavefront Sensor project.

## Option 1: VS Code Dev Container (recommended)

Install the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension, then open the project and run **Dev Containers: Reopen in Container** from the Command Palette (`Ctrl+Shift+P`).

VS Code will build the image and configure everything automatically using `devcontainer.json`.

## Option 2: Manual Podman / Docker

### 1. Build the image

```bash
podman build -t dso-docker-env:latest .devcontainer/
```

### 2. Create a named network (first time only)

```bash
podman network create fpga-net
```

### 3. Allow X11 display forwarding (first time per session)

```bash
touch /tmp/.docker.xauth
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f /tmp/.docker.xauth nmerge -
```

### 4. Run the container

```bash
podman run -it --rm \
  --privileged \
  --userns=keep-id \
  --hostname=broekheurne \
  --network=fpga-net \
  --mac-address=00:E0:4C:42:12:38 \
  --device=/dev/bus/usb \
  -e DISPLAY=$DISPLAY \
  -e XAUTHORITY=/tmp/.docker.xauth \
  -e QUARTUS_ROOTDIR=/opt/tools/Intel/intelFPGA_pro/25.1/quartus \
  -e LM_LICENSE_FILE=/opt/tools/Intel/intelFPGA_pro/broekheurne_License.dat \
  -e SALT_LICENSE_SERVER=/opt/tools/Intel/intelFPGA_pro/broekheurne_License.dat \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v /tmp/.docker.xauth:/tmp/.docker.xauth \
  -v /opt/tools/Intel/intelFPGA_pro:/opt/tools/Intel/intelFPGA_pro:ro \
  -v $(pwd):/workspaces/dso-wavefront-sensor \
  -v cabal-cache:/home/devuser/.cabal \
  -v ghc-cache:/home/devuser/.ghc \
  -v nix-store:/nix \
  -w /workspaces/dso-wavefront-sensor \
  dso-docker-env:latest \
  /bin/bash
```

> Replace `$(pwd)` with the absolute path to the repository root if you are not running the command from there.

### Docker

The same commands work with `docker` — replace `podman` with `docker` and drop `--userns=keep-id`.



export PATH="/opt/tools/Intel/intelFPGA_pro/25.1/quartus/bin:$PATH"
