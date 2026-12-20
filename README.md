## 🔄 SatKas - a BTC-KAS Atomic Swap Platform

### *Bridging Bitcoin and Kaspa Without Boundaries*

---

### Getting Started:

**Requirements:** 

- `tor` is required 
- any LN wallet for receiving sats. **For sending payments, make sure the wallet displays the payment preimage**.
- any Kaspa / Bitcoin wallet can be used. One-click payments are available for go-kaspawallet and bitcoind users.



**Install:**

Note: kivymd has a dependency on the [cairo graphics library](https://cairographics.org/), SatKas doesn't use widgets requiring cairo rendering and we can bypass it with the following commands:

```
# It's recommended to use a virtual environment
python3 -m venv venv
source venv/bin/activate
# Install kivymd without dependencies
pip3 install kivymd==2.0.0 --no-deps
pip3 install satkas
# The error complaining about the missing materialshapes is expected, it's the cairo one we bypassed
```

If you have cairo installed, you can directly run:

```
pip3 install 'satkas[kivymd]'
```



#### Start the UI app:

```
satkas
```

**SatKas is experimental software, test it with small amounts of KAS and sats!**

Missing / limitations:

- Example scripts were not updated, they are most likely broken.
- UI is Taker only, Maker interface TBD.
- DB is NOT encrypted, all configs (including passwords) are stored in plaintext.

Swaps work in **both directions**, users can exchange:

- Bitcoin (on-chain or LN) ---> KAS 
- KAS ---> Bitcoin (on-chain or LN)

---

### p2p-market-discovery network

SatKas makers and takers can use [p2p-market-discovery](https://github.com/thesheepcat/p2p-market-discovery) instead of the SatKas P2P network. It is a peer-to-peer network that tells takers which makers are online. It carries no prices: each maker announces only the swap directions it serves and its `.onion` swap endpoint, and the taker asks the maker for quotes directly over Tor. SatKas talks only to a local daemon. The maker signs its announcements with its SatKas node key, which never leaves SatKas.

The two networks are separate, and SatKas P2P stays the default.

**Requirements:** a p2p-market-discovery daemon running on the same machine, as the same user, in Tor mode. See the [p2p-market-discovery README](https://github.com/thesheepcat/p2p-market-discovery) to set it up.

**Configuration** (environment variables):

| Variable | Value |
|---|---|
| `P2P_NETWORK` | `discovery` to use p2p-market-discovery, `satkas` (default) for SatKas P2P |
| `P2P_DISCOVERY_DATA_DIR` | The daemon's `data_dir` (holds `node.sock` and `.cookie`), default `~/.p2p-market-discovery` |

**Taker** (also works with `satkas --server`):

```
P2P_NETWORK=discovery satkas
```

**Maker** (in your own script, use `DiscoveryMakerNode` from `satkas.core.p2p.discovery_maker_node` instead of `MakerNode`):

```
P2P_NETWORK=discovery python examples/maker_example.py
```

Makers show up within 60–90 seconds after the daemon starts. Their prices show up once the taker has fetched their quotes.

---

For feedback and suggestions: tag me in Kaspa Official Discord server or drop a message on Telegram (@LordStapy)