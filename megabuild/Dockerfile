# Build GHDL separately to avoid adding GNAT to the final image.
FROM ubuntu:focal AS ghdl-builder

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential gnat git \
        ca-certificates zlib1g-dev && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN git clone https://github.com/ghdl/ghdl.git
WORKDIR /src/ghdl

# Default to the revision pinned by mega65-core.
ARG GHDL_REV=522dc4317646b4c2be81360086bc1297c23d53b9
RUN git checkout "$GHDL_REV"

RUN ./configure --prefix=/opt/ghdl && \
    make -j8 && \
    make install

FROM ubuntu:focal

# install build dependecies
USER root
ARG DEBIAN_FRONTEND=noninteractive
ARG TZ=Etc/UTC
#RUN sed -i -e 's/http:\/\/archive\.ubuntu\.com\/ubuntu\//http:\/\/de.archive.ubuntu.com\/ubuntu\//' /etc/apt/sources.list \
RUN apt update \
 && apt install -y wget \
 && wget https://cli.github.com/packages/githubcli-archive-keyring.gpg -O /usr/share/keyrings/githubcli-archive-keyring.gpg \
 && chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" > /etc/apt/sources.list.d/github-cli.list \
 && apt update \
 && apt install -y build-essential pkg-config git gh wget python3 sshpass unzip imagemagick locales p7zip-full \
                   libusb-1.0-0-dev libgif-dev libpng-dev libgtest-dev libgmock-dev libreadline-dev libtinfo5 \
                   libcairo2-dev gettext-base bsdiff python3-requests python3-paramiko python-is-python3 \
                   zlib1g libgcc-s1 \
 && apt clean -y \
 && sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
 && locale-gen \
 && useradd -u 1000 -d /home/mega -s /bin/bash -m mega \
 && mkdir -p /home/mega/.ssh /home/mega/.Xilinx/Vivado /home/mega/assets \
 && chown -R mega:mega /home/mega/.ssh /home/mega/.Xilinx /home/mega/assets \
 && chmod 2700 /home/mega/.ssh

COPY --chown=mega:mega --chmod=600 mega_known_hosts /home/mega/.ssh/known_hosts
COPY --chown=mega:mega 910828.BIN /home/mega/assets/910828.BIN
COPY --chown=mega:mega Vivado_init.tcl /home/mega/.Xilinx/Vivado/Vivado_init.tcl
COPY filehost-upload /usr/local/bin/filehost-upload
COPY exomizer-3.1.2.7z /tmp

# build and install exomizer
RUN cd /tmp \
 && 7z x exomizer-3.1.2.7z \
 && cd exomizer-3.1.2/src \
 && make \
 && cp exomizer /usr/local/bin \
 && cd \
 && rm -rf /tmp/exomizer-3.12 \
 && chmod 755 /usr/local/bin/exomizer /usr/local/bin/filehost-upload

## build and install cc65 MASTER
ARG CC65_VERSION=unknown
RUN cd /tmp \
 && git clone https://github.com/cc65/cc65.git \
 && cd cc65 \
 && git checkout 79018fd424bcf64533f82a19167f25b5fc02d1de \
 && make PREFIX=/usr -j 8 \
 && make PREFIX=/usr install \
 && cd \
 && rm -rf /tmp/cc65

## build and install mega65-tools needed on server
ARG M65TOOLS_VERSION=unknown
RUN cd /tmp \
 && git clone --depth 1 --branch development https://github.com/MEGA65/mega65-tools.git \
 && cd mega65-tools \
 && make DO_SMU=1 USE_LOCAL_CC65=1 bin/romdiff bin/bit2core bin/bit2mcs bin/coretool \
 && cp bin/romdiff bin/bit2core bin/bit2mcs bin/coretool /usr/local/bin \
 && cd \
 && rm -rf /tmp/mega65-tools \
 && chmod 755 /usr/local/bin/romdiff /usr/local/bin/bit2core /usr/local/bin/bit2mcs

## build and install bsa
ARG BSA_VERSION=unknown
RUN cd /tmp \
 && git clone --depth 1 https://github.com/MEGA65/BSA.git \
 && cd BSA \
 && gcc -o /usr/local/bin/bsa bsa.c \
 && cd \
 && rm -rf /tmp/BSA \
 && chmod 755 /usr/local/bin/bsa

## Install the prebuilt GHDL distribution
COPY --from=ghdl-builder /opt/ghdl /opt/ghdl
ENV PATH="/opt/ghdl/bin:${PATH}"
RUN ghdl --version

USER root

