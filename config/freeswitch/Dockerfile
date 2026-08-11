FROM debian:12-slim AS builder

ARG DEBIAN_FRONTEND=noninteractive
ARG FREESWITCH_VERSION=v1.10.12
ARG SOFIA_SIP_VERSION=v1.13.17
ARG BUILD_JOBS=2

ENV PKG_CONFIG_PATH="/usr/local/lib/pkgconfig:/usr/local/lib/x86_64-linux-gnu/pkgconfig:/usr/lib/x86_64-linux-gnu/pkgconfig"
ENV LD_LIBRARY_PATH="/usr/local/lib"

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    git \
    build-essential \
    autoconf \
    automake \
    libtool \
    libtool-bin \
    pkg-config \
    cmake \
    bison \
    yasm \
    nasm \
    libssl-dev \
    libcurl4-openssl-dev \
    libpcre3-dev \
    libspeex-dev \
    libspeexdsp-dev \
    libedit-dev \
    libsqlite3-dev \
    libldns-dev \
    libsndfile1-dev \
    libopus-dev \
    liblua5.2-dev \
    libjpeg-dev \
    libpq-dev \
    libtiff-dev \
    libxml2-dev \
    zlib1g-dev \
    uuid-dev \
    libncurses-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src

# Build Sofia-SIP, the SIP stack used by mod_sofia.
RUN git clone \
      --depth 1 \
      --branch "${SOFIA_SIP_VERSION}" \
      https://github.com/freeswitch/sofia-sip.git \
      /usr/src/sofia-sip \
    && cd /usr/src/sofia-sip \
    && ./bootstrap.sh \
    && ./configure \
         --prefix=/usr/local \
         --with-pic \
         --with-glib=no \
         --without-doxygen \
         --disable-stun \
    && make -j"${BUILD_JOBS}" \
    && make install \
    && ldconfig

# Build SpanDSP 3.x, required by the FreeSWITCH core.
RUN git clone \
      --depth 1 \
      https://github.com/freeswitch/spandsp.git \
      /usr/src/spandsp \
    && cd /usr/src/spandsp \
    && ./bootstrap.sh \
    && ./configure \
         --prefix=/usr/local \
         --with-pic \
    && make -j"${BUILD_JOBS}" \
    && make install \
    && ldconfig

# Download the pinned FreeSWITCH release.
RUN git clone \
      --depth 1 \
      --branch "${FREESWITCH_VERSION}" \
      https://github.com/signalwire/freeswitch.git \
      /usr/src/freeswitch

WORKDIR /usr/src/freeswitch

RUN ./bootstrap.sh -j

# Build only the modules needed for the PBX/FusionPBX platform.
RUN printf '%s\n' \
    'applications/mod_callcenter' \
    'applications/mod_commands' \
    'applications/mod_conference' \
    'applications/mod_curl' \
    'applications/mod_db' \
    'applications/mod_directory' \
    'applications/mod_dptools' \
    'applications/mod_expr' \
    'applications/mod_fifo' \
    'applications/mod_hash' \
    'applications/mod_httapi' \
    'applications/mod_valet_parking' \
    'applications/mod_voicemail' \
    'codecs/mod_b64' \
    'codecs/mod_opus' \
    'databases/mod_pgsql' \
    'dialplans/mod_dialplan_xml' \
    'endpoints/mod_loopback' \
    'endpoints/mod_sofia' \
    'event_handlers/mod_cdr_csv' \
    'event_handlers/mod_cdr_sqlite' \
    'event_handlers/mod_event_socket' \
    'formats/mod_local_stream' \
    'formats/mod_native_file' \
    'formats/mod_sndfile' \
    'formats/mod_tone_stream' \
    'languages/mod_lua' \
    'loggers/mod_console' \
    'loggers/mod_logfile' \
    'say/mod_say_en' \
    'xml_int/mod_xml_cdr' \
    'xml_int/mod_xml_curl' \
    > modules.conf

RUN ./configure \
      --prefix=/usr/local/freeswitch \
      --enable-core-pgsql-support

RUN make -j"${BUILD_JOBS}" \
    && make install

# Install the pinned FreeSWITCH vanilla configuration explicitly.
RUN test -f /usr/src/freeswitch/conf/vanilla/freeswitch.xml \
    && mkdir -p /usr/local/freeswitch/conf \
    && cp -a /usr/src/freeswitch/conf/vanilla/. /usr/local/freeswitch/conf/ \
    && test -f /usr/local/freeswitch/conf/freeswitch.xml

# Record exact source revisions inside the resulting image.
RUN mkdir -p /usr/local/freeswitch/share/fusion-build \
    && git -C /usr/src/freeswitch rev-parse HEAD \
       > /usr/local/freeswitch/share/fusion-build/freeswitch.commit \
    && git -C /usr/src/sofia-sip rev-parse HEAD \
       > /usr/local/freeswitch/share/fusion-build/sofia-sip.commit \
    && git -C /usr/src/spandsp rev-parse HEAD \
       > /usr/local/freeswitch/share/fusion-build/spandsp.commit

FROM debian:12-slim

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libssl3 \
    libcurl4 \
    libpcre3 \
    libspeex1 \
    libspeexdsp1 \
    libedit2 \
    libsqlite3-0 \
    libldns3 \
    libsndfile1 \
    libopus0 \
    liblua5.2-0 \
    libjpeg62-turbo \
    libpq5 \
    libtiff6 \
    libxml2 \
    zlib1g \
    libuuid1 \
    libncurses6 \
    procps \
    iproute2 \
    net-tools \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd --system --gid 1000 freeswitch \
    && useradd \
       --system \
       --uid 1000 \
       --gid freeswitch \
       --home-dir /usr/local/freeswitch \
       --shell /usr/sbin/nologin \
       freeswitch

# Copy FreeSWITCH plus the compiled Sofia-SIP and SpanDSP libraries.
COPY --from=builder /usr/local/ /usr/local/

RUN echo '/usr/local/lib' \
      > /etc/ld.so.conf.d/fusion-freeswitch.conf \
    && ldconfig \
    && mkdir -p \
       /usr/local/freeswitch/log \
       /usr/local/freeswitch/db \
       /usr/local/freeswitch/recordings \
       /usr/local/freeswitch/storage \
       /usr/local/freeswitch/sounds \
    && chown -R freeswitch:freeswitch /usr/local/freeswitch

ENV PATH="/usr/local/freeswitch/bin:${PATH}"
ENV LD_LIBRARY_PATH="/usr/local/lib"

USER freeswitch

WORKDIR /usr/local/freeswitch

ENTRYPOINT ["/usr/local/freeswitch/bin/freeswitch"]
CMD ["-nonat", "-nf"]
