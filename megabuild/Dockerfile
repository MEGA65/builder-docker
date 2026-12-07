#
# Prebuild stage for compiling extra tools not available as packages
#
FROM ubuntu:focal AS prebuild

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential gnat git p7zip-full python3 \
        ca-certificates zlib1g-dev wget && \
    rm -rf /var/lib/apt/lists/*

## Build and install exomizer
COPY exomizer-3.1.2.7z /tmp
WORKDIR /src
RUN 7z x /tmp/exomizer-3.1.2.7z
WORKDIR exomizer-3.1.2/src
RUN make && \
    cp exomizer /usr/local/bin && \
    chmod 755 /usr/local/bin/exomizer

## Build and install cc65 MASTER
ARG CC65_VERSION=unknown
ARG CC65_REV=79018fd424bcf64533f82a19167f25b5fc02d1de
WORKDIR /src
RUN git clone https://github.com/cc65/cc65.git
WORKDIR cc65
RUN git checkout $CC65_REV && \
    make PREFIX=/opt/cc65 -j 8 && \
    make PREFIX=/opt/cc65 install

## Build and install mega65-tools needed on server
ARG M65TOOLS_VERSION=unknown
WORKDIR /src
RUN git clone --depth 1 --branch development https://github.com/MEGA65/mega65-tools.git
WORKDIR mega65-tools
RUN make DO_SMU=1 USE_LOCAL_CC65=1 bin/romdiff bin/coretool && \
    cp bin/romdiff bin/coretool /usr/local/bin && \
    chmod 755 /usr/local/bin/romdiff

## Build and install bsa
ARG BSA_VERSION=unknown
WORKDIR /src
RUN git clone --depth 1 https://github.com/MEGA65/BSA.git
WORKDIR BSA
RUN gcc -o /usr/local/bin/bsa bsa.c && \
    chmod 755 /usr/local/bin/bsa

# Build GHDL needed for simulation testing
WORKDIR /src
RUN git clone https://github.com/ghdl/ghdl.git
WORKDIR /src/ghdl
# Default to the revision pinned by mega65-core.
ARG GHDL_REV=522dc4317646b4c2be81360086bc1297c23d53b9
RUN git checkout $GHDL_REV
RUN ./configure --prefix=/opt/ghdl && \
    make -j8 && \
    make install

#
# Main megabuild docker image starts here
#
FROM ubuntu:focal AS main

# Install build dependecies
USER root
ARG DEBIAN_FRONTEND=noninteractive
ARG TZ=Etc/UTC
RUN apt update && \
    apt install -y wget &&\
    wget https://cli.github.com/packages/githubcli-archive-keyring.gpg -O /usr/share/keyrings/githubcli-archive-keyring.gpg && \
    chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" > /etc/apt/sources.list.d/github-cli.list && \
    apt update && \
    apt install -y build-essential pkg-config git gh wget python3 sshpass unzip imagemagick locales p7zip-full \
                   libusb-1.0-0-dev libgif-dev libpng-dev libgtest-dev libgmock-dev libreadline-dev libtinfo5 \
                   libcairo2-dev gettext-base bsdiff python3-requests python3-paramiko python-is-python3 \
                   zlib1g libgcc-s1 && \
    apt clean -y && \
    sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    locale-gen && \
    useradd -u 1000 -d /home/mega -s /bin/bash -m mega && \
    mkdir -p /home/mega/.ssh /home/mega/.Xilinx/Vivado /home/mega/assets && \
    chown -R mega:mega /home/mega/.ssh /home/mega/.Xilinx /home/mega/assets && \
    chmod 2700 /home/mega/.ssh

# Copy files from distribution
COPY --chown=mega:mega --chmod=600 mega_known_hosts /home/mega/.ssh/known_hosts
COPY --chown=mega:mega 910828.BIN /home/mega/assets/910828.BIN
COPY --chown=mega:mega Vivado_init.tcl /home/mega/.Xilinx/Vivado/Vivado_init.tcl
COPY --chmod=755 filehost-upload /usr/local/bin/filehost-upload

# Copy files from prebuild stage to final image
COPY --from=prebuild /opt/cc65 /opt/cc65
COPY --from=prebuild /usr/local/bin/exomizer /usr/local/bin/exomizer
COPY --from=prebuild /usr/local/bin/romdiff /usr/local/bin/romdiff
COPY --from=prebuild /usr/local/bin/coretool /usr/local/bin/coretool
COPY --from=prebuild /usr/local/bin/bsa /usr/local/bin/bsa
COPY --from=prebuild /opt/ghdl /opt/ghdl

# Add extra tool paths to PATH ENV
ENV PATH="/opt/ghdl/bin:/opt/cc65/bin:${PATH}"

# Quick test of pre-build tools
# exomizer, romdiff and bsa have non zero return codes without files,
# so don't call those
RUN cc65 --version
RUN coretool --version
RUN ghdl --version

USER root

