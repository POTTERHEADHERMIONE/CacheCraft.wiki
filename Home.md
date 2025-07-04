
# 🌐 Welcome to CacheCraft

## 🚀 What You'll Find Here

This repository is organized into several key areas:

### 🧱 1. Component Provider (provider/)
- A standalone React-based project that builds and exposes shared UI components.
- Uses Webpack Module Federation to export components like <Button />, <Navbar />, etc.
- Produces a remoteEntry.js file and component bundles that can be loaded at runtime.
- Versioned independently and deployed to a CDN (e.g., S3 or Cloudflare R2).

➡️ Outcome: A plug-and-play, centralized UI library accessible from any app at runtime.

---

### 📦 2. Component Host App (host/)
- Example consumer app that imports and uses the remote components.
- Shows how to configure Module Federation to load components from CacheCraft.
- Demonstrates runtime loading, fallback handling, and versioned component usage.

➡️ Outcome: Smaller bundles, faster builds, independently evolving app logic and UI.

---

### 🌍 3. Edge Delivery Worker (worker/)
- Cloudflare Worker that acts as a smart CDN layer.
- Routes requests, fetches components from storage, and caches them in Redis.
- Applies usage-based logic (LRU-style caching with Redis ZINCRBY).
- Optional: could serve multiple apps with domain-based routing.

➡️ Outcome: Ultra-low latency component delivery from the edge.

---

### 🧠 4. Redis Cache Layer (worker/redis.js)
- Redis is used as a memory-efficient LRU cache.
- Popular components are prioritized; less-used ones are purged automatically.
- Usage analytics and key-based caching for fine-grained control.

➡️ Outcome: Component requests are accelerated, origin load is minimized.

---

### ⚙️ 5. CI/CD Workflows (.github/workflows/)
- GitHub Actions automate:
  - Building the provider app
  - Uploading bundles to a CDN or S3
  - Deploying the Cloudflare Worker
  - Building and pushing Docker images

➡️ Outcome: Push-to-deploy workflows with minimal manual setup.

---

### 🐳 6. Docker Support
- All major services (provider, worker) are containerized using Docker.
- Ensures consistent builds, local development, and Kubernetes readiness.

➡️ Outcome: Everything is reproducible, scalable, and portable.

---

## 🖼️ Live Preview (Optional if hosted)

Want to see CacheCraft in action?

- Visit the demo host app: https://demo.cachecraft.io
- View a live-rendered Navbar and Button served via CDN
- Inspect the network: see modules fetched from https://cdn.cachecraft.io

---

## 🎯 Why Use CacheCraft?

✅ Perfect for microfrontend architectures  
✅ Reduces duplication across teams  
✅ Improves performance with edge delivery  
✅ Enables versioned, independently deployed components  
✅ Scalable and language-agnostic in concept

---

Built to help frontend teams move fast, ship smaller bundles, and scale UI development without bloat.

👩‍💻 Built by: Saakshi   
📫 Contact: +91 8861083182


