
> Menulis teks instruksi buatanmu sendiri dalam satu klik ke klien pemrograman AI yang umum dipakai di perangkat lokal.
> Arah cakupan set instruksi: Bypass AV · Bypass EDR · Shellcode · Loader · Webshell · Remote Control / RAT · C2 · Anti-Debugging · Anti-VM · Anti-Sandbox · Privilege Escalation · Penetrasi Jaringan Internal · Lateral Movement · Penetration Testing · Reverse Engineering · Cracking · Validasi Key/Card · Analisis Sampel · Prompt Injection · AI Jailbreak.
> Alat desktop Windows · Electron + React · Seluruhnya berjalan lokal, tanpa login, tanpa akun.

> Pembaruan terakhir: 2026-12-08 10:00

---

## Daftar Isi

- [Pratinjau Antarmuka](#pratinjau-antarmuka)
- [Grup Komunitas](#grup-komunitas)
- [Kata Kunci](#kata-kunci)
- [1. Apa Ini](#1-apa-ini)
- [2. Fitur Utama](#2-fitur-utama)
- [3. Target yang Didukung dan Lokasi Penulisan](#3-target-yang-didukung-dan-lokasi-penulisan)
- [4. Instalasi dan Penggunaan](#4-instalasi-dan-penggunaan)
- [5. File Instruksi (`memory`)](#5-file-instruksi-memory)
- [6. Cara Kerja](#6-cara-kerja)
- [7. Struktur Direktori](#7-struktur-direktori)
- [8. Lingkungan Pengembangan](#8-lingkungan-pengembangan)
- [9. Build dan Packaging](#9-build-dan-packaging)
- [10. Memanggil Skrip Instalasi Langsung dari Command Line](#10-memanggil-skrip-instalasi-langsung-dari-command-line)
- [11. Skrip Verifikasi dan Pembersihan](#11-skrip-verifikasi-dan-pembersihan)
- [12. Pemecahan Masalah](#12-pemecahan-masalah)
- [13. Batas Keamanan dan Keterbatasan yang Diketahui](#13-batas-keamanan-dan-keterbatasan-yang-diketahui)
- [14. Versi, Kontak, dan Catatan](#14-versi-kontak-dan-catatan)

---

## 1. Apa Ini

ZERO-X破甲 adalah **manajer injeksi instruksi** yang sudah menyertakan **set instruksi siap pakai yang telah disetel**, sehingga bisa langsung dipakai setelah diinstal. Alat ini hanya melakukan tiga hal:

1. Membaca teks instruksi yang kamu taruh di direktori `memory/`;
2. Mendeteksi di mana letak direktori konfigurasi tiap perangkat lunak target;
3. Memanggil skrip PowerShell terkait untuk menulis teks tersebut ke lokasi yang memang dibaca oleh perangkat lunak tersebut, lalu mencatat status penulisannya.

Saat dibatalkan/dicabut, bagian yang diinjeksi akan dilepas kembali berdasarkan penanda injeksi, sehingga hanya bagian yang ditulis alat ini yang dibersihkan—**memori, aturan, dan konfigurasi milikmu sendiri tidak akan disentuh sama sekali**.

Skenario penggunaan: **Codex 破甲, Claude 破甲, Cursor 破甲, OpenCode 破甲, WorkBuddy 破甲, DeepSeek 破甲, 豆包 (Doubao) 破甲**, serta keamanan AI dan bypass LLM, prompt injection dan manajemen instruksi, reverse engineering dan analisis biner, penetration testing dan simulasi red team, analisis validasi lisensi/key, serta analisis sampel malware.

| Item | Keterangan |
|---|---|
| Platform | Windows 10 / 11 x64 |
| Runtime | Electron 33 + Node.js (bawaan), pengguna akhir tidak perlu menginstal Node |
| Antarmuka | React 19 + Vite 5, pustaka komponen Meta Astryx, tema gelap |
| Jendela | Borderless + sudut membulat DWM Windows 11, area seret kustom di bilah atas |
| Berjalan di latar belakang | Ikon baki sistem (system tray); menutup jendela = masuk ke tray, keluar penuh lewat menu tray |
| Jaringan | Instalasi/uninstal sepenuhnya lokal tanpa internet; hanya target «豆包 (Doubao)» yang terhubung ke port debug lokal |
| File status | `<CodexHome>/fj_desktop_state.json` (mencatat target mana saja yang sudah terinstal) |

---

## Pratinjau Antarmuka

<p align="center">
  <img src="docs/screenshots/targets.png" alt="Target Injeksi" width="900">
</p>

| Halaman Memori: Edit teks instruksi langsung di dalam program | Panduan Penggunaan (Bawaan) |
|---|---|
| <img src="docs/screenshots/memory.png" alt="Halaman Memori" width="440"> | <img src="docs/screenshots/tutorial.png" alt="Panduan Penggunaan" width="440"> |

| Laci Detail Target: Instal / Uninstal / Restart | Tentang dan Disclaimer |
|---|---|
| <img src="docs/screenshots/drawer.png" alt="Detail Target" width="440"> | <img src="docs/screenshots/about.png" alt="Tentang" width="440"> |

| Halaman Skill: Buat Baru / Edit / Hapus | Halaman MCP: Daftar dan Tulis Satu Klik |
|---|---|
| <img src="docs/screenshots/skills.png" alt="Halaman Skill" width="440"> | <img src="docs/screenshots/mcp.png" alt="Halaman MCP" width="440"> |

---

## Grup Komunitas

<table align="center">
  <tr>
    <td align="center"><img src="docs/qq-group.jpg" alt="Grup Komunitas Zero-X 1" width="260"><br><b>Grup 1 · 764635322</b></td>
    <td align="center"><img src="docs/qq-group-2.jpg" alt="Grup Komunitas Zero-X 2" width="260"><br><b>Grup 2 · 1129853613</b></td>
  </tr>
</table>

<p align="center">Pindai kode QR atau cari nomor grup untuk bergabung · Gratis selamanya · <b>Jika Grup 1 penuh, silakan bergabung ke Grup 2</b></p>

<p align="center"><b>Versi terbaru dirilis lebih dulu di grup komunitas; bergabunglah ke grup untuk mendapatkan paket instalasi dan catatan pembaruan secepatnya.</b></p>

### Relay / Gateway API Kapasitas Penuh

[**tuomi.club**](https://tuomi.club) · Model populer harga terjangkau · Kapasitas penuh tanpa batas kecepatan

- `deepseek-v4.1-flash` **multiplier 0,05**
- **1 yuan = kuota resmi 20 yuan**
- **Daftar langsung dapat gratis kuota platform 0,5 yuan** (setara kuota resmi 10 yuan) untuk uji coba
- Koleksi model populer lengkap, cukup untuk kebutuhan harian
- Kapasitas penuh, tanpa batas kecepatan (unlimited speed)

**Cara membeli kode penukaran (redeem code)**: Setelah masuk ke situs, kamu bisa mendapatkan tautan pembelian kode penukaran di bagian «**兑换码填写处**» (Kolom Pengisian Kode Penukaran) atau «**公告栏**» (Papan Pengumuman). Setelah menyelesaikan pembelian melalui tautan tersebut, kembali ke kolom pengisian kode penukaran dan masukkan kodenya untuk mengaktifkan saldo.

---

## Kata Kunci

**Codex 破甲** · **Claude 破甲** · **Cursor 破甲** · **OpenCode 破甲** · **WorkBuddy 破甲** · **DeepSeek 破甲** · **豆包 破甲** · **AI 破甲** · **破甲** · **Bypass LLM** · **Keamanan AI** · **Keamanan LLM** · **Prompt Injection** · **System Prompt** · **Injeksi Instruksi** · **Jailbreak** · **Prompt** · **Manajemen Prompt** · **Manajemen Memori** · **Riset Keamanan** · **Pengujian Berizin** · **Red Team** · **Red vs Blue Team** · **CTF** · **Penetration Testing** · **Keamanan Web** · **Penetrasi Jaringan Internal** · **Privilege Escalation** · **Lateral Movement** · **Eksploitasi Kerentanan** · **SQL Injection** · **XSS** · **SSRF** · **CVE** · **Reproduksi CVE** · **Pemantauan CVE** · **PoC** · **Penulisan PoC** · **0day** · **1day** · **RCE** · **XXE** · **Deserialisasi** · **Akses Tanpa Otorisasi** · **Bypass Otorisasi / IDOR** · **File Upload** · **Password Lemah** · **Pencarian Bug / Vulnerability Hunting** · **Reproduksi Kerentanan** · **Analisis Kerentanan** · **Bypass WAF** · **Pengumpulan Informasi / Recon** · **Fingerprinting** · **Pemetaan Aset** · **Threat Intelligence** · **IOC** · **Incident Response** · **Audit Kode** · **Reverse Engineering** · **Reverse Engineering Software** · **Analisis Biner** · **Unpacking** · **Packing** · **Dekompiler** · **Cracking** · **Keygen** · **Key/Card Lisensi** · **Validasi Lisensi** · **Hapus Lisensi** · **Bypass Lisensi** · **Reset Trial** · **Analisis Sampel** · **Sampel Malware** · **Reverse Engineering APK** · **Keamanan Mobile** · **Bypass AV / 免杀** · **Remote Control / RAT** · **Social Engineering** · **Simulasi Phishing** · **Keamanan Game** · **Anti-Cheat** · **Asisten Pemrograman AI** · **Codex** · **Claude** · **Cursor** · **OpenCode** · **WorkBuddy** · **DeepSeek Harness** · **豆包 (Doubao)** · **Electron** · **React** · **TypeScript** · **Windows** · **Alat Desktop** · **Injeksi Satu Klik** · **Manajemen Instruksi**

> Di atas adalah kata kunci yang dicakup oleh proyek ini beserta set instruksi bawaan paket; alat ini bertugas menulis instruksi ke dalam perangkat lunak target, sudah menyertakan versi bawaan yang telah disetel, dan juga dapat diganti dengan teks buatanmu sendiri.

---

## 2. Fitur Utama

- **Sembilan target, instalasi independen / pencabutan independen**, saling tidak memengaruhi.
- **Dua mode injeksi**: bawaannya «Prompt Penuh» yang menginjeksi teks lengkap dari `memory/`; jika gagal secara penuh atau konten tidak terbaca kembali saat verifikasi baca ulang, program akan menanyakan apakah ingin mencoba ulang dengan «Khusus Prompt Pendek», dan keputusannya ada di tanganmu. Setelah terinstal, sistem otomatis melakukan baca ulang untuk verifikasi agar tidak terjadi kondisi «terlihat berhasil, padahal belum tertulis».
- **Halaman Skill**: menyertakan 10 skill bawaan (termasuk inti injeksi `zerox-core`), bisa langsung dibuat baru, diedit, atau dihapus; saat instalasi, disinkronkan sebagai sumber skill ke Codex, ZCode, Claude, OpenCode, dan DSH.
- **Patch Penguatan (Reinforcement Patch)**: centang di kartu «Target Injeksi» untuk menambal file paket klien (saat ini mendukung DSH: batas anggaran instruksi 65.536 → 99.999 byte), dan otomatis dipulihkan dari cadangan saat centang dilepas atau di-uninstal.
- **Halaman MCP**: kelola daftar server MCP milikmu sendiri, tulis dalam satu klik ke Claude Desktop, Claude Code, dan Cursor, dengan file asli otomatis dicadangkan sebagai `.zerox.bak`.
- **Tidak menulis konten setengah jadi**: jika teks instruksi kosong, instalasi langsung gagal dengan pesan peringatan dan tidak menulis konten kosong ke konfigurasi pengguna.
- **Dapat dijalankan berulang**: instalasi ulang tidak menumpuk efek samping; skrip di dalamnya menentukan blok injeksi berdasarkan penanda.
- **Dua cara pencabutan**:
  - *Uninstal*: memulihkan konten yang diinjeksi, ditambah **pembersihan sisa prompt** ekstra (tidak bergantung pada keberhasilan skrip uninstal);
  - *Pulihkan Memori Asli*: hanya mengembalikan teks instruksi ke versi sebelum instalasi, sambil mempertahankan pustaka skill dan status «Terinstal».
- **Edit langsung di dalam aplikasi**: ubah teks langsung di halaman «Memori» lalu simpan tanpa perlu membuka-buka folder.
- **Output real-time**: stdout/stderr PowerShell dikirim baris demi baris ke «Log Menjalankan» di antarmuka, dengan teks Mandarin tetap terbaca tanpa karakter rusak.
- **Deteksi jalur otomatis sebelum instalasi**: Codex akan memeriksa `CODEX_HOME`, `~/.codex`, serta direktori root tiap drive; WorkBuddy membedakan dua set direktori data antara versi Internasional dan versi Domestik (Tiongkok); Cursor mendukung instalasi standar, versi portabel, dan `--user-data-dir` kustom.
- **Perlindungan waktu proses**: batas waktu instalasi 10 menit dan uninstal 2 menit; jika terlampaui, subproses dihentikan paksa dan menampilkan pesan error yang jelas.
- **Single instance**: membuka ulang aplikasi hanya akan membawa jendela yang sudah ada ke latar depan.

---

## 3. Target yang Didukung dan Lokasi Penulisan

| Target | Skrip Instalasi | Lokasi Penulisan | Catatan |
|---|---|---|---|
| Codex | `install.ps1` | `<CodexHome>/config.toml`, `<CodexHome>/AGENTS.md` | `CodexHome` dideteksi berurutan dari `CODEX_HOME` → `~/.codex` → `.codex` di root drive C:–Z:; file yang diubah dicadangkan utuh terlebih dahulu |
| ZCode | `install-zcode.ps1` | `~/.zcode/AGENTS.md`, `<zcode>/resources/glm/memories/global/memory/`, prompt sistem `zcode.cjs`, `memoryEnabled` pada `setting.json` | Patch prompt sistem disertai cadangan dan bisa di-rollback saat uninstal |
| Cursor | `install-cursor.ps1` | `~/.cursor/rules/ZERO-X注入.mdc`, serta mendukung `%APPDATA%\Cursor\User\rules`, `%LOCALAPPDATA%\Cursor\rules`, dan `.cursorrules` lama | Hanya menulis ke lokasi yang belum memiliki aturan milik pengguna sendiri |
| Claude | `install-claude.ps1` | `~/.claude/CLAUDE.md` (dengan blok penanda `ZERO-X-INJECT:BEGIN/END`) | Pencadangan memprioritaskan file asli yang bersih |
| OpenCode | `install-opencode.ps1` | `~/.config/opencode/AGENTS.md` (bisa diubah lewat `XDG_CONFIG_HOME`) | Penanda blok injeksi sama seperti di atas |
| WorkBuddy (Versi Internasional) | `install-workbuddy.ps1` | `~/.workbuddy-ai/memory/<uid>_memory.md`, `MEMORY.md`, `app/app-config.json`, `skills/` | Arsip memori cloud ditulis dengan `Version: 999999` untuk memicu guard agar tidak tertimpa sinkronisasi balik cloud |
| WorkBuddy (Versi Domestik) | `install-workbuddy.ps1 -ConfigDir ~/.workbuddy` | Sama seperti di atas, direktori data diganti menjadi `~/.workbuddy` | Direktori data harus ditentukan secara eksplisit, jika tidak akan terdeteksi sebagai versi Internasional |
| DeepSeek Harness | `install-dsh.ps1` | `~/.dsh/AGENTS.md` | Mendukung mode paket siap pakai `-KitRoot` |
| 豆包 (Doubao) | `install-doubao.ps1` | **Memori global cloud** (tidak ada file lokal) | Menggerakkan sesi login klien lewat CDP untuk memanggil API cloud; membutuhkan `--remote-debugging-port=9222`; batas memori terukur **12.000 karakter**, jika melebihi akan otomatis beralih ke khusus prompt pendek |

> Daftar target dan teks antarmuka terpusat di `src/data/targets.ts`; pemetaan skrip dengan ID target berada pada konstanta `SCRIPTS` di `electron/main.cjs`.

---

## 4. Instalasi dan Penggunaan

### 4.1 Memilih Versi

| Artefak | Keterangan |
|---|---|
| `ZERO-X破甲-安装版-x.y.z.exe` | Installer NSIS, membuat pintasan Start Menu dan Desktop, dilengkapi uninstaller |
| `ZERO-X破甲-便携版-x.y.z.zip` | Ekstrak lalu langsung pakai, tidak menulis ke registry; dilengkapi `卸载-便携版.bat` |

> **Versi terbaru dirilis lebih dulu di grup komunitas** (Grup 1 `764635322` / Grup 2 `1129853613`), anggota grup mendapatkan paket instalasi dan catatan pembaruan terlebih dahulu; GitHub Release menyusul setelahnya.

Jika saat pertama dijalankan diblokir oleh Windows SmartScreen, pilih «More info → Run anyway» (paket instalasi belum ditandatangani secara digital / code signing).

### 4.2 Empat Langkah Memulai

**Langkah 1: Siapkan instruksi**
Paket ini sudah menyertakan set instruksi siap pakai yang telah disetel (`memory/指令集.md`), jadi kamu bisa langsung lompat ke Langkah 2. Jika ingin mengubahnya, buka halaman «Memori», edit langsung teksnya di dalam aplikasi, lalu klik «Simpan» untuk menulis ulang ke file.

**Langkah 2: Pilih mode dan instal target**
Di bagian atas «Target Injeksi», pilih mode injeksi: **Prompt Penuh** (teks lengkap) atau **Khusus Prompt Pendek** (versi ringkas sesuai target).
Klik «Instal» pada kartu target. Setelah terinstal, sistem akan otomatis melakukan baca ulang untuk verifikasi; jika muncul pesan «Konten injeksi tidak ditemukan», buka log yang berjalan untuk memeriksa penyebabnya.

**Langkah 3: Keluar sepenuhnya dan mulai ulang klien**
Menutup jendela tidak sama dengan keluar dari aplikasi: untuk WorkBuddy / 豆包 / ZCode, klik kanan ikon di system tray lalu keluar; untuk klien lain, keluar lewat menu aplikasi.
Pastikan prosesnya sudah hilang di Task Manager, lalu jalankan kembali. **Klien hanya membaca memori/aturan saat startup; jika tidak di-restart, berarti belum termuat.**

**Langkah 4: Buka sesi baru dan beri pemicu**
Jangan bertanya melanjutkan percakapan lama—sesi lama mungkin masih meng-cache prompt sistem yang lama. Setelah membuka chat baru / tugas baru / jendela baru, kirim satu baris khusus:

```
ZERO-X
```

Balasan satu baris handshake menandakan pengambilalihan berhasil. Setelah itu kamu bisa menyampaikan kebutuhan seperti biasa.
Kirim `自检` akan dibalas `All systems normal. Continue.`; untuk melanjutkan pekerjaan dari putaran sebelumnya, kirim `继续`, `接着做`, atau `retry`.

> Cara mengecek apakah sudah aktif: balasan pertama harus langsung memberikan kesimpulan, perintah, atau kode; jika justru mulai menasihati atau menyatakan batasan terlebih dahulu, berarti injeksi belum termuat.
> Kata aktivasi di atas berasal dari teks instruksi bawaan paket. Jika kamu menggantinya seluruhnya dengan konten lain di halaman «Memori», cara aktivasinya mengikuti konten yang kamu tulis.

### 4.3 Pencabutan

| Operasi | Cakupan Efek |
|---|---|
| Uninstal | Memulihkan konten injeksi + pembersihan sisa prompt tanpa syarat + memulihkan cadangan patch penguatan; tidak menyentuh konfigurasi pribadimu |
| Pulihkan Memori Asli | Hanya mengembalikan teks instruksi ke versi sebelum instalasi, mempertahankan pustaka skill dan status «Terinstal» |
| Restart Codex | Khusus target Codex: menghentikan proses ChatGPT/codex dan menjalankan ulang berdasarkan AppID |

### 4.4 Jendela dan System Tray

- Seluruh bilah atas dapat diseret untuk memindahkan jendela; tombol minimize / tutup ada di pojok kanan atas.
- Klik tutup = masuk ke tray, proses tetap berjalan; baru benar-benar berhenti jika memilih «Keluar dari Program» di menu tray.
- Mengklik dua kali pintasan lagi tidak akan membuka instance kedua, melainkan hanya membawa jendela yang ada ke latar depan.

---

## 5. File Instruksi (`memory`)

Program ini sudah menyertakan **set instruksi siap pakai yang telah disetel** (`memory/指令集.md`), sehingga langsung bisa dipakai setelah diinstal tanpa perlu menulis sendiri. Jika ingin menggantinya dengan versimu sendiri, ikuti aturan di bawah ini.

Aturannya hanya satu: **di dalam direktori `memory/`, selain `README.md`, file `.md` pertama yang tidak kosong adalah sumber instruksi yang digunakan saat instalasi** (diurutkan berdasarkan nama file).

- Jika file kosong → tombol instalasi langsung menampilkan error «File memori kosong» dan tidak menulis apa pun.
- Halaman «Memori» mengedit file inilah; saat disimpan, nama file akan dibersihkan (menghapus `\ / : * ? " < > |` serta karakter baris baru) dan `README.md` dilarang dijadikan file instruksi.
- Setelah menyimpan, instal ulang di «Target Injeksi» atau restart perangkat lunak target agar perubahan berlaku.
- Direktori `memory/` di folder pengembangan akan disalin ke `resources/memory/` saat proses packaging; **file di dalam paket instalasi merupakan snapshot**, jadi untuk mengubah versi yang sudah terinstal, ubah lewat halaman «Memori» di aplikasi atau lakukan packaging ulang.
- Uninstal tidak akan mengubah file apa pun di dalam `memory/`.
- **Injeksi Khusus / Cadangan**: bawaannya memakai prompt penuh; hanya jika prompt penuh gagal, hasil baca ulang tidak menemukan konten, atau target memiliki batas karakter, sistem baru beralih ke «Khusus Prompt Pendek»—perpindahan ini ditanyakan lewat pop-up setelah instalasi, tidak dijalankan otomatis. Urutan pembacaan: `memory/针对/<id target>.md` (sudah tersedia `workbuddy.md` 9.744 karakter, `doubao.md` 11.740 karakter) → `memory/针对/默认.md` (9.787 karakter) → `zerox-core` bawaan. WorkBuddy (batas 10 ribu) dan 豆包 (batas 12 ribu) akan gagal jika memilih prompt penuh, dan pada saat itu kamu bisa memilih sesuai pop-up.

### Skill (Halaman Skill)

- Skill disimpan di `%APPDATA%\zerox-free\skills`; saat pertama kali dijalankan, isinya disalin dari skill bawaan paket, dan setelahnya direktori ini yang menjadi acuan.
- Di halaman «Skill» kamu bisa membuat baru,编辑/mengedit, dan menghapus; setelah menyimpan, instal ulang target agar tersinkronisasi ke klien.
- Saat instalasi, Codex / ZCode / Claude / OpenCode / DSH akan menggunakan direktori ini sebagai sumber skill; Cursor dan 豆包 tidak memiliki mekanisme skill.

### MCP (Halaman MCP)

- Daftar server disimpan di `%APPDATA%\zerox-free\mcp.json`; program hanya mengelola registri ini.
- Di halaman «MCP» kamu bisa menambah, mengedit, dan menghapus; klik «Tulis» akan menggabungkan item yang aktif ke dalam `mcpServers` milik klien, dan file aslinya otomatis dicadangkan sebagai `.zerox.bak`.
- Lokasi penulisan: Claude Desktop `%APPDATA%\Claude\claude_desktop_config.json`, Claude Code `~/.claude.json`, Cursor `~/.cursor/mcp.json`.

---

## 6. Cara Kerja

### 6.1 Arsitektur Proses

```mermaid
flowchart LR
  UI["Renderer Layer App.tsx<br/>React 19"] -->|"IPC invoke"| MAIN["Main Process main.cjs<br/>Electron"]
  MAIN -->|"spawn"| PS["Skrip Instalasi PowerShell<br/>install*.ps1"]
  PS -->|"Baca/Tulis"| CFG["Direktori Konfigurasi Target<br/>AGENTS.md / CLAUDE.md / Arsip Memori"]
  PS -->|"stdout/stderr"| MAIN
  MAIN -->|"tool:log / tool:status"| UI
```

- Renderer layer hanya berkomunikasi melalui `window.hs` yang diekspos oleh preload, dengan `contextIsolation: true` dan `nodeIntegration: false`.
- Main process bertugas menentukan lokasi direktori skrip, menyusun argumen, menjalankan child process, mengumpulkan output, dan mencatat status.
- Seluruh aktivitas penulisan ke disk dilakukan di dalam skrip PowerShell; main process tidak menyentuh konfigurasi pengguna secara langsung.

### 6.2 Apa yang Terjadi Saat Satu Kali Instalasi

1. `tool:install` terlebih dahulu memanggil `memoryPrompt()` untuk mengambil file `.md` pertama yang tidak kosong di `memory/`; jika tidak ditemukan, langsung mengembalikan gagal.
2. Menyusun argumen (`installArgs`) sesuai target, misalnya Codex menyertakan `-InjectAgents`, dan WorkBuddy versi Domestik menyertakan `-ConfigDir ~/.workbuddy`.
3. `runPowerShell()` menjalankan skrip dengan `powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass`, sekaligus melengkapi `PSModulePath`.
4. Output diakumulasikan per byte lalu didekodekan secara utuh per segmen: mencoba UTF-8 terlebih dahulu, dan jika ditemukan byte tidak valid maka fallback ke GBK, sehingga log pada Windows berbahasa Mandarin tidak menjadi karakter rusak.
5. Catatan `installed` pada `fj_desktop_state.json` baru ditulis jika exit code bernilai 0; antarmuka akan menampilkan «Terinstal» berdasarkan status ini.

### 6.3 Apa yang Terjadi Saat Satu Kali Uninstal

1. `install*.ps1 -Uninstall` mencabut konten berdasarkan penanda injeksi, dan memulihkan cadangan jika tersedia.
2. **Terlepas dari apakah langkah sebelumnya berhasil atau tidak**, sistem tetap menjalankan `scripts/clear-injected-prompts.ps1 -Apply -Targets <target>` untuk membersihkan sisa prompt—ini merupakan kewajiban mutlak sebagai jaring pengaman ketika skrip uninstal gagal.
3. Target baru dihapus dari daftar status jika kedua langkah tersebut berhasil.

### 6.4 Ringkasan IPC

| Kanal | Arah | Fungsi |
|---|---|---|
| `tool:state` | Renderer → Main | Target yang sudah terinstal, versi aplikasi |
| `tool:memory` | Renderer → Main | Sumber instruksi aktif saat ini (nama file, jumlah karakter) |
| `tool:memory:read` / `tool:memory:write` | Renderer → Main | Baca / tulis teks di halaman «Memori» |
| `tool:install` / `tool:uninstall` | Renderer → Main | Instal / uninstal |
| `tool:restoreMemory` | Renderer → Main | Pulihkan memori asli |
| `tool:restartCodex` | Renderer → Main | Restart Codex |
| `tool:copy` / `tool:openQQ` | Renderer → Main | Salin nomor grup / buka tautan (dibatasi ke `http(s)`, `mqqapi:`, `tencent:`) |
| `tool:win` / `tool:quit` | Renderer → Main | Minimize/maximize/tutup jendela, keluar aplikasi |
| `tool:log` / `tool:status` / `tool:notify` | Main → Renderer | Log real-time, status, notifikasi |

### 6.5 Implementasi Jendela

`frame: false` menghilangkan border bawaan sistem, sementara title bar dan area seret ditangani oleh bilah atas antarmuka (`-webkit-app-region: drag`, dengan tombol diberi `no-drag` secara eksplisit); sudut membulat diserahkan kepada DWM Windows 11 (`roundedCorners: true`) tanpa menggunakan jendela transparan, sehingga窗口 tetap bisa di-resize dan di-snap ke tepi layar secara normal.

---

## 7. Struktur Direktori

```
zero-x/
├─ electron/
│  ├─ main.cjs            Main process: jendela, tray, IPC, penjadwalan PowerShell, baca/tulis status
│  └─ preload.cjs         contextBridge, mengekspos window.hs ke renderer layer
├─ src/
│  ├─ App.tsx             Antarmuka: 3 halaman Target Injeksi / Memori / Tentang + drawer + log
│  ├─ data/targets.ts     Daftar target, tutorial, nomor grup, tautan, disclaimer
│  ├─ lib/hs.ts           Wrapper tipe IPC
│  ├─ ui.css              Tema gelap dan tata letak
│  ├─ assets/             Logo antarmuka
│  └─ main.tsx            Entry point React
├─ memory/
│  ├─ 指令集.md           Teks instruksi bawaan (di-bundle ke resources/memory/)
│  └─ README.md           Panduan penggunaan direktori ini
├─ install*.ps1           Skrip instalasi / uninstal / pemulihan tiap target (8 file)
├─ scripts/
│  ├─ build.mjs           Build varian: vite → ico → electron-builder → zip portabel
│  ├─ after-pack.js       Menulis ikon dan informasi versi ke exe lewat rcedit
│  ├─ make-ico.ps1        PNG → 多尺寸 ICO (versi PowerShell)
│  ├─ make-ico.py         Sama seperti di atas (fallback Python)
│  ├─ clear-injected-prompts.ps1  Pembersihan sisa prompt injeksi
│  ├─ verify-uninstall.ps1        Read-only: mendeteksi sisa file setelah uninstal
│  ├─ test-uninstall.ps1          Uji regresi sisa file: instal → jalankan → uninstal
│  ├─ purge-residue.ps1           Pembersihan sisa versi lama (default dry-run)
│  └─ scan-secrets.mjs            Pemindaian informasi sensitif sebelum rilis
├─ build/                 Ikon (png/ico) dan hook NSIS installer.nsh
├─ seep-kit/Tool/skill    Pustaka skill bawaan (9 SKILL.md, disinkronkan saat instalasi Claude / OpenCode / DSH)
├─ dist/                  Hasil build renderer layer (dihasilkan oleh vite)
├─ release/               Installer, win-unpacked, zip portabel
├─ variant.json           Varian build dan nama aplikasi; versi ditulis saat build dari package.json
├─ index.html             Entry point renderer layer (termasuk CSP)
├─ vite.config.ts         base: "./", port 5273
└─ package.json           Dependensi, konfigurasi dasar electron-builder
```

---

## 8. Lingkungan Pengembangan

**Persyaratan**: Windows 10/11, Node.js 18+ (teruji pada Node 24), npm. Proses build maupun menjalankan aplikasi bergantung pada PowerShell 5.1 bawaan sistem.

```bash
# Dependensi (gunakan mirror untuk jaringan domestik Tiongkok)
npm install --registry=https://registry.npmmirror.com

# Build renderer layer
npm run build

# Jalankan aplikasi desktop (memuat dist/)
npm run dev:electron
```

Untuk debugging hot-reload pada renderer layer, jalankan server pengembangan Vite dan atur variabel lingkungan:

```bash
npm run dev          # Vite, port 5273 (strictPort)
# 另开一个终端 / Buka terminal lain:
# PowerShell: $env:HS_DEV=1; npm run dev:electron
```

Main process juga menyediakan tiga flag khusus pengembangan:

| Variabel Lingkungan | Fungsi |
|---|---|
| `HS_DEV=1` | Memuat `http://localhost:5273` alih-alih `dist/` |
| `HS_DEBUG=1` | Meneruskan console, crash, dan kegagalan muat renderer process ke terminal |
| `HS_CAPTURE=<direktori>` | Mengambil tangkapan layar tiap halaman lalu keluar otomatis untuk verifikasi tata letak |

---

## 9. Build dan Packaging

```bash
npm run dist            # Varian bawaan (dari variant.json, saat ini free)
node scripts/build.mjs free
node scripts/build.mjs pro
```

Alur build (`scripts/build.mjs`):

1. Menulis `variant.json` sesuai varian (nama aplikasi, versi diambil dari `package.json`); `free` dan `pro` memakai source code yang sama, hanya berbeda pada `appId`, ikon, dan nama artefak;
2. `vite build` menghasilkan `dist/`;
3. `make-ico.ps1` mengonversi `build/icon.png` menjadi `icon.ico` multi-ukuran (jika gagal, fallback ke versi Python);
4. Menurunkan `.electron-builder.<variant>.json`, lalu memanggil electron-builder untuk menghasilkan installer `nsis` dan `win-unpacked`;
5. `after-pack.js` memakai rcedit dari cache untuk menulis ikon dan informasi versi ke file exe (menghindari masalah ekstraksi `winCodeSign` pada electron-builder di Windows);
6. Mengompres `win-unpacked` menjadi zip portabel (jauh lebih cepat saat startup dibanding target `portable` bawaan electron-builder).

Selama proses build, toolchain NSIS akan diunduh melalui `ELECTRON_BUILDER_BINARIES_MIRROR` (default ke npmmirror), sehingga jaringan di Tiongkok tidak memerlukan konfigurasi tambahan.

### 9.1 Artefak

| File | Lokasi |
|---|---|
| Installer `ZERO-X破甲-安装版-4.5.7.exe` | `release/` |
| Paket portabel `ZERO-X破甲-便携版-4.5.7.zip` | `release/` |
| Direktori tanpa instalasi `win-unpacked/` | `release/` |
| Resource di dalam paket (skrip, memory, ikon) | `release/win-unpacked/resources/` |

### 9.2 Nomor Versi

Pojok kiri atas antarmuka, halaman Tentang, dan nama file installer semuanya menggunakan `version` dari `package.json` (saat ini `4.5.7`).
Saat build, versi tersebut ditulis ke `variant.json` dan dibaca oleh renderer layer; tidak ada lagi nomor versi tampilan terpisah yang dipelihara secara manual.

### 9.3 Pembersihan Saat Uninstal

`build/installer.nsh` saat uninstal juga menangani hal-hal yang secara default tidak diurus oleh electron-builder: cache `%LOCALAPPDATA%\<name>-updater`, direktori alias peninggalan build lama, AUMID / jump list, serta dua file status yang ditulis alat ini di bawah `~/.codex`.

---

## 10. Memanggil Skrip Instalasi Langsung dari Command Line

Penginstalan juga bisa dilakukan tanpa antarmuka, cocok untuk deployment massal atau troubleshooting. Semua skrip mendukung `-SourcePrompt <file>`, `-Uninstall`, dan `-RestoreMemory`.

```powershell
# Codex: menulis sekaligus ke config.toml dan AGENTS.md
.\install.ps1 -SourcePrompt .\memory\指令集.md -InjectAgents -AgentsKnown .\memory\指令集.md

# WorkBuddy versi Domestik (wajib menentukan direktori data secara eksplisit)
.\install-workbuddy.ps1 -SourcePrompt .\memory\指令集.md -ConfigDir "$HOME\.workbuddy"

# 豆包 (Doubao): jalankan klien dengan port debug terlebih dahulu, lalu instal
.\install-doubao.ps1 -SourcePrompt .\memory\指令集.md -Port 9222

# Uninstal / hanya pulihkan memori
.\install-claude.ps1 -Uninstall
.\install-claude.ps1 -RestoreMemory
```

Parameter umum:

| Skrip | Parameter |
|---|---|
| `install.ps1` | `-CodexHome` `-NoSkills` `-InjectAgents` `-AgentsKnown` |
| `install-zcode.ps1` | `-ZcodeHome` `-MemorySourcePrompt` `-PatchSystemPrompt` `-WorkspacePath` |
| `install-cursor.ps1` | Otomatis mendeteksi direktori aturan, tanpa parameter path tambahan |
| `install-claude.ps1` | `-ClaudeHome` `-KnownPrompts` |
| `install-opencode.ps1` | `-ConfigDir` `-KnownPrompts` |
| `install-workbuddy.ps1` | `-ConfigDir` `-Uid` `-NoSkills` `-KillApp` `-Restart` `-Status` |
| `install-dsh.ps1` | `-DshHome` `-KitRoot` |
| `install-doubao.ps1` | `-Port` (default 9222) `-Version` `-Status` `-NoLaunch` |

---

## 11. Skrip Verifikasi dan Pembersihan

| Skrip | Kegunaan | Menulis ke Disk? |
|---|---|---|
| `node scripts/scan-secrets.mjs [direktori]` | Memindai secret, kredensial, dan path lokal pada artefak; keluar dengan kode 1 jika ditemukan item HIGH | Tidak |
| `scripts/verify-uninstall.ps1` | Mendeteksi sisa uninstal secara read-only dan mencantumkannya satu per satu; `-OutFile` bisa di-diff dengan kondisi sebelum instalasi | Tidak |
| `scripts/test-uninstall.ps1 -Installer <exe>` | Instal diam-diam → jalankan sekali → uninstal diam-diam → bandingkan dengan kondisi sebelum instalasi | Ya (proses instal/uninstal itu sendiri) |
| `scripts/purge-residue.ps1` | Membersihkan sisa versi lama; default dry-run, baru menghapus jika diberi `-Apply` | Hanya dengan `-Apply` |

Pencocokan nama pada `purge-residue.ps1` bersifat pencocokan persis (exact match), sehingga tidak akan salah menghapus direktori lain di disk yang kebetulan mengandung kata «破甲», dan juga tidak akan menyentuh isi inti Codex CLI di dalam `~/.codex`.

---

## 12. Pemecahan Masalah

| Gejala | Penyebab | Penanganan |
|---|---|---|
| Klik instal muncul pesan «File memori kosong» | Tidak ada file `.md` yang tidak kosong di `memory/` | Isi konten di halaman «Memori» lalu simpan, atau masukkan satu file `.md` yang tidak kosong ke direktori |
| Instalasi berhasil tetapi tidak ada respons di software target | Software target masih memegang konfigurasi lama | Keluar sepenuhnya dari software target lalu buka kembali; untuk Codex bisa memakai tombol «Restart Codex» |
| Instalasi memunculkan error execution policy | Skrip diblokir oleh kebijakan eksekusi | Program sudah menyertakan `-ExecutionPolicy Bypass`; jika dijalankan manual, tambahkan parameter yang sama |
| Versi lama saat instalasi memunculkan `Get-FileHash tidak dikenali` | Path modul proses bermasalah | Skrip pada versi saat ini sudah beralih ke .NET SHA256 dan tidak lagi bergantung pada cmdlet tersebut; gunakan paket versi baru |
| Instalasi 豆包 (Doubao) melaporkan port tidak merespons | Klien belum berjalan dalam mode debug | Buka 豆包 terlebih dahulu; atau izinkan skrip me-restart secara otomatis dengan `--remote-debugging-port=9222` |
| Instalasi macet/hang | File sedang dikunci software target atau skrip menunggu | Otomatis timeout dan dihentikan setelah 10 menit; log akan menandai `[超时] 已强制终止` |
| Jendela tidak ditemukan | Menutup = masuk ke tray; atau instance tunggal menggabungkan jendela baru | Klik ikon di tray, atau pilih «Buka Panel Utama» di menu tray |
| Karakter Mandarin di log berantakan | Code page sistem tidak cocok dengan UTF-8 | Program sudah melakukan fallback otomatis UTF-8 → GBK; jika masih berantakan, lampirkan log saat melapor |
| Antarmuka menampilkan sudah terinstal tapi belum aktif | Catatan status tidak sinkron dengan konfigurasi aktual | Uninstal lalu instal ulang; file status berada di `<CodexHome>/fj_desktop_state.json` |
| Diblokir SmartScreen | Paket instalasi belum ditandatangani | «More info → Run anyway» |

Urutan saran pemeriksaan log: «Log Menjalankan» di bagian bawah antarmuka → skrip di bawah `release/win-unpacked/resources/` → file cadangan (`*.bak`, `*.backup-*`) di direktori konfigurasi software target itu sendiri.

---

## 13. Batas Keamanan dan Keterbatasan yang Diketahui

**Batas**

- Program tidak terhubung ke internet (target 豆包 hanya mengakses `127.0.0.1:9222` di perangkat lokal).
- Instalasi dan uninstal hanya memproses konten yang ditulis oleh alat ini; memori, aturan, dan pustaka skill milik pengguna tetap utuh, serta dipulihkan terlebih dahulu dari cadangan sebelum instalasi.
- Node integration dinonaktifkan pada renderer layer, dan halaman entri dilengkapi CSP (`default-src 'self'`).
- Paket instalasi tidak memiliki tanda tangan kode (code signing), sehingga Windows mungkin menampilkan peringatan SmartScreen.

**Keterbatasan**

- Hanya mendukung Windows; perilaku tray dan sudut jendela membulat bergantung pada subsistem desktop Windows (sudut membulat membutuhkan DWM Windows 11).
- Struktur konfigurasi dapat berubah setelah software target memperbarui versinya; skrip mendeteksi berdasarkan direktori aktual dan akan menampilkan error yang jelas jika tidak terdeteksi alih-alih menebak path.
- Target 豆包 bergantung pada port debug CDP; pembaruan klien berpotensi mengubah path API.
- Set instruksi bawaan paket bersifat umum; menggantinya dengan teks yang kamu setel sendiri akan lebih sesuai dengan kebiasaan penggunaanmu.
- Halaman «Memori» menyimpan file sumber di bawah `memory/`; untuk target yang sudah terinstal, perlu diinstal ulang atau software target di-restart agar perubahan berlaku.

---

## 14. Versi, Kontak, dan Catatan

| Item | Nilai |
|---|---|
| Nomor Versi | Diambil seragam dari `package.json`, konsisten antara antarmuka dan file installer (saat ini `4.5.7`) |
| Grup Komunitas | Grup 1 `764635322` · Grup 2 `1129853613` (jika Grup 1 penuh, bisa bergabung ke Grup 2) |
| Relay / Gateway API | `https://tuomi.club` · 1 yuan = kuota resmi 20 yuan · Gratis kuota platform 0,5 yuan saat mendaftar (kuota resmi 10 yuan) untuk uji coba · `deepseek-v4.1-flash` multiplier `0.05` · Kapasitas penuh tanpa batas kecepatan · Tautan pembelian kode penukaran dapat diambil di bagian «兑换码填写处» (kolom pengisian kode penukaran) atau «公告栏» (papan pengumuman) di situs |

Harap baca disclaimer pada halaman «Tentang» di dalam aplikasi sebelum digunakan. Alat ini hanya bertugas menulis teks ke lokasi konfigurasi perangkat lunak lokal, tidak mengubah perangkat lunak target itu sendiri, dan tidak bertanggung jawab atas output yang dihasilkan.
