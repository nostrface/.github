<p align="center">
  <a href="https://nostrface.co">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nostrface/.github/main/profile/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nostrface/.github/main/profile/banner-light.svg" />
      <img alt="NostrFace — Uncensorable AI weights, verified by math." src="https://raw.githubusercontent.com/nostrface/.github/main/profile/banner-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://nostrface.co"><strong>nostrface.co</strong></a> ·
  <a href="https://nostrface.co/discover"><strong>Discover Catalog</strong></a> ·
  <a href="https://nostrface.co/cli"><strong>Install <code>nf</code> CLI</strong></a> ·
  <a href="https://nostrface.co/swarm"><strong>Swarm Telemetry</strong></a> ·
  <a href="https://pwa.cash/s/xbtoshi"><strong>Donate</strong></a> ·
  <a href="https://x.com/nostrface"><strong>@nostrface</strong></a>
</p>

---

### What is NostrFace?

**NostrFace** is an open-source, uncensorable archive for open-weight AI models and datasets — indexed via cryptographically signed **Nostr `kind:2003` events** and distributed peer-to-peer over **BEP-52 hybrid BitTorrent v1+v2 swarms** and **HTTP WebSeeds**.

Zero central model weight storage. Zero accounts. Zero telemetry. Mirrorable by anyone.

### The Key Difference

| | Centralized Hub | Single Mirror | **NostrFace** |
| :--- | :--- | :--- | :--- |
| **Index owner** | Company | Single server | **Nostr relays** |
| **Takedown proof** | No | Partial | **Yes** |
| **Verification** | Trust host | Manifest | **Schnorr + SHA-256** |
| **Accounts** | Required | Optional | **None** |

### Quickstart (`nf` CLI & `nf-relay`)

Install the CLI and standalone Nostr relay on macOS or Linux (Node.js 22+):

```sh
curl -fsSL https://nostrface.co/install.sh | sh
```

Pull, verify SHA-256 hashes, and seed open weights:

```sh
nf pull Qwen/Qwen4-35B-A3B --seed
```

Run your own independent NostrFace relay (~60 MB RAM, zero weight storage):

```sh
nf-relay --port=7777 --data=./events.json --scrape-interval=15m
```

- **Default public relay:** `wss://relay.nostrface.co`
- **Tor v3 .onion mirror:** `http://pwxvz4nnlzm42wvm6lc6onqwgm3gvevlyt6v4zwqbikx7qyctmtln7id.onion`
- **Tor v3 .onion relay:** `ws://pwxvz4nnlzm42wvm6lc6onqwgm3gvevlyt6v4zwqbikx7qyctmtln7id.onion/relay`
- **Web app:** [https://nostrface.co](https://nostrface.co)
- **Support infrastructure:** [https://pwa.cash/s/xbtoshi](https://pwa.cash/s/xbtoshi) (no account / no KYC)
- **Updates:** [@nostrface on X](https://x.com/nostrface)
- **License:** MIT
