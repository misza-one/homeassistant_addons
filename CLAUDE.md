# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Home Assistant add-ons repository containing the **ZeroTier Gateway** add-on, which enables Home Assistant to connect to a ZeroTier network and function as a gateway for local network access.

## Project Structure

```
homeassistant_addons/
├── zerotier-gateway/              # Main add-on directory
│   ├── config.yaml                # Add-on configuration and metadata
│   ├── Dockerfile                 # Multi-arch Docker image build
│   ├── README.md                  # User-facing documentation
│   ├── DOCS.md                    # Detailed setup and troubleshooting guide
│   ├── CHANGELOG.md               # Version history
│   ├── translations/              # UI translations
│   └── rootfs/                    # Container filesystem overlay
│       ├── etc/
│       │   ├── cont-init.d/       # Initialization scripts (run once at startup)
│       │   │   ├── 00-init-system.sh      # System setup, creates config.json
│       │   │   └── 01-setup-zerotier.sh   # ZeroTier configuration
│       │   └── services.d/        # Long-running services (managed by s6-overlay)
│       │       ├── zerotier/run           # ZeroTier daemon service
│       │       └── gateway/run            # Gateway management service
│       └── usr/bin/               # Utility scripts
│           ├── zerotier-setup.sh          # Network join and IP detection
│           ├── gateway-manager.sh         # Main gateway logic and iptables setup
│           ├── gateway-monitor.sh         # Connectivity monitoring
│           └── gateway-debug.sh           # Diagnostic information
├── .github/workflows/
│   └── build.yml                  # Multi-arch Docker image build pipeline
├── repository.yaml                # Add-on repository metadata
└── README.md                      # Repository overview
```

## Architecture

### Init System (s6-overlay)

The add-on uses **s6-overlay**, a process supervisor for containers:

1. **Initialization Phase** (`cont-init.d/` scripts run sequentially):
   - `00-init-system.sh`: Creates directories, validates configuration, generates `/tmp/zerotier-gateway/config.json`
   - `01-setup-zerotier.sh`: Configures ZeroTier auth token if provided

2. **Service Phase** (`services.d/` services run concurrently):
   - `zerotier/run`: Starts ZeroTier daemon in foreground (`zerotier-one -U -p9993`)
   - `gateway/run`: Starts gateway manager after 10s delay

### Data Flow

1. User configures add-on via Home Assistant UI (network_id, local_subnet, etc.)
2. Init scripts validate config and create `/tmp/zerotier-gateway/config.json`
3. ZeroTier service starts and persists identity to `/data/zerotier-one`
4. Gateway service calls `zerotier-setup.sh` to join network
5. `zerotier-setup.sh` extracts IP/device info and writes `/tmp/zerotier-gateway/network.json`
6. `gateway-manager.sh` reads network.json and configures iptables NAT/forwarding rules
7. `gateway-monitor.sh` continuously checks connectivity every 10 seconds

### Key Technical Details

- **Persistent Identity**: ZeroTier data stored in `/data/zerotier-one`, symlinked from `/var/lib/zerotier-one`
- **Config Exchange**: Init scripts use `config.json` and `network.json` in `/tmp/zerotier-gateway/` to pass data between components
- **Network Detection**: Parses `zerotier-cli listnetworks` output with regex to extract IP addresses and device names (e.g., `zt1234abcd`)
- **Gateway NAT**: Uses iptables MASQUERADE and FORWARD rules to route traffic between ZeroTier subnet and local network
- **Privileged Mode**: Requires NET_ADMIN, SYS_ADMIN, SYS_MODULE capabilities and host_network for iptables and routing

## Build System

### Docker Image Build

The add-on builds **ZeroTier from source** (v1.14.2) for maximum compatibility:

```dockerfile
# Dockerfile builds differently per architecture
- amd64 and aarch64: Full ZeroTier build from GitHub source
- Other architectures: Placeholder script (not yet supported)
```

Build process:
1. Installs build dependencies (gcc, g++, rust, cargo)
2. Clones ZeroTier repository (tag 1.14.2)
3. Compiles with `make -j$(nproc) one`
4. Installs binary and cleans up build deps

### GitHub Actions Workflow

`.github/workflows/build.yml` builds on push to main:

- **Matrix build** for all architectures: aarch64, amd64, armhf, armv7, i386
- Uses QEMU and Docker Buildx for cross-compilation
- Pushes images to `ghcr.io/misza-one/zerotier-gateway-{arch}:latest` and versioned tags
- Version extracted from `config.yaml` using: `grep -E "^version:" config.yaml`

## Common Development Commands

### Testing the Add-on Locally

```bash
# Build Docker image for your architecture
cd zerotier-gateway
docker build \
  --build-arg BUILD_FROM=ghcr.io/home-assistant/amd64-base:3.19 \
  --build-arg BUILD_ARCH=amd64 \
  --build-arg BUILD_VERSION=dev \
  -t zerotier-gateway-dev .

# Run with necessary privileges
docker run --rm -it \
  --privileged \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_ADMIN \
  --device /dev/net/tun:/dev/net/tun:rwm \
  -e NETWORK_ID="your_network_id_here" \
  -e LOCAL_SUBNET="192.168.1.0/24" \
  zerotier-gateway-dev
```

### Trigger GitHub Actions Build

```bash
# Commit version bump and push to main
cd zerotier-gateway
# Edit version in config.yaml
git add config.yaml CHANGELOG.md
git commit -m "Release vX.Y.Z"
git push origin main
# GitHub Actions will build and push all architectures
```

### Debugging Add-on in Home Assistant

```bash
# View add-on logs
ha addons logs zerotier_gateway

# Access add-on container shell
docker exec -it addon_local_zerotier_gateway bash

# Check ZeroTier status
zerotier-cli info
zerotier-cli listnetworks

# View gateway configuration
cat /tmp/zerotier-gateway/config.json
cat /tmp/zerotier-gateway/network.json

# Check iptables rules
iptables -t nat -L -n -v
iptables -L FORWARD -n -v

# Run debug script
/usr/bin/gateway-debug.sh
```

## Configuration Schema

The `config.yaml` defines the add-on's configuration interface:

```yaml
options:
  network_id: ""              # 16-character ZeroTier network ID (required)
  local_subnet: "192.168.1.0/24"  # Local network CIDR
  auth_token: ""              # ZeroTier API token (optional)
  enable_gateway: true        # Enable gateway functionality
  auto_authorize: false       # Auto-authorize via API
  log_level: "info"           # Log verbosity

schema:
  network_id: "str"           # Required string
  local_subnet: "str"
  auth_token: "str?"          # Optional string
  enable_gateway: "bool"
  auto_authorize: "bool"
  log_level: "list(trace|debug|info|warn|error|fatal)?"
```

## Important Development Notes

### Version Bumping

When releasing a new version:
1. Update version in `zerotier-gateway/config.yaml`
2. Add changelog entry to `zerotier-gateway/CHANGELOG.md`
3. Update any relevant documentation
4. Commit and push to main - GitHub Actions will build and publish

### Bashio Library

Scripts use Home Assistant's `bashio` library for configuration and logging:
- `bashio::config 'key'` - Read configuration values
- `bashio::log.info "message"` - Structured logging
- `bashio::exit.nok "error"` - Exit with error
- Scripts must use shebang: `#!/usr/bin/with-contenv bashio`

### Multi-Architecture Considerations

- Only amd64 and aarch64 have full ZeroTier support (compiled from source)
- Other architectures get placeholder scripts in the Dockerfile
- Test changes on both architectures when possible
- Build times vary significantly (aarch64 builds are slower due to emulation)

### Networking Requirements

The add-on requires specific Home Assistant configuration:
- `host_network: true` - Uses host network stack for routing
- `host_pid: true` - Access to host process info
- `privileged: NET_ADMIN, SYS_ADMIN, SYS_MODULE` - Required for iptables and network management
- `devices: /dev/net/tun` - TUN device for ZeroTier
- `apparmor: false` - Disabled due to advanced network operations

### Gateway Setup Dependencies

For gateway functionality to work, users must configure:
1. **ZeroTier Central route**: Destination = local_subnet, Via = ZeroTier IP
2. **Router static route**: Destination = ZeroTier subnet, Gateway = Home Assistant local IP

Without both routes, gateway functionality will fail. The add-on displays detailed instructions in logs after setup.
