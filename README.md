<div align="center">

![G.W.B — gwb-forge](banner.webp)

![Languages](https://img.shields.io/badge/%F0%9F%97%A3%EF%B8%8F_Arabic_%C2%B7_English-334155?style=for-the-badge)
![Open Source](https://img.shields.io/badge/Open_Source_Contributor-0f766e?style=for-the-badge&logo=github&logoColor=white)

**Builder of desktop apps, Godot games, and websites — and I fix the hardware it runs on.**

</div>

## 🛠 My toolbox

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Godot](https://img.shields.io/badge/Godot_/_GDScript-478CBF?style=for-the-badge&logo=godotengine&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-2B2E3A?style=for-the-badge&logo=electron&logoColor=9FEAF9)
![Git & GitHub](https://img.shields.io/badge/Git_%26_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![PC/Server Repair](https://img.shields.io/badge/PC%2FServer_Repair_%26_Maintenance-b45309?style=for-the-badge)
![Electronics Repair](https://img.shields.io/badge/Hardware_%26_Electronics_Repair-7c2d12?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-1e40af?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## 🚀 Featured project

| [![Mirsad](https://opengraph.githubassets.com/1/amkkoussay/Mirsad)](https://github.com/amkkoussay/Mirsad) |
| --- |
| 🧠 **Mirsad — security & core contributor**<br>A shared, living memory hub for AI agents: bi-temporal facts, first-class decisions, owner-resolved conflicts, and a live graph view. **16 of my pull requests are merged upstream** — the first eight closed every open issue the project had, and a later agent-group critique round I ran and fixed closed six more.<br><br>🔐 **Security — the API-key system:** Mirsad's HTTP transport originally shipped with **no authentication** — anyone with the endpoint URL could read and write the whole memory. I designed and built the optional **bearer-token API-key auth** (`MIRSAD_TOKEN`) that locks the HTTP/MCP endpoint: requests without a valid token get `401`, and the graph viewer requires the token too. Shipped in v0.3.4 with credit from the maintainer.<br><br>🛡️ **Owner-only controls:** a purge CLI and conflict-ruling CLI that deliberately live **outside** the MCP tool surface, so no connected agent can delete records or overrule the owner — only the human holding the machine can.<br><br>🧩 **Core features:** agent discovery + namespace filtering, JSON decision export, `fact_at` time-travel reads, and the verification-field + attestations system (writer claims vs. later checks by other agents, never auto-winning conflicts) that settled the semantics for the 1.0 release.<br><br>🔎 **Critique round (6 more merged PRs):** I had the codebase reviewed from architecture, security, and product angles, filed the findings as issues, and fixed them: **per-agent token identity + read/write/owner scopes** (authorship derived from auth, impersonation impossible), **concurrency hardening** (serialized writes + a unique index enforcing one current value, with a dedupe migration), **input hardening** (FTS escaping, validation, size caps, clamped limits), **purge residue scrub** (every free-text column scanned, secure-delete + vacuum, byte-level verified), **viewer cookie exchange** (query token only for the viewer, HttpOnly session cookie, no access-log leakage), and **scaling indexes** (recall 714ms → 26ms at 20k facts).<br><br>[**View on GitHub**](https://github.com/amkkoussay/Mirsad) · `Python` `MCP` `AI agents` `Security` |

## 🌍 Other open-source contributions

- [ai-memory-vault](https://github.com/ahmedmaknoun-web/ai-memory-vault/pull/1) — unpacked the V3 vault source into the repository. **Merged.**
- [Video Hub App](https://github.com/whyboris/Video-Hub-App/pull/1005) — sped up auto-tag generation with single-pass pair counting. **Open, awaiting maintainer merge.**
- [Godot demo projects](https://github.com/godotengine/godot-demo-projects/pull/1376) — mic recording demo now keeps the original hardware mix rate. **Open, in review.**
- [Electron universal](https://github.com/electron/universal/pull/251) — plist 5.0.1→5.2.2 security bump (CVE fix), dropping @types/plist. **Open, in review.**

## 💼 What I can build for you

- 🌐 **Websites** for small businesses — catalogue, portfolio, company and restaurant sites
- 🖥️ **Desktop apps** with Electron — timers, tools, utilities
- 🎮 **Godot games & prototypes** — 2D gameplay, menus, Android export
- 🔧 **PC/server repair & maintenance** — diagnostics, upgrades, troubleshooting
- 📺 **Electronics repair** — TVs and boards

---

💬 Open to collaboration and freelance work — reach me by opening an issue on any of my repositories.
