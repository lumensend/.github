<p align="center">
  <a href="https://lumensend.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="../assets/logo.svg" />
      <img src="../assets/logo.svg" alt="LumenSend" height="44" />
    </picture>
  </a>
</p>

<h3 align="center">Turn your screen into a file bridge.</h3>

<p align="center">
  Transfer files, text, and screenshots via encrypted animated QR codes — <strong>no logins, no cables, no cloud, and no backend server.</strong>
</p>

<p align="center">
  <a href="https://lumensend.com"><strong>lumensend.com</strong></a>
  &nbsp;·&nbsp;
  <a href="https://lumensend.com/send">Send</a>
  &nbsp;·&nbsp;
  <a href="https://lumensend.com/receive">Receive</a>
  &nbsp;·&nbsp;
  <a href="https://lumensend.com/guide">Guide</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/lumensend/releases">Releases &amp; Downloads</a>
</p>

---

### What is LumenSend?

LumenSend encodes payloads into Luby Transform (LT) fountain-coded QR frames on a sending screen and decodes them locally on a receiving camera, desktop screen capture (`getDisplayMedia`), or saved QR videos and image archives.

- **100% Client-Side & Air-Gapped:** Runs completely locally in your browser with zero uploads and zero tracking.
- **End-to-End Encrypted:** Optional PIN / passphrase encryption (`PBKDF2` + `AES-GCM-256`) covering both payload and metadata, verified with `SHA-256`.
- **Offline Ready:** Installable PWA for iOS, Android, and Desktop, plus a single-file `lumensend-sender.html` (and `.zip`) for air-gapped machines.
- **Multilingual:** Available in 8 languages (English, Tiếng Việt, 简体中文, 日本語, 한국어, Français, Deutsch, العربية).

### Public Repositories

| Repository | Description |
| :--- | :--- |
| **[lumensend/releases](https://github.com/lumensend/releases)** | Official public releases, offline standalone downloads (`.html` / `.zip`), checksums, and community issue tracker. |
| **[lumensend/homebrew-tap](https://github.com/lumensend/homebrew-tap)** | Official Homebrew tap for the upcoming LumenSend CLI (`brew install lumensend/tap/lumensend`). |
| **[lumensend/scoop-bucket](https://github.com/lumensend/scoop-bucket)** | Official Scoop bucket for admin-free Windows CLI installs. |
