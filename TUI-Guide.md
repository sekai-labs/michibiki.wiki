# Interactive Terminal UI (TUI) Guide

Michibiki features a multi-dock Terminal User Interface inspired by **gh-dash** and **lazygit**, built with Bubble Tea, Lip Gloss, and Tokyo Night styling.

## Launching the TUI

```bash
michibiki -d core-fw tui
```

---

## Layout Architecture

Michibiki uses a dual-pane responsive layout (wide mode `>= 110` cols; stacked mode `< 110` cols):

### 1. Left Navigation Dock (35% width, min 34 chars)
Organized into 4 docked panels:
- **`[1] Status & Health`**: Hostname, OS version, uptime, and real-time CPU/RAM gauge progress bars.
- **`[2] Interfaces`**: Scrollable interface list with cursor indicator (`❯ `), operational status badges (`UP`/`DOWN`), and configured IP addresses.
- **`[3] Routing & Gateways`**: Default and static gateways with live latency (`● 4.2ms`), packet loss %, and routing metrics.
- **`[4] Services & Security`**: Real-time summary counts for firewall rules, DHCP leases, WireGuard VPN peers, and ARP table entries.

### 2. Right Detail Inspector (65% width, flex)
Header with sub-tabs for the focused entity:
- `[ 1 Overview ]`: Full specifications and parameters of the selected network entity.
- `[ 2 Live Traffic ]`: Real-time traffic throughput and ASCII sparkline charts.
- `[ 3 IPAM Matrix ]`: Subnet allocation matrix, utilization progress bar, and next free IPs.
- `[ 4 Running Config ]`: Active running configuration and safety commit status.

---

## Neovim Modal Keybindings

Michibiki adheres strictly to Neovim keyboard conventions:

### Panel & Focus Switching
| Key | Action |
| :--- | :--- |
| `1`, `2`, `3`, `4` | Direct jump to dock panels (1: Status, 2: Ifaces, 3: Routing, 4: Services) |
| `Tab` | Cycle dock panels clockwise |
| `Shift + Tab` | Cycle dock panels counter-clockwise |
| `h` | Focus left navigation dock |
| `l` or `Enter` | Focus right detail inspector |

### Navigation & Scrolling
| Key | Action |
| :--- | :--- |
| `j` / `Down` | Next item / scroll viewport down |
| `k` / `Up` | Previous item / scroll viewport up |
| `g` | Jump to top of list or viewport |
| `G` | Jump to bottom of list or viewport |
| `Ctrl + d` | Half-page down in viewport |
| `Ctrl + u` | Half-page up in viewport |

### Actions & Sub-Tabs
| Key | Action |
| :--- | :--- |
| `[` / `]` or `<` / `>` | Switch previous / next detail sub-tab |
| `o` | Open selected item in Overview sub-tab |
| `C` | Jump directly to Running Config inspector |
| `/` | Enter filter / search mode |
| `Esc` | Exit search mode and clear filter |
| `y` | Yank IP, MAC, or public key to clipboard via OSC 52 |
| `r` | Force telemetry reload |
| `?` | Toggle centered keymap cheat-sheet modal overlay |
| `q` or `Ctrl + c` | Exit Michibiki TUI |
