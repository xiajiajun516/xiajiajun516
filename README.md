<!-- Header Banner -->
<div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:090A1A,50:3B82F6,100:8B5CF6&height=165&section=header&text=xiajiajun516&fontSize=52&fontColor=FFFFFF&desc=Open%20Source%20Developer&descSize=19&descColor=C9D1D9&animation=fadeIn&fontAlignY=38&descAlignY=62"
    alt="xiajiajun516 — Open Source Developer"
    width="100%"
  />
</div>

<!-- Animated Typing Introduction -->
<div align="center">
  <a href="https://github.com/xiajiajun516">
    <img
      src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=620&lines=Building+tools+for+AI+developers.;Exploring+open-source+software.;Learning%2C+building%2C+and+improving.;Turning+ideas+into+working+software."
      alt="Building tools for AI developers."
    />
  </a>
</div>

---

## About Me

I enjoy building practical tools, exploring AI development ecosystems, and solving real-world problems through open-source software.

- **Focus:** Open Source Development · AI Developer Tools · Developer Productivity
- **Interests:** Software Architecture · Automation · Safe Defaults & Reliability
- **Approach:** Building practical software openly, iterating on feedback, and learning through real projects

---

## Featured Project — DSH Config Manager

<table>
  <tr>
    <td width="100%">
      <h3>
        <a href="https://github.com/xiajiajun516/dsh-config-manager">DSH Config Manager</a>
      </h3>
      <p>
        Backup, restore, export, import, migrate, and sync complete
        <strong>DeepSeek Harness (DSH)</strong> configurations — settings, model providers, plugins,
        MCP servers, skills, agent presets, and workspaces — with a focus on safe, reversible
        environment management across machines.
      </p>
      <p>
        <a href="https://github.com/xiajiajun516/dsh-config-manager/releases/latest"><img src="https://img.shields.io/github/v/release/xiajiajun516/dsh-config-manager?style=flat-square&color=3B82F6&labelColor=090A1A&label=release" alt="DSH Config Manager latest release" /></a>
        <a href="https://www.npmjs.com/package/dsh-config-manager"><img src="https://img.shields.io/npm/v/dsh-config-manager?style=flat-square&color=A78BFA&labelColor=090A1A&label=npm" alt="DSH Config Manager npm version" /></a>
        <a href="https://github.com/xiajiajun516/dsh-config-manager/stargazers"><img src="https://img.shields.io/github/stars/xiajiajun516/dsh-config-manager?style=flat-square&color=8B5CF6&labelColor=090A1A&label=stars" alt="DSH Config Manager GitHub stars" /></a>
        <a href="https://github.com/xiajiajun516/dsh-config-manager/blob/main/LICENSE"><img src="https://img.shields.io/github/license/xiajiajun516/dsh-config-manager?style=flat-square&color=3B82F6&labelColor=090A1A&label=license" alt="DSH Config Manager license" /></a>
      </p>
    </td>
  </tr>
</table>

| Area | Implemented Capabilities |
| :--- | :--- |
| **Backup & Restore** | SHA-256 checksummed ZIP backups, pre-import safety snapshots, automatic rollback on failure, and GFS-retained scheduled backups |
| **Export, Import & Migration** | Zero-write dry-run preview, per-item conflict resolution, cross-OS path prefix mapping, and migration from 30 AI agent sources (chat history/workspaces for 29) |
| **Remote Synchronization** | Git, WebDAV, S3-compatible object storage, and GitHub Gist sync with unified `objects/` namespace, conflict workbench, and version restore |
| **Security & Encryption** | Secrets excluded by default; opt-in `scrypt + AES-256-GCM` encryption, plus Zip Slip, path traversal, and zip bomb defenses |
| **Snapshots, Rewind & Space** | Per-turn conversation/workspace rollback points with file diff preview, profile management, storage usage cleanup, and config marketplace |
| **CLI & Agent Tools** | Standalone `dsh-config-manager` / `dcm` offline rescue CLI & web console (zero DSH runtime deps), plus 5 integrated DSH model tools |

<p align="center">
  <strong>Stack:</strong> TypeScript · Node.js · JavaScript · CSS · Shell · DSH / Cordis Plugin API
  <br />
  <a href="https://github.com/xiajiajun516/dsh-config-manager"><strong>Repository</strong></a> ·
  <a href="https://github.com/xiajiajun516/dsh-config-manager/releases">Releases</a> ·
  <a href="https://github.com/xiajiajun516/dsh-config-manager/issues">Issues</a> ·
  <a href="https://github.com/xiajiajun516/dsh-config-manager/discussions">Discussions</a> ·
  <a href="https://www.npmjs.com/package/dsh-config-manager">npm</a>
</p>

---

## Open Source Contributions

| Project | Role | Summary & Status |
| :--- | :--- | :--- |
| <a href="https://github.com/xiajiajun516/dsh-config-manager"><strong>dsh-config-manager</strong></a> | Creator & Maintainer | Flagship DSH backup, migration, and sync plugin with standalone offline rescue CLI and web UI (`v0.20.0`, MIT). |
| <a href="https://github.com/xiajiajun516/dsh-data-dirs"><strong>dsh-data-dirs</strong></a> | Creator & Spec Author | Independent `dsh.dataDirs` plugin data directory declaration protocol extracted from `dsh-config-manager` (`v1.2.0`, MIT) — normative English/Chinese specs, dual Draft 2020-12 JSON Schemas, zero-dependency offline CLI validator, and 65 language-agnostic conformance vectors. |

<p>
  <a href="https://github.com/xiajiajun516/dsh-data-dirs/releases/latest"><img src="https://img.shields.io/github/v/release/xiajiajun516/dsh-data-dirs?style=flat-square&color=3B82F6&labelColor=090A1A&label=dsh-data-dirs" alt="dsh-data-dirs latest release" /></a>
  <a href="https://www.npmjs.com/package/dsh-data-dirs"><img src="https://img.shields.io/npm/v/dsh-data-dirs?style=flat-square&color=A78BFA&labelColor=090A1A&label=npm" alt="dsh-data-dirs npm version" /></a>
  <a href="https://github.com/xiajiajun516/dsh-data-dirs/actions/workflows/ci.yml"><img src="https://github.com/xiajiajun516/dsh-data-dirs/actions/workflows/ci.yml/badge.svg" alt="dsh-data-dirs CI status" /></a>
  <a href="https://github.com/xiajiajun516/dsh-data-dirs/blob/main/LICENSE"><img src="https://img.shields.io/github/license/xiajiajun516/dsh-data-dirs?style=flat-square&color=3B82F6&labelColor=090A1A&label=license" alt="dsh-data-dirs license" /></a>
</p>

- **Standardized Data Discovery:** Lets DSH plugins declare data paths statically in `package.json` (`dsh.dataDirsVersion` wire `1` / `2` / `3`, decoupled from repo SemVer).
- **Security Invariants:** Declaring a directory never grants write access, triggers silent backup, or authorizes upload; wire `v2` guards 22 reserved `$DSH_HOME` control-plane paths.
- **Ecosystem Adoption:** Used by `dsh-config-manager` as Reference Consumer #1, with compatible plugins tracked in <a href="https://github.com/xiajiajun516/dsh-data-dirs/blob/main/ecosystem/compatible-plugins.md"><code>ecosystem/compatible-plugins.md</code></a> (<code>dsh-wallpaper-engine</code>, <code>dsh-mnemon</code>, <code>dsh-warp-prism</code>).

---

## Tech Stack

<table>
  <tr>
    <th align="left">Category</th>
    <th align="left">Technologies</th>
  </tr>
  <tr>
    <td><strong>Languages</strong></td>
    <td>
      <img src="https://skillicons.dev/icons?i=ts,js,css&theme=dark" alt="TypeScript, JavaScript, CSS" />
    </td>
  </tr>
  <tr>
    <td><strong>Runtime &amp; Tools</strong></td>
    <td>
      <img src="https://skillicons.dev/icons?i=nodejs,npm,bash&theme=dark" alt="Node.js, npm, Shell" />
    </td>
  </tr>
  <tr>
    <td><strong>Development Workflow</strong></td>
    <td>
      <img src="https://skillicons.dev/icons?i=git,github,githubactions&theme=dark" alt="Git, GitHub, GitHub Actions" />
    </td>
  </tr>
</table>

---

## GitHub Statistics

<div align="center">
  <p>
    <a href="https://github.com/xiajiajun516?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fxiajiajun516&query=%24.public_repos&label=Public%20Repos&style=flat-square&color=3B82F6&labelColor=090A1A" alt="Public repositories" /></a>
    <a href="https://github.com/xiajiajun516?tab=followers"><img src="https://img.shields.io/github/followers/xiajiajun516?style=flat-square&color=8B5CF6&labelColor=090A1A&label=Followers" alt="GitHub followers" /></a>
    <a href="https://github.com/xiajiajun516/dsh-config-manager/network/members"><img src="https://img.shields.io/github/forks/xiajiajun516/dsh-config-manager?style=flat-square&color=A78BFA&labelColor=090A1A&label=DSH%20Forks" alt="DSH Config Manager forks" /></a>
  </p>
  <a href="https://github.com/xiajiajun516">
    <img
      src="https://streak-stats.demolab.com/?user=xiajiajun516&theme=tokyonight&background=0D1117&border=30363D&ring=8B5CF6&fire=3B82F6&currStreakLabel=A78BFA&sideLabels=C9D1D9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E"
      alt="xiajiajun516 GitHub Streak"
    />
  </a>
</div>

---

## Contribution Activity

<div align="center">
  <a href="https://github.com/xiajiajun516">
    <img
      src="https://github-readme-activity-graph.vercel.app/graph?username=xiajiajun516&bg_color=0D1117&color=C9D1D9&line=8B5CF6&point=3B82F6&area=true&area_color=8B5CF6&hide_border=false&custom_title=Contribution%20Activity"
      alt="xiajiajun516 Contribution Activity Graph"
      width="100%"
    />
  </a>
</div>

---

<!-- Connect / Footer -->
<div align="center">
  <p>Thanks for visiting! Explore my open-source projects, and feel free to connect and collaborate.</p>
  <p><a href="https://github.com/xiajiajun516"><strong>github.com/xiajiajun516</strong></a></p>
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:8B5CF6,50:3B82F6,100:090A1A&height=96&section=footer"
    alt="Footer banner"
    width="100%"
  />
</div>
