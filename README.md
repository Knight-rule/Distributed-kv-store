<h1 align="center">🌐 Distributed Key-Value Store Simulator</h1>

<p align="center">
  <em>Interactive distributed systems simulator with consistent hashing, replication, and gossip protocol</em>
</p>

<p align="center">
  <a href="https://knight-rule.github.io/kv-store"><img src="https://img.shields.io/badge/demo-live-brightgreen" alt="Live Demo"></a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## ✨ Features

- [x] **Consistent Hashing Ring** — Visual hash ring with virtual nodes for load balancing
- [x] **PUT/GET/DELETE/SCAN** — Full key-value operations with range queries
- [x] **TTL Support** — Keys auto-expire after configurable time-to-live
- [x] **Replication** — Configurable replication factor across nodes
- [x] **Partition Heatmap** — Visualize data distribution across partitions
- [x] **Cluster Management** — Add/remove nodes and watch data rebalance
- [x] **Gossip Protocol** — Simulated node-to-node state propagation
- [x] **Performance Dashboard** — Latency, throughput, and node health metrics
- [x] **Built-in Terminal** — Execute commands directly from the console
- [x] **Zero Dependencies** — Pure vanilla JavaScript

## 📸 Screenshot

![screenshot](screenshot.png)

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Terminal interface and visualizations |
| CSS3 | Hash ring, heatmap, and dashboard styling |
| JavaScript | KV store engine, consistent hashing, gossip protocol |

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/knight-rule/kv-store.git

# Navigate to the project
cd kv-store

# Open in browser
open index.html
```

No build step or dependencies required — just open the HTML file!

## 📖 Usage

1. **Start Cluster** — Click "Start" to spin up a simulated node cluster
2. **Execute Commands** — Use the terminal to run PUT, GET, DELETE, SCAN
3. **Watch the Ring** — See data mapped to the consistent hashing ring
4. **Add Nodes** — Click "Add Node" and watch keys rebalance
5. **Check Heatmap** — View data distribution across partitions
6. **Monitor Stats** — Track latency, throughput, and node health

```bash
# Terminal commands
PUT user:123 {"name": "Alice", "email": "alice@example.com"}
GET user:123
DELETE user:123
SCAN user:*           # Range scan with wildcard
TTL user:123 3600     # Set 1-hour expiry
STATUS                # Cluster health overview
GOSSIP                # Trigger gossip protocol round
```

## ⚙️ How It Works

```
┌─────────────────────────────────────────────┐
│           Consistent Hash Ring               │
│                                              │
│    Node A (0-33%)  ──▶  Keys: user:*, prod:* │
│    Node B (34-66%) ──▶  Keys: order:*, item:*│
│    Node C (67-100%)──▶  Keys: session:*, ... │
│                                              │
└─────────────┬───────────────────────────────┘
              │
    ┌─────────▼─────────┐
    │  Request Router    │
    │  (hash → node)     │
    └─────────┬─────────┘
              │
    ┌─────────▼─────────┐
    │  Node Cluster      │
    │  ┌─────┐ ┌─────┐  │
    │  │ A   │↔│ B   │  │  ← Gossip Protocol
    │  └─────┘ └─────┘  │
    │      ↕       ↕     │
    │  ┌─────┐ ┌─────┐  │
    │  │ C   │↔│ D   │  │
    │  └─────┘ └─────┘  │
    └───────────────────┘
```

The simulator models real distributed systems:
1. **Hashing** — Keys are hashed and placed on a 360° ring
2. **Routing** — Requests are routed to the next node clockwise
3. **Replication** — Writes are copied to N successor nodes
4. **Gossip** — Nodes exchange state periodically to stay consistent
5. **Rebalancing** — When nodes join/leave, keys migrate to new owners

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Prashant** — [@knight-rule](https://github.com/knight-rule)

<p align="center">
  Made with ❤️ for distributed systems
</p>
