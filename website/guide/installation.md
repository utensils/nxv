# Installation

There are several ways to install nxv depending on your needs.

## Run Without Installing

Try nxv instantly without any installation:

```bash
# Run directly via Nix against the public API - nothing persisted
NXV_API_URL=https://nxv.urandom.io nix run nixpkgs#nxv -- search python
# Or via the upstream flake:
NXV_API_URL=https://nxv.urandom.io nix run github:utensils/nxv -- search python

# Or use the web interface at https://nxv.urandom.io
```

## Shell Script

One-liner install that downloads a pre-built binary (static musl on Linux):

```bash
curl -fsSL https://raw.githubusercontent.com/utensils/nxv/main/install.sh | sh
```

This installs to `/usr/local/bin` if that directory is writable, otherwise to
`~/.local/bin`.

**Installer options** (environment variables):

- `NXV_INSTALL_DIR` — override the installation directory.
- `NXV_VERSION` — pin a specific release instead of the latest.
- `NXV_VERIFY` — set to `1` to verify the download against `SHA256SUMS.txt`.

### Pre-built Binaries

Pre-built binaries are also available directly from
[GitHub Releases](https://github.com/utensils/nxv/releases):

| Platform            | Binary                     |
| ------------------- | -------------------------- |
| Linux x86_64        | `nxv-x86_64-linux-musl`    |
| Linux aarch64       | `nxv-aarch64-linux-musl`   |
| macOS x86_64        | `nxv-x86_64-apple-darwin`  |
| macOS Apple Silicon | `nxv-aarch64-apple-darwin` |

## Nixpkgs & Nix Flakes

`nxv` is available in `nixpkgs` (`pkgs.nxv`) as well as directly from this flake
(also published to [FlakeHub](https://flakehub.com/flake/utensils/nxv)):

```bash
# Install from nixpkgs
nix profile install nixpkgs#nxv

# Or install the latest commit from the upstream flake
nix profile install github:utensils/nxv
```

::: info Platform Support (Nix Flake)

The upstream flake targets `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`
(Nixpkgs 26.11 dropped `x86_64-darwin`). Intel macOS users can install via the
shell script above, GitHub Releases (`nxv-x86_64-apple-darwin`), or
`cargo install --locked nxv`.

:::

## NixOS / Home Manager (Recommended)

Add nxv declaratively to your system or user packages:

```nix
# flake.nix
{
  inputs.nxv.url = "github:utensils/nxv";

  outputs = { nixpkgs, nxv, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [{
        # Add the overlay
        nixpkgs.overlays = [ nxv.overlays.default ];
        # Install the package
        environment.systemPackages = [ pkgs.nxv ];
      }];
    };
  };
}
```

For Home Manager:

```nix
{
  nixpkgs.overlays = [ inputs.nxv.overlays.default ];
  home.packages = [ pkgs.nxv ];
}
```

## NixOS Module (Server)

Run nxv as a systemd service:

```nix
# flake.nix
{
  inputs.nxv.url = "github:utensils/nxv";

  outputs = { nixpkgs, nxv, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      modules = [
        nxv.nixosModules.default
        {
          services.nxv = {
            enable = true;
            host = "0.0.0.0";
            port = 8080;
            cors.enable = true;
            openFirewall = true;
            autoUpdate.enable = true;
          };
        }
      ];
    };
  };
}
```

**Module options:**

| Option                        | Default                         | Description                                                    |
| ----------------------------- | ------------------------------- | -------------------------------------------------------------- |
| `enable`                      | `false`                         | Enable the nxv API service                                     |
| `package`                     | `pkgs.nxv`                      | The nxv package to use                                         |
| `host`                        | `127.0.0.1`                     | Address to bind to                                             |
| `port`                        | `8080`                          | Port to listen on                                              |
| `dataDir`                     | `/var/lib/nxv`                  | Directory for `index.db` and bloom filter                      |
| `manifestUrl`                 | `null`                          | Custom manifest URL for self-hosted index                      |
| `publicKey`                   | `null`                          | Custom public key for signature verification (path or raw key) |
| `skipVerify`                  | `false`                         | Skip signature verification (insecure)                         |
| `cors.enable`                 | `false`                         | Enable CORS for all origins                                    |
| `cors.origins`                | `null`                          | Specific allowed origins                                       |
| `openFirewall`                | `false`                         | Open firewall port                                             |
| `user`                        | `nxv`                           | User account the service runs as                               |
| `group`                       | `nxv`                           | Group the service runs as                                      |
| `autoUpdate.enable`           | `false`                         | Enable automatic index updates via systemd timer               |
| `autoUpdate.interval`         | `daily`                         | Update frequency (systemd calendar syntax)                     |
| `logging.level`               | `nxv=info,tower_http=info,warn` | Log level (`RUST_LOG` syntax)                                  |
| `logging.format`              | `text`                          | Log output format (`text` or `json`)                           |
| `database.maxConnections`     | `32`                            | Max concurrent database operations                             |
| `database.timeoutSeconds`     | `30`                            | Database operation timeout in seconds                          |
| `rateLimit.enable`            | `false`                         | Enable IP-based rate limiting                                  |
| `rateLimit.requestsPerSecond` | `10`                            | Max requests per second per IP                                 |
| `rateLimit.burst`             | `null`                          | Burst size (defaults to 2x rate)                               |

## Cargo

Requires Rust 1.95+:

```bash
cargo install --locked nxv
```

## Docker

Sync the index into a persistent volume first, then start the HTTP server bound
to `0.0.0.0`:

```bash
# Download the index into a persistent volume
docker run --rm -v nxv-data:/root/.local/share/nxv \
  ghcr.io/utensils/nxv:latest sync

# Start the API server
docker run -p 8080:8080 -v nxv-data:/root/.local/share/nxv \
  ghcr.io/utensils/nxv:latest serve --host 0.0.0.0
```

## From Source

Clone and build (requires Rust 1.95+ outside `nix develop`):

```bash
git clone https://github.com/utensils/nxv
cd nxv
nix develop
cargo build --release
```

## First Run

After installation, download the package index:

```bash
nxv sync
```

This downloads ~240MB of compressed data to your local data directory:

- **Linux**: `~/.local/share/nxv/`
- **macOS**: `~/Library/Application Support/nxv/`

The index is republished every 6 hours. Run `nxv sync` periodically to get the
latest packages.

Run `nxv update` separately to update the application. Local installs
(install.sh, manual download) are upgraded in place after SHA-256 verification;
managed installs (Nix, cargo, Homebrew) receive the matching upgrade command.
Neither command implicitly runs the other.
