# Welcome to the Michibiki Wiki

Michibiki (導き) is a vendor-neutral CLI and interactive TUI for configuring, managing, troubleshooting, and monitoring network infrastructure across:
- **OPNsense** (REST API)
- **MikroTik RouterOS v7** (REST API)
- **OpenWrt** (ubus / JSON-RPC)
- **VyOS** (HTTP API)
- **pfSense** (REST / SSH)
- **FRRouting** (vtysh)

## Architecture Overview

Michibiki is built following **Domain-Driven Design (DDD) Ports & Adapters** architecture:
- **`internal/port/`**: Pure SPI inbound and outbound ports (`DevicePort`, `InterfacePort`, `RoutingPort`, `SecurityPort`, `ServicesPort`, `ConfigPort`, `IPAMPort`, `TokenStorePort`, `ProviderPort`).
- **`internal/domain/`**: Pure business domain models and aggregates (`DeviceOverview`, `InterfaceOverview`, `RoutingOverview`, etc.).
- **`internal/handler/`**: Driving application handlers organized into modular domains (`auth`, `network`, `session`) with separated DTOs and models.
- **`pkg/model/`**: Decoupled, single-concern network entity models (`system`, `interface`, `route`, `dhcp`, `firewall`, `bgp`, `wireguard`, `config`).
- **`internal/tui/`**: Multi-dock terminal UI styled in Tokyo Night and modeled after **gh-dash** and **lazygit** with Neovim modal keybindings.

## Documentation Pages

1. **[Installation](Installation.md)** — Install via `go install`, pre-built binaries, or source build.
2. **[Device Profiles & Credential Vault](Device-Profiles.md)** — Configuring devices, secret token file ingestion, and AES-256-GCM vault.
3. **[CLI Command Reference](CLI-Reference.md)** — Complete command syntax for auth tokens, interfaces, routing, firewall, BGP, DHCP, VPN, telemetry.
4. **[IPAM & Free IP Finder](IPAM.md)** — Subnet allocation matrix, free IP block computation, and conflict checks.
5. **[Interactive TUI Guide](TUI-Guide.md)** — gh-dash styled multi-dock interface, Neovim keybindings, and real-time inspector.
6. **[Safety Engine & Commit-Confirm](Safety-Engine.md)** — Lockout prevention, pre-flight safety checks, and rollback timers.
7. **[Plugin Development & Community Installation](Plugin-Development.md)** — Developing plugins with the Go SDK and installing community packages.
