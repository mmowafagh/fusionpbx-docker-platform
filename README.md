# FusionPBX Docker Platform with FreeSWITCH and Kamailio

A complete, copy/paste-oriented guide for building, understanding, operating, securing, and extending a Docker-based FusionPBX platform with FreeSWITCH, Kamailio, PostgreSQL, and Nginx.

![FusionPBX architecture](images/fusionpbx_architecture.png)

## Downloadable versions

- [PDF guide](docs/FusionPBX_Complete_Guide.pdf)
- [Editable DOCX guide](docs/FusionPBX_Complete_Guide.docx)

## Tested environment

- Ubuntu 24.04.4 LTS
- Docker Engine with Docker Compose plugin
- FusionPBX source pinned to commit `73b41f26e31ee122d74ebc6a6e69b89db8d7d561`
- PHP 8.2
- FreeSWITCH 1.10.12
- Sofia-SIP 1.13.17
- Kamailio 6.1.3
- PostgreSQL 17.10
- Nginx stable-alpine (1.30.4 observed in the reference lab)

---

**Complete Build, Architecture, Operations, Security, Troubleshooting, and Expansion Guide**

Environment documented: Ubuntu 24.04.4 LTS, Docker Compose, FusionPBX, FreeSWITCH 1.10.12, Kamailio 6.1.3, PostgreSQL 17.10, Nginx.

Document baseline: **11 August 2026**

Language level: **Basic technical English. Commands are written for copy and paste.**

> [!WARNING]
> **Secret values are not included.** Replace every value inside angle brackets or every `CHANGE_ME` value before use. Never commit the live `.env`, database dumps, SIP passwords, ESL passwords, private keys, recordings, or customer CDR data.

> [!IMPORTANT]
> **Guide profile.** This guide documents the working lab design exactly as it exists today, and separates that from future production hardening. The current running node is healthy, but a completely empty server cannot yet be recreated from Git alone because some FusionPBX and FreeSWITCH persistent state still lives under `volumes/`. V1 will close that gap with a tested manual, copy/paste installation procedure.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Tested Environment](#3-tested-environment)
4. [Important Limitations](#4-important-limitations)
5. [Placeholders and Naming](#5-placeholders-and-naming)
6. [Repository Layout](#6-repository-layout)
7. [Network and Host Preparation](#7-network-and-host-preparation)
8. [Install Docker Engine and Compose](#8-install-docker-engine-and-compose)
9. [Clone and Prepare the Project](#9-clone-and-prepare-the-project)
10. [Environment Configuration](#10-environment-configuration)
11. [Understand the Docker Compose Stack](#11-understand-the-docker-compose-stack)
12. [Build the FusionPBX Image](#12-build-the-fusionpbx-image)
13. [Build the FreeSWITCH Image](#13-build-the-freeswitch-image)
14. [Persistent State and Manual Installation Model](#14-persistent-state-and-manual-installation-model)
15. [Start the Platform](#15-start-the-platform)
16. [Validate the Core Platform](#16-validate-the-core-platform)
17. [FusionPBX Web UI Orientation](#17-fusionpbx-web-ui-orientation)
18. [Domains, Extensions, and Registrations](#18-domains-extensions-and-registrations)
19. [SIP Signalling and Media Flow](#19-sip-signalling-and-media-flow)
20. [FusionPBX Dynamic XML and FreeSWITCH](#20-fusionpbx-dynamic-xml-and-freeswitch)
21. [Kamailio SIP Edge](#21-kamailio-sip-edge)
22. [PostgreSQL](#22-postgresql)
23. [CDR Import Service](#23-cdr-import-service)
24. [Backup and Restore](#24-backup-and-restore)
25. [Daily Operations](#25-daily-operations)
26. [Troubleshooting](#26-troubleshooting)
27. [Security Hardening](#27-security-hardening)
28. [Production Readiness Checklist](#28-production-readiness-checklist)
29. [Current Tested State](#29-current-tested-state)
30. [Feature and Service Registry](#30-feature-and-service-registry)
31. [How to Add the Next Feature](#31-how-to-add-the-next-feature)
32. [Customer Deployment Profiles](#32-customer-deployment-profiles)
33. [Quick Command Reference](#33-quick-command-reference)
34. [Glossary](#34-glossary)
35. [Reference Configuration Map](#35-reference-configuration-map)

# 1. Project Overview

This project builds a modular PBX platform around FusionPBX and FreeSWITCH.

The design intentionally separates the jobs of the components:

| Component | Main job | Does not do in this design |
|---|---|---|
| FusionPBX | Web UI, PBX configuration, database-backed management | Does not process RTP media itself |
| FreeSWITCH | SIP registration/authentication, PBX execution, media/RTP, voicemail, conference, dialplan execution | Does not provide the administrator Web UI |
| Kamailio | SIP edge/proxy on port 5060 | Does not currently own subscriber authentication or registration storage |
| PostgreSQL | Stores FusionPBX configuration and CDR data | Is not published directly to the host |
| Nginx | Web frontend for FusionPBX | Does not handle SIP or RTP |
| CDR import timer | Imports XML CDR files into FusionPBX/PostgreSQL | Does not replace backup or monitoring |

## 1.1 Main goals

- Learn FusionPBX and SIP by understanding every layer, not only the Web UI.
- Keep the PBX components isolated enough to troubleshoot independently.
- Keep configuration and data persistent across container recreation.
- Make the platform reproducible and document every step.
- Add customer features one by one without losing the original working baseline.
- Keep a clear security checklist beside every new service.
- Eventually support multiple deployment profiles: basic PBX, SIP edge, call center, WebRTC, and HA.

## 1.2 Development method

Every new feature should follow this sequence:

```text
Understand the feature
        |
        v
Configure it in FusionPBX Web UI
        |
        v
Inspect the PostgreSQL change
        |
        v
Inspect generated FreeSWITCH XML/runtime
        |
        v
Trace SIP and RTP
        |
        v
Test expected behavior
        |
        v
Review security
        |
        v
Update this guide
        |
        v
Commit to Git
```

This is the core project rule.

# 2. Architecture

The reference lab uses one Ubuntu VM with all five main containers.

Reference host:

```text
Hostname: fusion-pbx
IPv4:    192.168.192.18/27
Gateway: 192.168.192.1
```

The IP above is only the tested lab value. A customer deployment must use its own addressing.

## 2.1 Logical service flow

```text
                         SIP Clients / Phones
                                |
                                | SIP TCP/UDP 5060
                                v
                       +------------------+
                       |     Kamailio     |
                       |    SIP Edge      |
                       +--------+---------+
                                |
                                | SIP UDP 5070
                                v
                       +------------------+
                       |    FreeSWITCH    |
                       | PBX / Media Core |
                       +-----+-------+----+
                             |       |
                       ESL   |       | Dynamic XML
                       8021  |       |
                             v       v
                       +------------------+
                       |    FusionPBX     |
                       | PHP 8.2 / FPM    |
                       +--------+---------+
                                |
                                | PostgreSQL 5432
                                v
                       +------------------+
                       |    PostgreSQL    |
                       +------------------+

Admin Browser -> Nginx :80 -> FusionPBX PHP-FPM :9000
```

## 2.2 Docker network map

Three Docker bridge networks are used for the Web/application/database path.

| Network | Subnet | Purpose |
|---|---|---|
| `fusion-frontend` | `172.30.10.0/24` | Nginx frontend |
| `fusion-backend` | `172.30.20.0/24` | Nginx to FusionPBX |
| `fusion-database` | `172.30.30.0/24` | FusionPBX to PostgreSQL |

Current addresses:

| Service | Network | Address |
|---|---|---|
| Nginx | frontend | `172.30.10.10` |
| Nginx | backend | `172.30.20.10` |
| FusionPBX | backend | `172.30.20.20` |
| FusionPBX | database | `172.30.30.20` |
| PostgreSQL | database | `172.30.30.10` |
| Kamailio | host networking | host IP |
| FreeSWITCH | host networking | host IP |

The database network is configured with:

```yaml
internal: true
```

This prevents PostgreSQL from receiving normal external Docker egress/ingress through that network and keeps the database isolated from the host's published ports.

## 2.3 Port matrix

| Source | Destination | Port | Protocol | Purpose |
|---|---|---:|---|---|
| Admin network | Nginx | 80 | TCP | Current FusionPBX Web UI |
| SIP client network | Kamailio | 5060 | TCP/UDP | SIP edge |
| Kamailio | FreeSWITCH internal | 5070 | UDP | Current forwarded SIP signalling |
| Trusted SIP/provider networks | FreeSWITCH external | 5080 | TCP/UDP | External Sofia profile when used |
| WebRTC clients | FreeSWITCH | 5066 | TCP | SIP WebSocket |
| WebRTC clients | FreeSWITCH | 7443 | TCP | Secure WebSocket |
| FusionPBX/admin tooling | FreeSWITCH | 8021 | TCP | Event Socket / ESL |
| RTP peers | FreeSWITCH | 16384-16484 | UDP | RTP media |
| FusionPBX | PostgreSQL | 5432 | TCP | Database |
| Nginx | FusionPBX | 9000 | TCP | FastCGI/PHP-FPM |

TLS profile variables exist for:

```text
internal TLS: 5071
external TLS: 5081
```

TLS is not enabled in the current baseline.

# 3. Tested Environment

| Item | Reference value |
|---|---|
| Hypervisor | VMware |
| Operating system | Ubuntu 24.04.4 LTS |
| Kernel observed | 6.8.0-137-generic |
| Architecture | x86-64 |
| Docker Compose project | `fusion-platform` |
| FusionPBX image | `fusion-fusionpbx:1.0.2` |
| FusionPBX source commit | `73b41f26e31ee122d74ebc6a6e69b89db8d7d561` |
| PHP | 8.2 |
| FreeSWITCH | 1.10.12 |
| FreeSWITCH image | `fusion-freeswitch:1.0.0` |
| Sofia-SIP | 1.13.17 |
| Kamailio | 6.1.3 |
| PostgreSQL | 17.10 |
| Nginx | stable-alpine; 1.30.4 observed |

All five platform containers were healthy in the captured baseline.

# 4. Important Limitations

> [!WARNING]
> **Fresh Git-only installation is not complete yet.** The current working host contains important FusionPBX and FreeSWITCH state under `volumes/`. An empty clone does not yet recreate every one of those files automatically.

> [!WARNING]
> **The reference host IP is still embedded in multiple runtime/configuration locations.** Changing only `HOST_IP` in `.env` does not yet rewrite the FusionPBX domain, Kamailio listen/forward addresses, or every generated FreeSWITCH/FusionPBX setting.

> [!WARNING]
> **The current Web UI is HTTP only.** This is a lab state. Customer deployments should use HTTPS and secure cookies.

> [!WARNING]
> **FreeSWITCH ESL currently listens on `0.0.0.0:8021`.** It is protected by an ACL and password, but production should restrict network reachability more tightly.

> [!WARNING]
> **Kamailio currently accepts broad RFC1918 source networks.** This is useful in a lab but too broad for many customer deployments.

> [!WARNING]
> **The FusionPBX PostgreSQL role is currently highly privileged.** A production least-privilege review is still required.

> [!WARNING]
> **No SIP trunk/gateway is configured yet.** The current baseline is focused on the platform foundation and local test extensions.

> [!NOTE]
> These limitations are not hidden defects in the documentation. They are tracked engineering work. The guide will be updated when each item is solved and tested.

# 5. Placeholders and Naming

Replace placeholders before using commands in another environment.

| Placeholder | Meaning |
|---|---|
| `<PBX_HOST_IP>` | Customer/server IPv4 address used by Kamailio and FreeSWITCH |
| `<PBX_HOSTNAME>` | Server hostname |
| `<ADMIN_NETWORK>` | Network allowed to administer Web/SSH/ESL as appropriate |
| `<SIP_CLIENT_NETWORK>` | Endpoint network allowed to reach the SIP edge |
| `<POSTGRES_PASSWORD>` | FusionPBX PostgreSQL password |
| `<FREESWITCH_ESL_PASSWORD>` | FreeSWITCH Event Socket password |
| `<FUSIONPBX_ADMIN_PASSWORD>` | FusionPBX administrator password |
| `<REPOSITORY_URL>` | Git repository URL |
| `<PBX_FQDN>` | Future production Web/SIP hostname, for example `pbx.example.com` |
| `<SIP_PROVIDER_IP>` | Trusted SIP provider address when a trunk is added |

Reference lab values:

```text
<PBX_HOST_IP>       = 192.168.192.18
<PBX_HOSTNAME>      = fusion-pbx
FRONTEND_SUBNET     = 172.30.10.0/24
BACKEND_SUBNET      = 172.30.20.0/24
DATABASE_SUBNET     = 172.30.30.0/24
```

> [!NOTE]
> Shell commands are normally run by a sudo-capable administrator on the Docker host. Commands beginning with `docker exec` run inside the named container.

# 6. Repository Layout

The reference project root is:

```text
/opt/fusion-platform
```

Current top-level structure:

```text
fusion-platform/
├── .env
├── docker-compose.yml
├── config/
│   ├── freeswitch/
│   │   └── Dockerfile
│   ├── fusionpbx/
│   │   ├── Dockerfile
│   │   └── FUSIONPBX_SOURCE.lock
│   ├── kamailio/
│   │   └── kamailio.cfg
│   ├── nginx/
│   │   └── default.conf
│   └── postgres/
│       └── postgresql.conf
├── volumes/
├── logs/
├── backups/
├── systemd/
├── docs/
└── images/
```

Recommended Git-visible documentation structure:

```text
README.md
SECURITY.md
.gitignore
.env.example

docs/
├── FusionPBX_Complete_Guide.pdf
└── FusionPBX_Complete_Guide.docx

images/
└── fusionpbx_architecture.png
```

Do not blindly commit `volumes/`. Some subdirectories contain real runtime data and secrets.

# 7. Network and Host Preparation

## 7.1 Set the hostname

Example:

```bash
sudo hostnamectl set-hostname <PBX_HOSTNAME>
hostnamectl
```

Reference lab:

```bash
sudo hostnamectl set-hostname fusion-pbx
```

## 7.2 Configure a static IP

The exact Netplan file depends on the NIC name and customer network.

First inspect:

```bash
ip -br address
ip route
ls -l /etc/netplan
```

Example only:

```yaml
network:
  version: 2
  ethernets:
    ens160:
      addresses:
        - "<PBX_HOST_IP>/<PREFIX>"
      nameservers:
        addresses:
          - <DNS_SERVER>
      routes:
        - to: default
          via: <DEFAULT_GATEWAY>
```

Validate before applying:

```bash
sudo netplan generate
sudo netplan try
```

When working remotely, `netplan try` is safer than blindly applying an untested network change.

## 7.3 Validate time

```bash
timedatectl
```

Correct time is important for logs, CDR timestamps, TLS certificates, and troubleshooting.

# 8. Install Docker Engine and Compose

The reference platform uses Docker Engine and the Docker Compose plugin.

The following is the normal Ubuntu repository method. For air-gapped/customer environments, use the organization's approved package mirror instead.

## 8.1 Install repository prerequisites

```bash
sudo apt update
sudo apt install -y ca-certificates curl git openssl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## 8.2 Add Docker repository

```bash
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

## 8.3 Install Docker packages

```bash
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Enable/start Docker:

```bash
sudo systemctl enable --now docker
```

Validate:

```bash
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

> [!SECURITY]
> Membership in the `docker` group effectively grants root-level control of the host. The reference commands use `sudo docker` where appropriate instead of assuming every administrator must be in the `docker` group.

# 9. Clone and Prepare the Project

## 9.1 Clone

```bash
sudo mkdir -p /opt
cd /opt
sudo git clone <REPOSITORY_URL> fusion-platform
sudo chown -R "$USER":"$USER" /opt/fusion-platform
cd /opt/fusion-platform
```

If the project is already cloned:

```bash
cd /opt/fusion-platform
git status
```

## 9.2 Create `.env`

```bash
cp .env.example .env
chmod 600 .env
```

Generate independent secrets:

```bash
openssl rand -hex 32
openssl rand -hex 32
openssl rand -base64 32
```

Use separate values for PostgreSQL, FreeSWITCH ESL, and FusionPBX administrator credentials.

# 10. Environment Configuration

Example `.env.example`:

```dotenv
PROJECT_NAME=fusion-platform

# Host
HOST_IP=<PBX_HOST_IP>
HOST_NAME=<PBX_HOSTNAME>

# Docker networks
FRONTEND_SUBNET=172.30.10.0/24
BACKEND_SUBNET=172.30.20.0/24
DATABASE_SUBNET=172.30.30.0/24

# PostgreSQL
POSTGRES_DB=fusionpbx
POSTGRES_USER=fusionpbx
POSTGRES_PASSWORD=CHANGE_ME

# FusionPBX administrator
FUSIONPBX_ADMIN_USER=admin
FUSIONPBX_ADMIN_PASSWORD=CHANGE_ME

# SIP/RTP
SIP_PORT=5060
SIP_TLS_PORT=5061
RTP_START_PORT=16384
RTP_END_PORT=16484

# FreeSWITCH
FREESWITCH_IMAGE=fusion-freeswitch:1.0.0
FREESWITCH_CONTAINER=fusion-freeswitch
FREESWITCH_ESL_PORT=8021
FREESWITCH_ESL_PASSWORD=CHANGE_ME
FREESWITCH_HOST=<PBX_HOST_IP>
FREESWITCH_SIP_PORT=5070

# FusionPBX
FUSIONPBX_IMAGE=fusion-fusionpbx:1.0.2
FUSIONPBX_CONTAINER=fusion-fusionpbx
FUSIONPBX_BACKEND_IP=172.30.20.20
FUSIONPBX_DATABASE_IP=172.30.30.20

# Nginx
NGINX_IMAGE=nginx:stable-alpine
NGINX_CONTAINER=fusion-nginx
NGINX_FRONTEND_IP=172.30.10.10
NGINX_BACKEND_IP=172.30.20.10
HTTP_PORT=80

TZ=Asia/Tehran
```

Validate that Compose can parse it:

```bash
sudo docker compose config >/tmp/fusion-compose-rendered.yml
less /tmp/fusion-compose-rendered.yml
```

> [!WARNING]
> `docker compose config` resolves environment values. Do not publish the rendered output because it may contain live secrets.

## 10.1 Current IP templating limitation

The reference deployment still has `192.168.192.18` in persistent PBX configuration and Kamailio configuration. Before a truly generic customer installer exists, changing `.env` alone is not enough.

When preparing a new customer instance, audit all references before startup:

```bash
grep -Rni --exclude-dir=.git --exclude=.env \
  '192\.168\.192\.18' .
```

For a new deployment, update every deployment-specific IP and setting consistently using the manual steps in this guide.

# 11. Understand the Docker Compose Stack

Docker Compose is the orchestration layer for this project.

Instead of manually running five long `docker run` commands, `docker-compose.yml` defines:

- service images/builds;
- container names;
- environment variables;
- health checks;
- startup dependencies;
- bind mounts;
- Docker networks;
- static container IPs;
- host networking for SIP/media services;
- restart policies;
- log rotation options.

## 11.1 Services

Current services:

```text
postgres
freeswitch
fusionpbx
kamailio
nginx
```

## 11.2 Startup dependency flow

```text
PostgreSQL ----+
               |
FreeSWITCH ----+--> FusionPBX --> Nginx
       |
       +-----------> Kamailio
```

`depends_on` uses service health where applicable.

## 11.3 Why the networks are separated

Web exposure should not automatically expose the database.

```text
Browser
   |
fusion-frontend
   |
 Nginx
   |
fusion-backend
   |
FusionPBX
   |
fusion-database (internal)
   |
PostgreSQL
```

## 11.4 Why Kamailio and FreeSWITCH use host networking

SIP and RTP involve many ports, addresses inside SDP, NAT behavior, and packet tracing.

The current lab chooses:

```yaml
network_mode: host
```

for Kamailio and FreeSWITCH so that their SIP/RTP listeners bind directly to the server address.

This simplifies the lab but makes the **host firewall** a major security control.

# 12. Build the FusionPBX Image

The FusionPBX image is custom-built from a pinned source commit.

Source lock:

```text
config/fusionpbx/FUSIONPBX_SOURCE.lock
```

Current contents conceptually:

```text
FUSIONPBX_REPOSITORY=https://github.com/fusionpbx/fusionpbx.git
FUSIONPBX_BRANCH=master
FUSIONPBX_COMMIT=73b41f26e31ee122d74ebc6a6e69b89db8d7d561
```

Load the values:

```bash
cd /opt/fusion-platform
set -a
. ./config/fusionpbx/FUSIONPBX_SOURCE.lock
set +a
```

Build:

```bash
sudo docker build \
  --build-arg FUSIONPBX_REPOSITORY="$FUSIONPBX_REPOSITORY" \
  --build-arg FUSIONPBX_COMMIT="$FUSIONPBX_COMMIT" \
  -t fusion-fusionpbx:1.0.2 \
  ./config/fusionpbx
```

Verify image label:

```bash
sudo docker image inspect fusion-fusionpbx:1.0.2 \
  --format '{{index .Config.Labels "org.opencontainers.image.revision"}}'
```

Expected reference revision:

```text
73b41f26e31ee122d74ebc6a6e69b89db8d7d561
```

## 12.1 What is inside the FusionPBX image

The Dockerfile currently provides:

- Debian 12 slim base;
- PHP 8.2 CLI/FPM;
- PostgreSQL PHP extension;
- SQLite, cURL, XML, GD, mbstring, LDAP, IMAP, ZIP, Intl, SOAP, BCMath, OPcache;
- pinned FusionPBX source;
- PHP-FPM on `0.0.0.0:9000`;
- non-root `www-data` runtime.

The container itself is not the only source of state because `/var/www/fusionpbx` and `/etc/fusionpbx` are bind-mounted in the current deployment.

# 13. Build the FreeSWITCH Image

Current FreeSWITCH image:

```text
fusion-freeswitch:1.0.0
```

The Dockerfile compiles:

```text
FreeSWITCH 1.10.12
Sofia-SIP 1.13.17
SpanDSP
```

Build through Compose:

```bash
cd /opt/fusion-platform
sudo docker compose build freeswitch
```

Verify:

```bash
sudo docker image inspect fusion-freeswitch:1.0.0 >/dev/null
```

The selected module set includes PBX features such as:

```text
mod_callcenter
mod_commands
mod_conference
mod_curl
mod_db
mod_directory
mod_dptools
mod_fifo
mod_hash
mod_voicemail
mod_sofia
mod_event_socket
mod_lua
mod_pgsql
mod_dialplan_xml
mod_xml_cdr
mod_local_stream
mod_opus
```

## 13.1 Active vs vanilla configuration

This is one of the most important troubleshooting lessons from the build.

The image contains a vanilla tree:

```text
/usr/local/freeswitch/conf
```

but the **running deployment does not use that tree**.

Runtime `conf_dir` is:

```text
/usr/local/freeswitch/etc/freeswitch
```

which is backed by:

```text
/opt/fusion-platform/volumes/freeswitch/conf
```

The same host directory is also mounted as:

```text
/etc/freeswitch
```

Do not edit `/usr/local/freeswitch/conf` and expect the running PBX to change.

# 14. Persistent State and Manual Installation Model

Containers are disposable. PBX state is not.

Current persistent directories include:

```text
volumes/
├── postgres/
├── fusionpbx/
│   ├── www/
│   ├── config/
│   └── cache/
├── freeswitch/
│   ├── conf/
│   ├── db/
│   ├── scripts/
│   └── storage/
├── recordings/
└── sounds/
```

## 14.1 Existing reference node

The existing reference node already has these directories populated. On that node, the normal operational commands remain:

```bash
cd /opt/fusion-platform
sudo docker compose config
sudo docker compose ps
```

## 14.2 Fresh installation philosophy

This project intentionally does **not** use a one-command installer. The V1 guide is designed as a manual, copy/paste procedure so an administrator can see which file is created, what it contains, and why it is required.

The target installation flow is:

```text
prepare Ubuntu host
        ↓
install Docker Engine and Compose
        ↓
create /opt/fusion-platform
        ↓
create .env
        ↓
create docker-compose.yml
        ↓
create Dockerfiles and service configuration
        ↓
create persistent directories
        ↓
populate FusionPBX source and configuration
        ↓
populate FreeSWITCH configuration and Lua scripts
        ↓
initialize PostgreSQL
        ↓
start the containers
        ↓
configure FusionPBX through the Web UI
        ↓
validate SIP, RTP and CDR
```

## 14.3 Why a fresh clone is not yet enough

At the current baseline, a fresh clone alone is not sufficient because:

1. `volumes/fusionpbx/www` is a bind mount and must contain the pinned FusionPBX source before normal startup.
2. `volumes/fusionpbx/config` must contain the database and FreeSWITCH Event Socket settings used by FusionPBX.
3. `volumes/freeswitch/conf` must contain the active FreeSWITCH configuration.
4. `volumes/freeswitch/scripts` must contain the FusionPBX Lua resources used by dynamic XML.
5. Runtime database files, cache, recordings, voicemail, secrets and private TLS material must not be committed to Git.

These items will be documented as explicit manual installation steps before the project is tagged `v1.0.0`.

## 14.4 Persistent directories on a fresh host

The V1 guide will create the runtime paths explicitly, for example:

```bash
cd /opt/fusion-platform

sudo mkdir -p \
  volumes/postgres \
  volumes/fusionpbx/www \
  volumes/fusionpbx/config \
  volumes/fusionpbx/cache \
  volumes/freeswitch/conf \
  volumes/freeswitch/db \
  volumes/freeswitch/scripts \
  volumes/freeswitch/storage \
  volumes/recordings \
  volumes/sounds \
  logs/freeswitch \
  logs/postgres
```

Creating the directories is only the first step; the required source/configuration content must then be placed in them using the documented commands.

## 14.5 FusionPBX source

The current Compose design mounts:

```text
./volumes/fusionpbx/www -> /var/www/fusionpbx
```

The reference FusionPBX source revision is pinned to:

```text
73b41f26e31ee122d74ebc6a6e69b89db8d7d561
```

The final V1 guide will contain the exact manual commands used to place that source in `volumes/fusionpbx/www`.

## 14.6 FreeSWITCH configuration and Lua resources

The active FreeSWITCH configuration on the reference node is mounted from:

```text
volumes/freeswitch/conf
```

The FusionPBX Lua resources used for dynamic XML are mounted from:

```text
volumes/freeswitch/scripts
```

The final V1 guide will document how those files are obtained and which deployment-specific values must be changed before startup.

## 14.7 Runtime data stays out of Git

Do not commit live runtime data such as:

```text
.env
volumes/postgres/
volumes/freeswitch/db/
volumes/freeswitch/storage/
volumes/fusionpbx/cache/
volumes/recordings/
logs/
backups/
```

Do not commit live passwords, database dumps, voicemail, call recordings or private certificates.

## 14.8 V1 acceptance requirement

The project will only be tagged `v1.0.0` after a clean Ubuntu host has been built using the README alone and the following path succeeds:

```text
manual installation
        ↓
FusionPBX Web UI login
        ↓
create extensions
        ↓
register endpoints
        ↓
internal call
        ↓
two-way RTP
        ↓
CDR verification
        ↓
PASS
```

Until then, the repository is a documented working baseline rather than the final V1 release.

# 15. Start the Platform

On the current populated node:

```bash
cd /opt/fusion-platform
sudo docker compose config >/dev/null
sudo docker compose up -d
sudo docker compose ps
```

Follow startup:

```bash
watch -n 2 'sudo docker compose ps'
```

Inspect logs if a service remains unhealthy:

```bash
sudo docker compose logs --tail=200 postgres
sudo docker compose logs --tail=200 freeswitch
sudo docker compose logs --tail=200 fusionpbx
sudo docker compose logs --tail=200 kamailio
sudo docker compose logs --tail=200 nginx
```

# 16. Validate the Core Platform

Do not stop at `docker compose ps`. Validate each layer.

## 16.1 Container health

```bash
sudo docker compose ps
```

Expected platform containers:

```text
fusion-postgres
fusion-freeswitch
fusion-fusionpbx
fusion-kamailio
fusion-nginx
```

## 16.2 Host listeners

```bash
sudo ss -lntup
```

Reference listeners include:

```text
0.0.0.0:80               nginx/docker-proxy
192.168.192.18:5060       kamailio TCP/UDP
192.168.192.18:5070       freeswitch TCP/UDP
192.168.192.18:5080       freeswitch TCP/UDP
192.168.192.18:5066       freeswitch TCP
192.168.192.18:7443       freeswitch TCP
0.0.0.0:8021              freeswitch TCP
```

## 16.3 PostgreSQL

```bash
sudo docker exec fusion-postgres \
  pg_isready -U fusionpbx -d fusionpbx
```

## 16.4 Nginx

```bash
sudo docker exec fusion-nginx nginx -t
```

Optional HTTP check from the host:

```bash
curl -I http://127.0.0.1/
```

## 16.5 Kamailio

Version:

```bash
sudo docker exec fusion-kamailio kamailio -v
```

Config check:

```bash
sudo docker exec fusion-kamailio kamailio -c
```

## 16.6 FreeSWITCH Event Socket

Load `.env` into the current shell:

```bash
cd /opt/fusion-platform
set -a
. ./.env
set +a
```

Use explicit Event Socket parameters:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'status'
```

Sofia status:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'sofia status'
```

Current IPv4 profiles should be running on:

```text
internal  -> 192.168.192.18:5070
external  -> 192.168.192.18:5080
```

## 16.7 Verify active configuration directory

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'global_getvar conf_dir'
```

Reference result:

```text
/usr/local/freeswitch/etc/freeswitch
```

# 17. FusionPBX Web UI Orientation

The FusionPBX Web UI is the main administrator interface.

Current access in the lab:

```text
http://192.168.192.18/
```

For production this must become HTTPS on a proper management hostname.

Important areas to learn first:

| Web UI concept | What it controls |
|---|---|
| Domains | Tenant/PBX namespace |
| Users | Web/admin/user identities |
| Extensions | SIP endpoints/accounts and extension behavior |
| Registrations | Currently registered SIP endpoints |
| SIP Profiles | FreeSWITCH Sofia listener/profile definitions |
| Gateways | SIP trunk/provider connections |
| Destinations | Incoming DID destinations |
| Dialplans | Call-routing rules |
| Ring Groups | Ring multiple extensions |
| IVR Menus | Interactive voice menus |
| Voicemails | Mailboxes and messages |
| Call Center | Queues and agents |
| CDR | Call detail records |
| Advanced > Variables | Important system/SIP variables |
| Advanced > Default Settings | Global defaults |

## 17.1 Recommended learning order

```text
Domain
  -> Extension
  -> Registration
  -> Internal call
  -> Dialplan
  -> Voicemail
  -> Ring group
  -> IVR
  -> Gateway/trunk
  -> Outbound route
  -> Inbound DID
  -> Call recording
  -> Call center
  -> TLS/SRTP/WebRTC
```

The project documentation will expand in this same order.

# 18. Domains, Extensions, and Registrations

Current database state:

```text
Domain:     192.168.192.18
Extensions: 1001, 1002, 1003
Gateways:   0
Dialplans:  87
```

Current extensions:

| Extension | Caller ID name | Caller ID number | Enabled |
|---|---|---|---|
| 1001 | Test 1001 | 1001 | yes |
| 1002 | Test 1002 | 1002 | yes |
| 1003 | Test 1003 | 1003 | yes |

At the captured baseline there were no registered endpoints yet.

## 18.1 Check registrations from CLI

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'show registrations'
```

## 18.2 First functional milestone

The next test is:

```text
Softphone A -> extension 1001
Softphone B -> extension 1002

REGISTER both
       |
       v
Call 1001 -> 1002
       |
       v
Verify signalling
       |
       v
Verify two-way RTP
       |
       v
Verify CDR
```

# 19. SIP Signalling and Media Flow

A PBX call has two major planes.

## 19.1 SIP signalling

Typical registration:

```text
Phone
  |
  | REGISTER
  v
Kamailio :5060
  |
  v
FreeSWITCH internal :5070
  |
  | directory lookup/auth
  v
FusionPBX Lua XML handler / database
```

Typical call setup:

```text
INVITE
100 Trying
180 Ringing
200 OK
ACK
```

Call teardown:

```text
BYE
200 OK
```

## 19.2 SDP and RTP

SIP messages contain SDP that negotiates media addresses, ports, and codecs.

FreeSWITCH uses the configured RTP range:

```text
16384-16484/UDP
```

Therefore:

> SIP can work while audio fails.

When troubleshooting one-way/no audio, inspect SDP and RTP separately from SIP routing.

## 19.3 Useful capture tool

Install `sngrep` on a lab/troubleshooting host when appropriate:

```bash
sudo apt update
sudo apt install -y sngrep
sudo sngrep
```

For deeper packet capture:

```bash
sudo tcpdump -ni any port 5060 or port 5070 or portrange 16384-16484
```

Be careful when capturing production SIP because packets may contain credentials, phone numbers, and call metadata.

# 20. FusionPBX Dynamic XML and FreeSWITCH

This deployment uses FusionPBX's Lua XML handler path.

Runtime checks confirmed:

```text
mod_lua      = true
mod_xml_curl = false
```

`lua.conf.xml` contains the equivalent of:

```xml
<param name="script-directory" value="$${script_dir}/?.lua"/>
<param name="xml-handler-script" value="app.lua xml_handler"/>
<param name="xml-handler-bindings" value="configuration,dialplan,directory,languages"/>
```

## 20.1 Effective data flow

```text
FreeSWITCH asks for XML
        |
        v
mod_lua
        |
        v
app.lua xml_handler
        |
        v
FusionPBX Lua resources
        |
        +--> cache
        |
        +--> PostgreSQL
        |
        v
generated XML_STRING
        |
        v
FreeSWITCH parses and uses XML
```

This is why creating an extension in FusionPBX is not the same as manually writing a static XML user file.

## 20.2 Bindings

Current handler bindings cover:

```text
configuration
dialplan
directory
languages
```

Examples:

- `directory` is involved in SIP user lookup/authentication;
- `dialplan` supplies call-routing rules;
- `configuration` can generate module configuration such as Sofia-related XML;
- `languages` supplies language/phrase data where applicable.

## 20.3 Script locations

Active script directory observed:

```text
/usr/local/freeswitch/share/freeswitch/scripts
```

Important files include:

```text
app.lua
app/xml_handler/index.lua
app/xml_handler/resources/scripts/directory/directory.lua
app/xml_handler/resources/scripts/dialplan/dialplan.lua
app/xml_handler/resources/scripts/configuration/sofia.conf.lua
```

# 21. Kamailio SIP Edge

Kamailio currently listens on:

```text
192.168.192.18:5060 UDP
192.168.192.18:5060 TCP
```

The current config performs:

- `force_rport()`;
- Max-Forwards protection;
- SIP sanity checks;
- local `OPTIONS` response;
- CANCEL handling;
- transaction/retransmission handling;
- in-dialog loose routing;
- source-network checks;
- Record-Route for selected methods;
- forwarding to FreeSWITCH internal port 5070.

Current forwarding target:

```text
sip:192.168.192.18:5070;transport=udp
```

## 21.1 Current trust policy

Current accepted client address families are broad private ranges:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

This must be narrowed for real customer deployments.

## 21.2 Kamailio is not the registrar today

Do not assume Kamailio owns registration state.

Current architecture keeps registration/PBX logic in FreeSWITCH/FusionPBX.

Future designs may add dispatcher/load-balancing, topology hiding, authentication, rate limiting, or multi-node routing, but those are not part of the tested baseline yet.

# 22. PostgreSQL

Current database service:

```text
postgres:17.10
```

Database:

```text
fusionpbx
```

Persistent data:

```text
/opt/fusion-platform/volumes/postgres
```

The database container is only on the internal `fusion-database` network.

## 22.1 Current basic tuning

The current lab configuration uses small initial values such as:

```text
max_connections       = 100
shared_buffers        = 256MB
effective_cache_size  = 768MB
maintenance_work_mem  = 64MB
work_mem              = 4MB
```

These are lab values, not universal production recommendations.

## 22.2 Inspect FusionPBX objects

Domain:

```bash
sudo docker exec fusion-postgres sh -c '
psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c \
"SELECT domain_uuid, domain_name, domain_enabled FROM v_domains ORDER BY domain_name;"
'
```

Extensions:

```bash
sudo docker exec fusion-postgres sh -c '
psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c \
"SELECT extension, effective_caller_id_name, effective_caller_id_number, enabled FROM v_extensions ORDER BY extension;"
'
```

Gateways:

```bash
sudo docker exec fusion-postgres sh -c '
psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c \
"SELECT gateway, proxy, register, enabled FROM v_gateways ORDER BY gateway;"
'
```

> [!WARNING]
> Do not modify FusionPBX tables manually unless you fully understand the application schema and cache/update implications. Use SQL mostly for learning, validation, reporting, and troubleshooting.

# 23. CDR Import Service

The current platform imports FusionPBX XML CDR files through a host systemd timer.

The repository should keep the unit files under:

```text
systemd/fusion-cdr-import.service
systemd/fusion-cdr-import.timer
```

## 23.1 Service

```ini
[Unit]
Description=Import FusionPBX XML CDR files into PostgreSQL
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
ExecStart=/usr/bin/docker exec -u www-data fusion-fusionpbx php /var/www/fusionpbx/app/xml_cdr/xml_cdr_import.php 500
Nice=10
```

## 23.2 Timer

```ini
[Unit]
Description=Run FusionPBX CDR importer every minute

[Timer]
OnBootSec=1min
OnUnitActiveSec=1min
AccuracySec=10s
Persistent=true
Unit=fusion-cdr-import.service

[Install]
WantedBy=timers.target
```

## 23.3 Install the units

From project root:

```bash
sudo install -m 0644 \
  systemd/fusion-cdr-import.service \
  /etc/systemd/system/fusion-cdr-import.service

sudo install -m 0644 \
  systemd/fusion-cdr-import.timer \
  /etc/systemd/system/fusion-cdr-import.timer

sudo systemctl daemon-reload
sudo systemctl enable --now fusion-cdr-import.timer
```

Validate:

```bash
systemctl status fusion-cdr-import.timer --no-pager
systemctl list-timers fusion-cdr-import.timer
```

Inspect importer runs:

```bash
journalctl -u fusion-cdr-import.service --since today
```

# 24. Backup and Restore

A golden baseline backup was created during the initial build.

The captured backup directory contained items including:

```text
SHA256SUMS
docker-compose-ps.txt
docker-images.txt
fusion-cdr-import.service
fusion-cdr-import.timer
fusion-platform-configs.tar.gz
fusionpbx.dump
```

This is a good pattern: capture both **data** and enough **metadata** to understand what was running.

## 24.1 What needs backup

At minimum:

```text
PostgreSQL database
FusionPBX config
FreeSWITCH config
FusionPBX/FreeSWITCH scripts
recordings
voicemail/storage
custom sounds
systemd helper units
TLS certificates when added
repository revision
```

## 24.2 PostgreSQL logical backup

Example:

```bash
mkdir -p backups/manual

sudo docker exec fusion-postgres \
  pg_dump -U fusionpbx -Fc fusionpbx \
  > backups/manual/fusionpbx-$(date +%Y%m%d-%H%M%S).dump
```

Restrict permissions:

```bash
chmod 600 backups/manual/*.dump
```

Do not commit dumps to public Git.

## 24.3 Configuration archive

Example:

```bash
tar -C /opt/fusion-platform \
  -czf /tmp/fusion-platform-configs-$(date +%Y%m%d-%H%M%S).tar.gz \
  docker-compose.yml \
  config \
  systemd \
  volumes/fusionpbx/config \
  volumes/freeswitch/conf \
  volumes/freeswitch/scripts
```

> [!WARNING]
> That archive may contain secrets. Store it in protected backup storage, not Git.

## 24.4 Restore testing

A backup is not proven until restore is tested.

Future production acceptance must include a clean restore drill onto another host.

# 25. Daily Operations

## 25.1 Show platform status

```bash
cd /opt/fusion-platform
sudo docker compose ps
```

## 25.2 Show resource usage

```bash
sudo docker stats --no-stream
```

## 25.3 Tail all platform logs

```bash
sudo docker compose logs -f --tail=100
```

## 25.4 Restart one service

```bash
sudo docker compose restart fusionpbx
```

Examples:

```bash
sudo docker compose restart kamailio
sudo docker compose restart freeswitch
```

Do not restart FreeSWITCH during active customer calls without an approved maintenance window.

## 25.5 Validate after configuration changes

Kamailio:

```bash
sudo docker exec fusion-kamailio kamailio -c
```

Nginx:

```bash
sudo docker exec fusion-nginx nginx -t
```

FreeSWITCH:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'status'
```

## 25.6 Update repository safely

Before pull:

```bash
git status
```

If clean:

```bash
git pull --ff-only
```

Always review changes before restarting customer services.

# 26. Troubleshooting

## 26.1 `fs_cli` shows `Error Connecting []`

This was observed when `fs_cli` was run with its defaults.

Do not assume the local default socket/password matches this deployment.

Use explicit values:

```bash
set -a
. /opt/fusion-platform/.env
set +a

sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'status'
```

## 26.2 `fs_cli: not found` under `sh -lc`

Use the absolute binary path:

```text
/usr/local/freeswitch/bin/fs_cli
```

A login shell can replace/reset the image's PATH.

## 26.3 FreeSWITCH config edit has no effect

Check active config directory:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'global_getvar conf_dir'
```

Current expected result:

```text
/usr/local/freeswitch/etc/freeswitch
```

Do not edit the inactive vanilla tree by mistake.

## 26.4 Web UI is reachable but SIP registration fails

Check in order:

```text
1. Does the phone send REGISTER to <PBX_HOST_IP>:5060?
2. Does Kamailio receive it?
3. Does Kamailio proxy it to :5070?
4. Does FreeSWITCH internal profile receive it?
5. Does the requested FusionPBX domain exist?
6. Does the extension exist and is it enabled?
7. Does dynamic directory XML contain the user?
8. Is the password correct?
```

Useful logs:

```bash
sudo docker logs --tail=300 fusion-kamailio
sudo docker logs --tail=500 fusion-freeswitch
```

## 26.5 Call rings but there is no audio

Check:

```text
SDP c= address
SDP m= audio port
RTP firewall
NAT
FreeSWITCH external_rtp_ip
codec overlap
one-way routing
```

Capture:

```bash
sudo tcpdump -ni any udp portrange 16384-16484
```

## 26.6 Nginx returns 502

Check FusionPBX PHP-FPM health:

```bash
sudo docker compose ps fusionpbx
sudo docker logs --tail=200 fusion-fusionpbx
```

Test backend reachability from Nginx:

```bash
sudo docker exec fusion-nginx \
  sh -c 'nc -zv fusionpbx 9000'
```

If `nc` is not available in the Nginx image, use a temporary diagnostic container on `fusion-backend` instead.

## 26.7 PostgreSQL errors

```bash
sudo docker compose ps postgres
sudo docker logs --tail=300 fusion-postgres
sudo docker exec fusion-postgres \
  pg_isready -U fusionpbx -d fusionpbx
```

## 26.8 CDR missing from Web UI

Check timer:

```bash
systemctl status fusion-cdr-import.timer --no-pager
```

Run importer manually:

```bash
sudo docker exec -u www-data fusion-fusionpbx \
  php /var/www/fusionpbx/app/xml_cdr/xml_cdr_import.php 500
```

Then inspect:

```bash
journalctl -u fusion-cdr-import.service -n 100 --no-pager
```

# 27. Security Hardening

The current reference environment is a lab baseline.

Production security must be designed intentionally.

## 27.1 Secret handling

Never commit:

```text
.env
PostgreSQL passwords
FusionPBX administrator passwords
extension/SIP passwords
ESL password
private TLS keys
raw database dumps
recordings
voicemail
customer CDR/log exports
```

Recommended `.env` permissions:

```bash
chmod 600 /opt/fusion-platform/.env
```

Before public push, search staged changes:

```bash
git diff --cached
```

Optional additional search:

```bash
git grep -nEi 'password|secret|token|private.?key|ClueCon' --cached
```

This is not a replacement for a real secret scanner.

## 27.2 Rotate the current lab credentials before production

Credentials used during lab construction have existed in diagnostic output and backups.

Before a customer deployment:

```text
rotate PostgreSQL password
rotate ESL password
set a new FusionPBX administrator password
rotate extension passwords
rotate SIP trunk credentials when added
issue new TLS keys/certificates
```

## 27.3 HTTPS for FusionPBX

Current state:

```text
HTTP :80 only
session.cookie_secure = false
```

Production target:

```text
HTTPS :443
HTTP redirect to HTTPS
valid certificate
session.cookie_secure = true
admin network restriction where possible
```

Do not publish a PBX administration interface directly to the Internet without a deliberate access policy.

## 27.4 Host firewall

Because Kamailio and FreeSWITCH use host networking, the host firewall is critical.

A customer rule set should be based on actual sources, not copied blindly.

Conceptual policy:

```text
SSH          allow only <ADMIN_NETWORK>
HTTPS        allow only management/user networks as required
Kamailio5060 allow only endpoint/provider networks as required
FreeSWITCH5070 block from untrusted networks
FreeSWITCH5080 allow only if the design needs it
ESL8021      allow only FusionPBX/admin automation sources
RTP          allow only required media peers/networks
PostgreSQL   not exposed on host
```

## 27.5 Kamailio hardening

Current config accepts all RFC1918 networks.

Production work should add/consider:

- exact trusted client/provider ACLs;
- rate limiting;
- SIP flood protection;
- malformed request rejection;
- scanner/brute-force handling;
- method filtering where appropriate;
- topology/security review before Internet exposure;
- TLS where required;
- logging that is useful without exposing unnecessary credentials.

## 27.6 FreeSWITCH ESL

Current configuration listens on `0.0.0.0:8021` and applies an RFC1918 ACL.

Production should reduce reachability to the minimum set of trusted hosts/subnets.

Do not expose ESL to the public Internet.

## 27.7 FreeSWITCH SIP profiles

The intended external edge is Kamailio.

Therefore evaluate whether FreeSWITCH ports `5070`, `5080`, `5066`, and `7443` need direct reachability from each customer network.

Do not expose every FreeSWITCH listener just because it exists.

## 27.8 Database privileges

The current FusionPBX role has broad PostgreSQL privileges in the lab.

Before production:

- identify the permissions FusionPBX actually needs;
- reduce role privileges where practical and supported;
- prevent host/public exposure of PostgreSQL;
- protect backups separately from the running database.

## 27.9 Recordings, voicemail, and CDR privacy

These are sensitive data.

Define per customer:

```text
who can listen/download
retention time
encryption at rest
backup location
legal/compliance requirements
deletion procedure
```

## 27.10 SIP TLS and SRTP

Future production profiles may enable:

```text
SIP TLS
WSS
SRTP
certificate renewal automation
```

Only enable and expose protocols that are actually supported by the provider/endpoints and tested end to end.

## 27.11 Container hardening backlog

Current services already use `no-new-privileges:true`.

Future review should cover:

```text
read-only root filesystems where practical
capability drops
CPU/memory/PID limits
image vulnerability scanning
version pinning
automated security updates/change control
logging limits
health-check quality
```

# 28. Production Readiness Checklist

Do not hand the current lab directly to a customer until the applicable items are complete.

## Repository / reproducibility

- [ ] Manual fresh installation tested on a clean Ubuntu VM
- [ ] All deployment-specific IPs and values documented consistently
- [ ] `.env.example` complete
- [ ] No live secrets in Git history
- [ ] FreeSWITCH/FusionPBX initial files documented separately from runtime state
- [ ] CDR systemd units documented and installed manually
- [ ] Upgrade procedure tested

## Web security

- [ ] HTTPS enabled
- [ ] Valid certificate installed
- [ ] HTTP redirected/disabled as designed
- [ ] Secure cookies enabled
- [ ] Admin access restricted
- [ ] Strong unique admin credentials

## SIP/media security

- [ ] Kamailio trust sources narrowed
- [ ] Rate limiting/scanner protections tested
- [ ] FreeSWITCH direct SIP exposure reviewed
- [ ] ESL access restricted
- [ ] RTP firewall rules explicit
- [ ] SIP TLS/SRTP decision documented

## Data

- [ ] PostgreSQL backup scheduled
- [ ] Restore tested
- [ ] Recordings/voicemail backup decision documented
- [ ] Backup encryption enabled where required
- [ ] Retention policy defined
- [ ] PostgreSQL privileges reviewed

## Operations

- [ ] Monitoring installed
- [ ] Alerts installed
- [ ] Disk/recording growth monitored
- [ ] SIP registration monitoring added
- [ ] Trunk/gateway monitoring added
- [ ] Certificate expiry monitoring added
- [ ] Runbook tested by another engineer

## Functional PBX

- [ ] Extension registration tested
- [ ] Internal calling tested
- [ ] DTMF tested
- [ ] Voicemail tested
- [ ] Ring group tested
- [ ] IVR tested
- [ ] Inbound route tested
- [ ] Outbound route tested
- [ ] Caller ID tested
- [ ] Recording tested if enabled
- [ ] Emergency-number behavior documented if applicable

# 29. Current Tested State

Baseline date:

```text
2026-08-11
```

## 29.1 Running services

```text
fusion-fusionpbx   healthy
fusion-nginx       healthy
fusion-kamailio    healthy
fusion-postgres    healthy
fusion-freeswitch  healthy
```

## 29.2 PBX objects

```text
Domain:             192.168.192.18 (enabled)
Extensions:         1001, 1002, 1003 (enabled)
SIP profiles:       internal, internal-ipv6, external, external-ipv6
Dialplans:          87
Gateways:           0
Registrations:      0 at capture time
Active calls:       0 at capture time
```

## 29.3 FreeSWITCH runtime

```text
Version:            1.10.12
local_ip_v4:        192.168.192.18
internal SIP:       5070
external SIP:       5080
internal TLS var:   5071
external TLS var:   5081
external_sip_ip:    192.168.192.18
external_rtp_ip:    192.168.192.18
active conf_dir:    /usr/local/freeswitch/etc/freeswitch
RTP configured:     16384-16484/UDP
mod_lua:            loaded
mod_xml_curl:       not loaded
```

## 29.4 Dynamic XML

```text
xml-handler-script:   app.lua xml_handler
xml-handler-bindings: configuration,dialplan,directory,languages
```

## 29.5 CDR

```text
fusion-cdr-import.timer: enabled and active
interval: about every minute
```

# 30. Feature and Service Registry

This section is the living index of everything added to the platform.

Update it in the same Git commit that adds a feature.

| Feature / service | State | Main component / note |
|---|---|---|
| FusionPBX Web UI | working | FusionPBX + Nginx; core |
| PostgreSQL database | working | PostgreSQL 17.10; core |
| FreeSWITCH PBX core | working | FreeSWITCH 1.10.12; core |
| Kamailio SIP edge | working | Kamailio 6.1.3; current SIP edge |
| Docker network segmentation | working | frontend/backend/internal DB networks |
| ESL integration | working | FusionPBX to FreeSWITCH :8021 |
| Lua dynamic XML | working | `app.lua xml_handler`; core |
| XML CDR importer | working | FusionPBX + systemd timer |
| Extensions 1001-1003 | created | test PBX objects |
| Endpoint registration | pending test | next milestone |
| Internal calls | pending test | next milestone |
| Voicemail | planned | optional customer feature |
| Ring groups | planned | optional customer feature |
| IVR | planned | optional customer feature |
| Call recording | planned | optional/customer-policy feature |
| SIP gateway/trunk | planned | customer/provider specific |
| Inbound DID routing | planned | customer/provider specific |
| Outbound routing | planned | customer/provider specific |
| Call center | planned | optional service profile |
| HTTPS | planned | production security requirement |
| SIP TLS/SRTP | planned | optional/production policy |
| Monitoring | planned | recommended production service |
| HA | future | enterprise profile |

# 31. How to Add the Next Feature

For every new component or FusionPBX feature, add a subsection using this template.

## Feature template

```text
Feature name:
Purpose:
Customer use case:
Dependencies:
Ports/protocols:
FusionPBX Web UI path:
PostgreSQL objects/tables:
FreeSWITCH modules/config:
Kamailio changes:
Docker changes:
Persistent files:
Secrets introduced:
Firewall changes:
Test plan:
Expected result:
Rollback:
Backup impact:
Monitoring impact:
Security notes:
```

## Git workflow example

```bash
git status

git add \
  docker-compose.yml \
  config/ \
  systemd/ \
  README.md \
  docs/ \
  images/

git diff --cached

git commit -m 'feat: add voicemail support'
```

When the PDF/DOCX guide is regenerated, commit them in the same change.

# 32. Customer Deployment Profiles

The final goal is not one rigid PBX for every customer.

The platform should support profiles.

## 32.1 Basic office PBX

```text
Nginx
FusionPBX
PostgreSQL
FreeSWITCH
extensions
voicemail
ring groups
```

Kamailio can remain part of the standard edge design even when the customer does not need advanced SIP routing.

## 32.2 SIP trunk PBX

```text
Basic PBX
+ Kamailio edge
+ SIP provider gateway
+ inbound DID routes
+ outbound routes
+ caller ID normalization
```

## 32.3 Call center

```text
SIP trunk PBX
+ queues
+ agents
+ recordings
+ reporting
+ supervisor operations
```

## 32.4 WebRTC

```text
PBX
+ HTTPS
+ WSS
+ SIP TLS as applicable
+ SRTP
+ browser/WebRTC client
```

## 32.5 Enterprise / HA

Future design may include:

```text
multiple Kamailio nodes
multiple FreeSWITCH nodes
HA/replicated PostgreSQL
shared/replicated media storage
load balancing
health checks
fencing/failover strategy
central monitoring
```

HA is intentionally not defined until the single-node platform is functionally complete and measurable.

# 33. Quick Command Reference

Load environment:

```bash
cd /opt/fusion-platform
set -a
. ./.env
set +a
```

Platform status:

```bash
sudo docker compose ps
```

Start:

```bash
sudo docker compose up -d
```

Stop containers without deleting persistent files:

```bash
sudo docker compose down
```

Logs:

```bash
sudo docker compose logs -f --tail=100
```

Host ports:

```bash
sudo ss -lntup
```

Kamailio config:

```bash
sudo docker exec fusion-kamailio kamailio -c
```

FreeSWITCH status:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'status'
```

FreeSWITCH profiles:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'sofia status'
```

Registrations:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'show registrations'
```

Gateways:

```bash
sudo docker exec fusion-freeswitch \
  /usr/local/freeswitch/bin/fs_cli \
  -H "$FREESWITCH_HOST" \
  -P "$FREESWITCH_ESL_PORT" \
  -p "$FREESWITCH_ESL_PASSWORD" \
  -x 'sofia status gateway'
```

PostgreSQL readiness:

```bash
sudo docker exec fusion-postgres \
  pg_isready -U fusionpbx -d fusionpbx
```

CDR timer:

```bash
systemctl status fusion-cdr-import.timer --no-pager
```

SIP trace:

```bash
sudo sngrep
```

RTP capture:

```bash
sudo tcpdump -ni any udp portrange 16384-16484
```

# 34. Glossary

**B2BUA** - Back-to-Back User Agent. FreeSWITCH acts as a full call endpoint on both call legs rather than only forwarding packets like a simple proxy.

**CDR** - Call Detail Record. Information about a completed/attempted call, timestamps, parties, duration, and related metadata.

**Dialplan** - Rules that decide what FreeSWITCH should do with a call.

**DID** - Direct Inward Dialing number. A public/provider number mapped to an internal PBX destination.

**ESL** - Event Socket Library/protocol used to control and query FreeSWITCH through `mod_event_socket`.

**Extension** - A PBX endpoint identity/number, usually associated with SIP authentication and user behavior.

**FusionPBX** - Web management application that stores and generates PBX configuration for FreeSWITCH.

**Gateway / SIP trunk** - A connection definition to a SIP provider or another PBX.

**Kamailio** - High-performance SIP server used here as the signalling edge/proxy.

**RTP** - Real-time Transport Protocol used for audio/media packets.

**SDP** - Session Description Protocol carried inside SIP to negotiate media addresses, ports, and codecs.

**SIP** - Session Initiation Protocol used to register endpoints and establish/modify/end calls.

**Sofia** - SIP stack/module used by FreeSWITCH (`mod_sofia`).

**SRTP** - Secure RTP, encrypted media transport.

**WSS** - WebSocket Secure; commonly required for browser/WebRTC SIP signalling.

**XML Handler** - A mechanism allowing FreeSWITCH configuration sections to be generated dynamically instead of read only from static XML files.

# 35. Reference Configuration Map

This section records where the current platform configuration lives.

## 35.1 Docker Compose

```text
/opt/fusion-platform/docker-compose.yml
```

## 35.2 Environment

```text
/opt/fusion-platform/.env
```

Never commit the live file.

## 35.3 Nginx

Host:

```text
/opt/fusion-platform/config/nginx/default.conf
```

Container:

```text
/etc/nginx/conf.d/default.conf
```

## 35.4 Kamailio

Host:

```text
/opt/fusion-platform/config/kamailio/kamailio.cfg
```

Container:

```text
/etc/kamailio/kamailio.cfg
```

## 35.5 PostgreSQL

Host configuration:

```text
/opt/fusion-platform/config/postgres/postgresql.conf
```

Persistent database:

```text
/opt/fusion-platform/volumes/postgres
```

## 35.6 FusionPBX

Web source persistent path:

```text
/opt/fusion-platform/volumes/fusionpbx/www
```

Application configuration:

```text
/opt/fusion-platform/volumes/fusionpbx/config
```

Cache:

```text
/opt/fusion-platform/volumes/fusionpbx/cache
```

Container `config.conf`:

```text
/etc/fusionpbx/config.conf
```

Current FusionPBX config points to:

```text
database host: fusion-postgres:5432
switch conf:   /etc/freeswitch
switch DB:     /var/lib/freeswitch/db
recordings:    /var/lib/freeswitch/recordings
storage:       /var/lib/freeswitch/storage
scripts:       /usr/share/freeswitch/scripts
ESL host:      reference PBX host IP
ESL port:      8021
```

## 35.7 FreeSWITCH

Host active config:

```text
/opt/fusion-platform/volumes/freeswitch/conf
```

Container active config:

```text
/usr/local/freeswitch/etc/freeswitch
```

Alternate mount to the same host data:

```text
/etc/freeswitch
```

Inactive vanilla image config:

```text
/usr/local/freeswitch/conf
```

Persistent data:

```text
/opt/fusion-platform/volumes/freeswitch/db
/opt/fusion-platform/volumes/freeswitch/storage
/opt/fusion-platform/volumes/freeswitch/scripts
/opt/fusion-platform/volumes/recordings
/opt/fusion-platform/volumes/sounds
```

## 35.8 Logs

```text
/opt/fusion-platform/logs/freeswitch
/opt/fusion-platform/logs/postgres
```

## 35.9 CDR systemd units

Repository:

```text
systemd/fusion-cdr-import.service
systemd/fusion-cdr-import.timer
```

Installed:

```text
/etc/systemd/system/fusion-cdr-import.service
/etc/systemd/system/fusion-cdr-import.timer
```

---

# Next Milestone

The next documented milestone is intentionally small and testable:

```text
Understand Domain + Extension + Registration
              |
              v
Register extension 1001
              |
              v
Register extension 1002
              |
              v
Call 1001 -> 1002
              |
              v
Trace REGISTER / INVITE / SDP / RTP
              |
              v
Verify CDR
              |
              v
Add the tested procedure to this README/PDF
```

Once that works, the platform moves to voicemail, ring groups, IVR, and then SIP provider/gateway routing.

# References

The implementation should be checked against primary vendor documentation when versions or security behavior change:

- Docker Engine documentation: `https://docs.docker.com/engine/`
- FusionPBX documentation: `https://docs.fusionpbx.com/`
- FreeSWITCH documentation: `https://developer.signalwire.com/freeswitch/`
- Kamailio documentation: `https://www.kamailio.org/wikidocs/`

---

**Project documentation rule:** when a service, plugin, module, route, security control, or operational procedure changes, update this guide in the same Git commit.
