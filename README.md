<div align="center">

<h1>Kiosy</h1>

<h3>Your own team of AI agents in one chat app.</h3>

<p>
  Kiosy adalah aplikasi desktop AI multi-agen untuk Linux (dan segera hadir di Windows).<br>
  Jalankan berbagai agen AI seperti Claude Code, Codex, dan Gemini sebagai satu tim bot di dalam satu aplikasi.<br>
  Beri tugas ke tiap bot. Pantau kerjanya. Setujui langkah penting yang membutuhkan konfirmasi.
</p>

<p>
  <a href="https://github.com/lutfipelangi/kiosy-releases/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/lutfipelangi/kiosy-releases?style=flat-square&label=release"></a>
  <a href="https://github.com/lutfipelangi/kiosy-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/lutfipelangi/kiosy-releases/total?style=flat-square"></a>
  <a href="https://github.com/lutfipelangi/kiosy-releases/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/lutfipelangi/kiosy-releases?style=flat-square"></a>
  <a href="https://github.com/lutfipelangi/kiosy-releases/issues"><img alt="GitHub Issues" src="https://img.shields.io/github/issues/lutfipelangi/kiosy-releases?style=flat-square"></a>
</p>

<p>
  <a href="#install"><b>Download</b></a> ·
  <a href="https://kiosy.my.id"><b>Website</b></a> ·
  <a href="https://github.com/lutfipelangi/kiosy-releases/releases"><b>Releases</b></a> ·
  <a href="https://github.com/lutfipelangi/kiosy-releases/issues"><b>Feedback &amp; Issues</b></a>
</p>

<p>
  Jika Kiosy membantu pekerjaanmu, sebuah ⭐ <b>Star</b> di repo ini sangat membantu orang lain menemukan Kiosy.
</p>

</div>

<!-- TIPS: Nanti drag & drop screenshot aplikasi Kiosy di bawah ini, lalu hapus tanda komentar -->
<!--
<p align="center">
  <img src="URL_SCREENSHOT_KIOSY_KAMU" alt="Tampilan aplikasi Kiosy" width="900">
</p>
-->

> [!NOTE]
> Kiosy masih dalam tahap pengembangan aktif. Rilis pembaruan akan hadir secara berkala melalui halaman Releases.

## Quick start

1. **Download & install Kiosy.** Unduh file installer sesuai sistem operasi kamu di bagian [Install](#install) di bawah, lalu buka aplikasinya.
2. **Hubungkan AI yang sudah kamu pakai.** Masuk dengan akun atau API key AI pilihanmu (Claude Code, Codex, Gemini, atau engine lainnya).
3. **Beri tugas ke bot.** Pantau prosesnya secara langsung. Setiap perintah berisiko akan tampil sebagai kartu persetujuan (*approval card*) yang bisa kamu izinkan atau tolak.

## Why Kiosy

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Bring your own agents</h4>
      Jalankan bot menggunakan program dan akun AI yang sudah kamu miliki: Claude Code, Codex, Gemini, Cursor, GitHub Copilot, OpenCode, dan lainnya. Tanpa proxy pihak ketiga.
    </td>
    <td width="50%" valign="top">
      <h4>A team, not one chat</h4>
      Setiap bot punya nama, instruksi, model, dan folder kerja sendiri. Atur banyak bot sekaligus dalam satu workspace dan kolaborasikan dalam grup chat.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Agents with hands</h4>
      Bot dapat bekerja dengan browser, terminal, file lokal, serta terhubung ke berbagai aplikasi produktivitas setelah mendapat izinmu.
    </td>
    <td width="50%" valign="top">
      <h4>Local first, you stay in control</h4>
      Server harness berjalan lokal di komputer kamu (<code>127.0.0.1</code>). Riwayat chat dan API key tetap tersimpan aman di perangkatmu.
    </td>
  </tr>
</table>

## Install

| System | Download | How to install |
|---|---|---|
| **Ubuntu / Debian / Mint** (x64) | [`Kiosy-0.1.243-amd64.deb`](https://github.com/lutfipelangi/kiosy-releases/releases/download/v0.1.243/Kiosy-0.1.243-amd64.deb) | `sudo apt install -y ./Kiosy-0.1.243-amd64.deb` |
| **Other Linux** (x64) | [`Kiosy-0.1.243-x86_64.AppImage`](https://github.com/lutfipelangi/kiosy-releases/releases/download/v0.1.243/Kiosy-0.1.243-x86_64.AppImage) | `chmod +x Kiosy-0.1.243-x86_64.AppImage` lalu jalankan |
| **Windows** 10/11 (x64) | *Segera hadir* | Installer `.exe` akan dirilis di halaman ini |

<details>
<summary><b>Catatan instalasi Linux</b></summary>
<br>

- Pada **Ubuntu 24.04**, disarankan memakai paket **`.deb`** karena sistem membatasi sandbox untuk AppImage secara default.
- Jika AppImage memunculkan error `No suitable fusermount binary found`, install paket `fuse3` di distro kamu.
- Kiosy mendukung pengecekan pembaruan otomatis menggunakan metadata `latest-linux.yml` di setiap rilis terbaru.

</details>

## Features

| Feature | What you get |
|---|---|
| **Pilih model per bot** | Gunakan engine dan model berbeda untuk tiap bot dari satu tempat. |
| **Approval cards** | Bot meminta izin sebelum menjalankan perintah shell atau mengubah file penting. |
| **Board & Inbox** | Pantau status pekerjaan bot (*To do*, *Working*, *Needs you*, *Done*). |
| **Group chats & handoffs** | Gabungkan beberapa bot dalam satu ruang diskusi dan oper tugas antar bot. |
| **Memory & skills** | Bot mengingat konteks antar tugas dan mendukung instruksi khusus (`SKILL.md`). |
| **Backups** | Ekspor dan impor cadangan bot, pengaturan, dan riwayat chat dengan mudah. |

## Privacy

- **Lokal terlebih dahulu:** Riwayat chat, file kerja, dan API key kamu tetap disimpan di komputer lokal.
- **Tanpa perantara rahasia:** Pesan hanya dikirim ke layanan AI yang kamu pilih dan aktifkan sendiri.
- **Kontrol penuh:** Akses ke perintah sistem dan file hanya dijalankan setelah kamu menyetujuinya lewat kartu konfirmasi.

## FAQ

<details>
<summary><b>Apakah Kiosy gratis?</b></summary>
<br>
Ya, Kiosy dapat diunduh dan digunakan secara gratis. Biaya layanan AI mengikuti paket atau API key masing-masing penyedia yang kamu hubungkan.
</details>

<details>
<summary><b>Di mana saya bisa melaporkan bug atau meminta fitur?</b></summary>
<br>
Silakan buka halaman <a href="https://github.com/lutfipelangi/kiosy-releases/issues">Issues</a> di repositori ini. Jangan pernah menyertakan password, token, atau API key di dalam laporan issue.
</details>

<details>
<summary><b>Apakah versi Windows akan tersedia?</b></summary>
<br>
Ya, versi Windows (<code>.exe</code>) direncanakan menyusul dan akan dipublikasikan di halaman <a href="https://github.com/lutfipelangi/kiosy-releases/releases">Releases</a> ini.
</details>

## Feedback & Community

- **Website:** [kiosy.my.id](https://kiosy.my.id)
- **Laporkan Bug & Saran Fitur:** [GitHub Issues](https://github.com/lutfipelangi/kiosy-releases/issues)
- **Dukung Kiosy:** Beri ⭐ **Star** di [lutfipelangi/kiosy-releases](https://github.com/lutfipelangi/kiosy-releases)
