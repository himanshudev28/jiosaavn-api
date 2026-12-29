<div align="center">

# 🎵 JioSaavn API

**Unofficial TypeScript API for searching and streaming metadata for songs, albums, playlists, and artists from JioSaavn.**

[![MIT License](https://img.shields.io/badge/License-MIT-2EA44F?style=for-the-badge)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Bun](https://img.shields.io/badge/Runtime-Bun_%2F_Node_20%2B-000000?style=for-the-badge&logo=bun&logoColor=white)](https://bun.sh/)
[![Upstream](https://img.shields.io/badge/Upstream-sumitkolhe%2Fjiosaavn--api-6E7681?style=for-the-badge&logo=github)](https://github.com/sumitkolhe/jiosaavn-api)

[Documentation](https://saavn.dev/docs) · [Architecture](#architecture) · [Run Locally](#running-locally) · [Deploy](#deploying-your-own-instance)

<br>

<img src="assets/preview.jpg" width="760" alt="JioSaavn API Preview">

</div>

> **Attribution:** Hosted copy/mirror based on the open-source [`sumitkolhe/jiosaavn-api`](https://github.com/sumitkolhe/jiosaavn-api) project (MIT License).

---

## Architecture

```mermaid
flowchart LR
    C["Client App (Web / Mobile)"] --> API["JioSaavn API (Bun / Workers / Vercel)"]
    API --> UP["JioSaavn Endpoints"]
    UP --> RES["Normalized JSON Metadata & Stream URLs"]
    RES --> C
```

## Running Locally

> [!NOTE]
> Requires **Bun 1.0.29+** or **Node.js v20+**.

```bash
git clone https://github.com/himanshudev28/jiosaavn-api.git
cd jiosaavn-api
bun install
bun run dev
```

<details>
<summary><b>Run with Docker</b></summary>

```bash
docker-compose up
```

</details>

<details id="deploying-your-own-instance">
<summary><b>One-click cloud deployment (Cloudflare Workers / Vercel)</b></summary>

- **Cloudflare Workers:** [![Deploy with Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/sumitkolhe/jiosaavn-api)
- **Vercel:** [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/sumitkolhe/jiosaavn-api)

</details>

---

## Links

- 📚 **API Documentation:** [saavn.dev/docs](https://saavn.dev/docs)
- 📰 **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- 📜 **License:** [MIT License](LICENSE)
