FROM ubuntu:24.04

# Prevent interactive prompts during apt installations
ENV DEBIAN_FRONTEND=noninteractive

# 1. Install all dependencies (Now includes Quartus GUI & XCB libraries)
RUN apt-get update && apt-get install -y \
    curl \
    xz-utils \
    sudo \
    git \
    usbutils \
    udev \
    libx11-6 \
    libxext6 \
    libxft2 \
    libxrender1 \
    libxtst6 \
    libxi6 \
    libdbus-1-3 \
    libfontconfig1 \
    libglib2.0-0 \
    libncurses6 \
    libncursesw6 \
    libtinfo6 \
    lsb-release \
    build-essential \
    locales \
    language-pack-en-base \
    libnsl2 \
    libsm6 \
    libice6 \
    libx11-xcb1 \
    libxcb-xinerama0 \
    libxcb-icccm4 \
    libxcb-image0 \
    libxcb-keysyms1 \
    libxcb-render-util0 \
    libxcb-xkb1 \
    libxkbcommon-x11-0 \
    google-perftools \
    && rm -rf /var/lib/apt/lists/*

# 2. Set up locales (crucial for Nix and Vivado/Quartus)
RUN locale-gen en_US.UTF-8 && update-locale
ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8

# 3. Create a non-root user for VS Code
ARG USERNAME=devuser
ARG USER_UID=1000
ARG USER_GID=$USER_UID

# Free up UID 1000 just in case the base image includes the default 'ubuntu' user
RUN userdel -r ubuntu || true

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m -s /bin/bash $USERNAME \
    && echo "$USERNAME ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# 4. Global Nix Configuration
RUN mkdir -p /etc/nix && \
    echo "experimental-features = nix-command flakes" >> /etc/nix/nix.conf && \
    echo "connect-timeout = 360" >> /etc/nix/nix.conf

# Switch to our devuser for the rest of the setup
USER $USERNAME
ENV USER=$USERNAME

# 5. Install Nix (Single-user installation scoped to the devuser)
RUN curl -L https://nixos.org/nix/install | sh -s -- --no-daemon

# 6. Configure Environment Variables for Nix
ENV NIX_SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
ENV PATH="/home/$USERNAME/.nix-profile/bin:${PATH}"

# Source Nix profile automatically
# RUN echo ". /home/$USERNAME/.nix-profile/etc/profile.d/nix.sh" >> /home/$USERNAME/.bashrc
# RUN echo 'if [ -f "/home/$USERNAME/.nix-profile/etc/profile.d/nix.sh" ]; then . "/home/$USERNAME/.nix-profile/etc/profile.d/nix.sh"; fi' >> /home/$USERNAME/.bashrc

RUN echo '# Nix environment setup' >> /home/devuser/.bashrc && \
    echo 'if [ -d "/nix/var/nix/profiles/default" ]; then' >> /home/devuser/.bashrc && \
    echo '    ln -sfn /nix/var/nix/profiles/default "$HOME/.nix-profile"' >> /home/devuser/.bashrc && \
    echo 'fi' >> /home/devuser/.bashrc && \
    echo 'if [ -f "$HOME/.nix-profile/etc/profile.d/nix.sh" ]; then' >> /home/devuser/.bashrc && \
    echo '    . "$HOME/.nix-profile/etc/profile.d/nix.sh"' >> /home/devuser/.bashrc && \
    echo 'fi' >> /home/devuser/.bashrc

# Compile the fake library exactly as before
RUN mkdir -p /home/$USERNAME/.quartus_fix && \
    echo 'void* udev_new();' > /tmp/dummy_udev.c && \
    gcc -shared -fPIC /tmp/dummy_udev.c -o /home/$USERNAME/.quartus_fix/libudev.so.1 && \
    rm /tmp/dummy_udev.c

# Create a wrapper script so ONLY Quartus uses the dummy library
RUN sudo bash -c 'echo -e "#!/bin/bash\n\
export LD_LIBRARY_PATH=\"/home/devuser/.quartus_fix:\$LD_LIBRARY_PATH\"\n\
export QT_X11_NO_MITSHM=1\n\
exec /opt/tools/Intel/intelFPGA_pro/25.1/quartus/bin/quartus \"\$@\"" > /usr/local/bin/quartus' && \
    sudo chmod +x /usr/local/bin/quartus

# Ensure the wrapper script gets called before the real binary
ENV PATH="/usr/local/bin:/opt/tools/Intel/intelFPGA_pro/25.1/quartus/bin:${PATH}"
