> [!NOTE]
> **Send changes as a pull request on GitHub.** We review and merge on Flokicoin's own git server, and a member brings
> your pull request there for you, with your name on it. How it works: [CONTRIBUTING.md](CONTRIBUTING.md).
> To clone it: `git clone https://github.com/flokiorg/lokihub-services`

# Lokihub Services

> **For Lokihub 0.4.0 only.** Since 0.5.0, Lokihub reads none of these files. This repository stays while hubs on
> 0.4.0 read it. It takes fixes for them only, and no new services.

This repository hosts the static configuration and discovery files that [Lokihub](https://github.com/flokiorg/lokihub) 0.4.0 reads.

## Where to propose a service now

*   **A relay or a block explorer**: a pull request to Lokihub, in [`internal/seed/seed.yaml`](https://github.com/flokiorg/lokihub/blob/main/internal/seed/seed.yaml).
*   **An LSP**: announce it on Nostr. Lokihub finds it there. See [how announcements work](https://github.com/flokiorg/lokihub/blob/main/docs/lokihub-services.md#where-the-lsp-list-comes-from).

## Contents

*   **`services.json`**: Directory of recommended community services (Explorers, Swap Services, Relays, etc.) that users can select during setup.
*   **`rates.json`**: Current exchange rates and currency symbols (e.g., FLC/USD).
*   **`currencies.json`**: List of supported fiat currencies.
*   **`info.json`**: General information and motd (message of the day).


## Usage

Lokihub 0.4.0 fetches these files for its default services and options.

### Service Schemas

**General Services (Explorers, Relays, Swap Services)**

Most services use `url` for their web address:

```json
{
  "name": "Service Name",
  "url": "https://service.url",
  "description": "Brief description"
}
```

**Messageboards**

Messageboards use `nwc` for the connection string (e.g., `nostr+walletconnect://...`):

```json
{
  "name": "Funrun Board",
  "nwc": "nostr+walletconnect://pubkey?relay=...",
  "description": "Collects zaps for Funrun game winner distributions"
}
```

### LSP entries

Lightning Service Providers (LSPs) are in the `lsps` array of `services.json`. They use `connection` for the connection string and `url` for the website:

```json
{
  "name": "My LSP",
  "connection": "pubkey@host:port",
  "url": "https://my-lsp-website.com",
  "description": "Supports JIT Channels & Inbound Liquidity"
}
```

## Contributing

We take fixes for hubs on 0.4.0, such as an address that changed or a service that closed:

1.  **Edit the file**, usually `services.json`. Check that each `url` or `connection` works.
2.  **Validate your JSON** to ensure there are no syntax errors.
3.  **Open a pull request** on GitHub, as [CONTRIBUTING.md](CONTRIBUTING.md) says.
