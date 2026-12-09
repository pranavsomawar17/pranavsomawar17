<p align="center">
  <img src="assets/header.svg" alt="Pranav Somawar — Systems, Linux Desktop & Applied AI" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/pranav-somawar-164815297/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:pranavsomawar1@gmail.com">
    <img src="https://img.shields.io/badge/pranavsomawar1%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### About

- **Systems & Desktop Tooling:** Building fast native utilities in **Rust** (`ProClip`), **Wayland / Hyprland** status bar & notification workflows (`bolt-waybar`), and **GNOME Shell** extensions (`window-opacity`).
- **Applied & Local-First AI:** Designing grounded LLM pipelines that run either in the cloud or fully offline with **Whisper**, **Ollama**, **FAISS**, and **Python** (`SessionMind`, `RepoMind`).
- **Full-Stack & GPU Computing:** Shipping TypeScript/React web platforms (`WaterWatch`, `algorithm-racing-arena`) and experimenting with **CUDA / PyTorch** vision workloads.

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pranavsomawar17/ProClip">ProClip</a></h3>
      <p><strong>Cross-platform clipboard engine &amp; text expander</strong> for Linux (Wayland), Windows, and macOS.</p>
      <ul>
        <li><strong>Core Engine:</strong> SQLite WAL + FTS5 search (BM25 ranking), sub-millisecond Unix socket IPC (<code>proclipd</code>), and automatic secret filtering.</li>
        <li><strong>Native UIs:</strong> GTK4 LayerShell popup on Linux (<code>proclip-ui</code>) and zero-dependency Win32 GUI with image/GIF previews &amp; <code>;shortcut</code> expansions.</li>
      </ul>
      <p><code>Rust</code> · <code>SQLite FTS5</code> · <code>GTK4</code> · <code>Win32</code> · <code>Wayland</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pranavsomawar17/bolt-waybar">bolt-waybar</a></h3>
      <p><strong>Dark-pill Waybar theme for ML4W Hyprland</strong> with dynamic system theming and notification controls.</p>
      <ul>
        <li><strong>Custom Modules:</strong> Python-driven 1-month hover calendar (<code>clock-calendar.py</code>), Pac-Man workspaces, hardware drawer, and Matugen color hooks.</li>
        <li><strong>SwayNC + KDE Connect:</strong> Glass-styled inline notification replies and one-click / middle-click OTP extraction (<code>swaync-copy.sh</code>).</li>
      </ul>
      <p><code>Python</code> · <code>CSS</code> · <code>Shell</code> · <code>Waybar</code> · <code>Hyprland</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pranavsomawar17/window-opacity">window-opacity</a></h3>
      <p><strong>Per-application window transparency extension</strong> for GNOME Shell 50 on Wayland and X11.</p>
      <ul>
        <li><strong>Keyboard-First Control:</strong> Adjust or reset active window opacity on the fly (<code>Super + ]</code>, <code>Super + [</code>, <code>Super + 0</code>) with GSettings persistence.</li>
        <li><strong>Focus-Aware:</strong> Runs silently in the background with automatic opacity restoration across focus changes (tested on Fedora 42).</li>
      </ul>
      <p><code>JavaScript</code> · <code>GNOME Shell 50</code> · <code>Wayland</code> · <code>GSettings</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pranavsomawar17/SessionMind">SessionMind</a></h3>
      <p><strong>Local-first or cloud AI meeting intelligence</strong> turning recordings and tab audio into structured reports.</p>
      <ul>
        <li><strong>Swappable Engines:</strong> Run zero-setup cloud inference via Groq, or 100% offline with local Whisper (<code>faster-whisper</code>) and Ollama.</li>
        <li><strong>Grounded Extraction:</strong> Overlapping-window pipeline with transcript-line citations, keyword fallback, evaluation harness, and Word/HTML export.</li>
      </ul>
      <p><code>Python</code> · <code>Whisper</code> · <code>Ollama</code> · <code>Groq</code> · <code>SQLite</code></p>
    </td>
  </tr>
</table>

<details>
  <summary>More selected work across Full-Stack, AI &amp; GPU Computing</summary>
  <br />
  <table>
    <thead>
      <tr>
        <th align="left">Repository</th>
        <th align="left">What it does</th>
        <th align="left">Stack</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><a href="https://github.com/pranavsomawar17/RepoMind"><strong>RepoMind</strong></a></td>
        <td>AI-powered GitHub repository intelligence, AST analysis &amp; dependency mapping</td>
        <td><code>Python</code> · <code>FastAPI</code> · <code>React</code> · <code>TypeScript</code> · <code>Docker</code></td>
      </tr>
      <tr>
        <td><a href="https://github.com/pranavsomawar17/WaterWatch"><strong>WaterWatch</strong></a></td>
        <td>Offline-capable PWA &amp; map platform for rural water infrastructure (<a href="https://waterwatch-lime.vercel.app">Live</a>)</td>
        <td><code>TypeScript</code> · <code>PostgreSQL</code> · <code>Prisma</code> · <code>Leaflet</code></td>
      </tr>
      <tr>
        <td><a href="https://github.com/pranavsomawar17/algorithm-racing-arena"><strong>algorithm-racing-arena</strong></a></td>
        <td>Real-time multiplayer competitive coding rooms with sandboxed execution (<a href="https://algorithm-racing-arena.vercel.app">Live</a>)</td>
        <td><code>JavaScript</code> · <code>React</code> · <code>Socket.IO</code> · <code>MongoDB</code></td>
      </tr>
      <tr>
        <td><a href="https://github.com/pranavsomawar17/GPU-Accelerated-Image-Processing-using-CUDA"><strong>CUDA Image Processing</strong></a></td>
        <td>Custom CUDA kernels for grayscale, Gaussian blur &amp; Sobel edge benchmarks</td>
        <td><code>C++</code> · <code>CUDA</code> · <code>CMake</code> · <code>OpenCV</code></td>
      </tr>
    </tbody>
  </table>
</details>

---

### Core Stack

| Area | Tools &amp; Technologies |
| :--- | :--- |
| **Languages** | `Rust` · `Python` · `TypeScript` · `JavaScript` · `C / C++` · `CUDA` · `Java` · `Shell` |
| **Systems &amp; Linux** | `Wayland` · `Hyprland` · `GNOME Shell` · `GTK4 LayerShell` · `Win32 API` · `SQLite (WAL / FTS5)` |
| **AI &amp; Retrieval** | `Whisper / faster-whisper` · `Ollama` · `Groq` · `LangChain` · `PyTorch` · `FAISS-GPU` |
| **Web &amp; Infra** | `React` · `FastAPI` · `Node.js` · `Socket.IO` · `PostgreSQL` · `Prisma` · `Docker` |

---

### GitHub Overview

<p align="center">
  <img height="200" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=pranavsomawar17&theme=github_dark" alt="Pranav Somawar GitHub Stats" />
  <img height="200" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=pranavsomawar17&theme=github_dark" alt="Top Languages by Commit" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=pranavsomawar17&hide_border=false&background=0d1117&border=2e343b&stroke=2e343b&ring=58a6ff&fire=3fb950&currStreakLabel=58a6ff&sideNums=e6edf3&currStreakNum=e6edf3&dates=8b949e&sideLabels=8b949e" alt="GitHub Contribution Streak" />
</p>
