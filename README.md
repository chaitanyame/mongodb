# DataNest

> Cloud-Native Document Database

**DataNest** is a cloud-native document database designed for modern applications. It combines the flexibility of JSON documents with the power of SQL-like querying, real-time sync, and automatic scaling — all with a developer-first experience.

This repository contains the **product landing page** for DataNest, along with a utility script for sourcing CC-licensed imagery used in the design.

## 🗄️ Features

- **Document Model** — Store JSON documents with dynamic schemas and nested data
- **SQL-Like Queries** — Rich query language with joins, aggregations, and full-text search
- **Real-Time Sync** — Subscribe to query changes with WebSocket-based live updates
- **Auto-Scaling** — Horizontal scaling with automatic sharding and replication
- **ACID Transactions** — Multi-document transactions with snapshot isolation
- **Full-Text Search** — Built-in Lucene-based search engine with relevance scoring
- **SDKs** — Native clients for JavaScript, Python, Go, Rust, Java, and .NET
- **Edge-Ready** — Multi-region replication for low-latency global access

## 🛠 Tech Stack

- **Core Database:** Rust (storage engine), C++ (query optimizer)
- **Consensus:** Raft-based replication
- **Search:** Tantivy (full-text), PostgreSQL (catalog)
- **API:** gRPC, REST, GraphQL
- **Infra:** Kubernetes, Helm, Terraform providers

## 🚀 Quick Start (Landing Page)

```bash
# Clone the repository
git clone https://github.com/chaitanyame/datanest-landing-page-designmd.git
cd datanest-landing-page-designmd

# No build step required — just open the page in a browser
open index.html
```

## 🧱 Repository Layout

```
datanest-landing-page-designmd/
├── index.html            # Single-file landing page (HTML + CSS + JS)
├── fetch_images.py       # Fetches CC-licensed imagery from Wikimedia Commons
└── README.md
```

## 📖 Example Usage

The landing page ships interactive code samples that mirror what a real DataNest client API looks like:

**Aggregation pipeline** — group shipped orders by region and return the top 10 by total:

```js
const orders = db.collection("orders");

const pipeline = [
  { $match: { status: "shipped" } },
  { $group: {
      _id:   "$region",
      total: { $sum: "$amount" },
      count: { $sum: 1 }
  }},
  { $sort:  { total: -1 }},
  { $limit: 10 }
];

const results = await orders.aggregate(pipeline).toArray();
```

**Index management** — enforce a unique email field, geo-index locations, and add full-text search:

```js
const users = db.collection("users");

await users.createIndex({ email: 1 }, { unique: true });
await users.createIndex({ location: "2dsphere" });
await users.createIndex({ bio: "text" }, { weights: { bio: 10 } });

// Compound index for common sort patterns
await users.createIndex({ created: -1, status: 1 });
```

## 🖼 Sourcing Images

`fetch_images.py` pulls CC-licensed, cloud-infrastructure themed images from Wikimedia Commons and prints ready-to-embed URLs for the page. This keeps the design free of proprietary stock assets.

```bash
python3 fetch_images.py
```

By default it searches cloud / document-database related keywords and returns up to 5 thumbnails per query at 800px width. Set `limit` via `search_images(query, limit=N)` to change how many results are collected.

## 🎨 Customizing the Landing Page

- **Copy & pricing** — edit the hero text, feature grid, stats band, and pricing tiers directly in `index.html`.
- **Code samples** — update the `aggregate.js` / `indexes.js` examples in the docs section to reflect your API.
- **Images** — replace hero/feature imagery using URLs from `fetch_images.py`, keeping the CC attribution notes intact.

## 📄 License

MIT © Chaitanya Mehandru

---

*Landing page design for the DataNest document database.*