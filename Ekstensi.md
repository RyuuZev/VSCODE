# 🧩 VS Code Extensions untuk Programmer

Panduan ekstensi VS Code yang berguna.

---

## 🔴 Ekstensi Krusial

Ekstensi ini **wajib dipasang**. Langsung berpengaruh pada kecepatan, akurasi, dan konsistensi kode.

---

### 🤖 AI & Autocomplete

---

#### GitHub Copilot
**ID:** `GitHub.copilot`

AI coding assistant dari GitHub. Auto-complete kode berbasis konteks, generate fungsi dari komentar, dan bantu debug.

**Cara pakai:**
- Cukup mulai mengetik — Copilot akan muncul otomatis sebagai ghost text abu-abu
- Tekan `Tab` untuk menerima saran, `Esc` untuk menolak
- Tekan `Alt + ]` / `Alt + [` untuk ganti saran alternatif
- Tulis komentar deskriptif seperti `// fungsi untuk validasi email` lalu Enter — Copilot akan generate kodenya
- Buka **Copilot Chat** (`Ctrl + Shift + I`) untuk tanya langsung seperti chat AI

> 💡 Makin detail komentarmu, makin akurat saran Copilot-nya.

---

### ✍️ Formatting & Linting

---

#### Prettier – Code Formatter
**ID:** `esbenp.prettier-vscode`

Auto-format kode supaya konsisten dan rapi setiap kali save. Tidak perlu debat soal style di tim.

**Cara pakai:**
- Buka `settings.json` dan tambahkan:
  ```json
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
  ```
- Format manual: `Shift + Alt + F`
- Buat file `.prettierrc` di root proyek untuk konfigurasi custom:
  ```json
  {
    "semi": false,
    "singleQuote": true,
    "tabWidth": 2
  }
  ```

> 💡 Tambahkan `.prettierignore` untuk file yang tidak mau diformat (seperti `node_modules`).

---

#### ESLint
**ID:** `dbaeumer.vscode-eslint`

Deteksi bug dan pelanggaran style di JavaScript/TypeScript secara real-time. Bantu tangkap error sebelum runtime.

**Cara pakai:**
- Pastikan sudah ada `eslint` di proyek: `npm install eslint --save-dev`
- Error otomatis muncul sebagai garis merah/kuning di editor
- Hover di baris error untuk lihat detail masalah
- Klik 💡 (lightbulb) atau tekan `Ctrl + .` untuk auto-fix
- Fix semua sekaligus via Command Palette (`Ctrl + Shift + P`) → `ESLint: Fix all auto-fixable Problems`

> 💡 Kombinasikan dengan Prettier menggunakan `eslint-config-prettier` agar tidak konflik.

---

#### EditorConfig for VS Code
**ID:** `EditorConfig.EditorConfig`

Baca file `.editorconfig` untuk sinkronisasi style (spasi, tab, line ending) antar editor dan anggota tim.

**Cara pakai:**
- Buat file `.editorconfig` di root proyek:
  ```ini
  root = true

  [*]
  indent_style = space
  indent_size = 2
  end_of_line = lf
  charset = utf-8
  trim_trailing_whitespace = true
  insert_final_newline = true
  ```
- Ekstensi ini bekerja otomatis — tidak perlu konfigurasi tambahan di VS Code

> 💡 Commit file `.editorconfig` ke Git agar seluruh tim otomatis ikut aturan yang sama.

---

### 🔍 Code Intelligence & Navigation

---

#### Path IntelliSense
**ID:** `christian-kohler.path-intellisense`

Auto-complete path file saat import atau menulis direktori. Eliminasi typo path dan missing file.

**Cara pakai:**
- Saat mengetik path di dalam tanda kutip, otomatis muncul dropdown saran file
- Contoh: ketik `import x from './` → muncul daftar file di folder tersebut
- Navigasi folder dengan `/` dan pilih file yang dimaksud
- Bekerja di semua bahasa yang pakai string path (JS, TS, Python, HTML, CSS, dll)

> 💡 Tidak perlu setting tambahan — langsung aktif setelah install.

---

#### Pylance *(khusus Python)*
**ID:** `ms-python.vscode-pylance`

Language server untuk Python dengan type checking canggih, IntelliSense cepat, dan import otomatis.

**Cara pakai:**
- Install bersamaan dengan ekstensi **Python** (`ms-python.python`)
- Aktifkan type checking di `settings.json`:
  ```json
  "python.analysis.typeCheckingMode": "basic"
  ```
- Hover di variabel/fungsi untuk lihat tipe dan dokumentasi
- `F12` untuk Go to Definition, `Shift + F12` untuk Find All References
- Gunakan `Ctrl + Shift + P` → `Pylance: Report Issue` jika ada masalah

> 💡 Set ke `"strict"` untuk type checking paling ketat — cocok untuk proyek besar.

---

#### JavaScript and TypeScript Nightly *(khusus TS/JS)*
**ID:** `ms-vscode.vscode-typescript-next`

Akses fitur TypeScript terbaru sebelum rilis resmi. Deteksi error type lebih akurat dan cepat.

**Cara pakai:**
- Setelah install, VS Code otomatis pakai TypeScript versi nightly
- Tidak perlu konfigurasi tambahan
- Lihat versi TS aktif di status bar kanan bawah (klik untuk ganti versi)

---

### 🌈 Visual & Keterbacaan

---

#### Indent Rainbow
**ID:** `oderwat.indent-rainbow`

Warnai setiap level indentasi dengan warna berbeda. Sangat membantu membaca kode dengan nested block dalam.

**Cara pakai:**
- Langsung aktif setelah install — tidak perlu konfigurasi
- Warna muncul otomatis mengikuti level indentasi kode
- Indentasi yang salah akan muncul dengan warna merah
- Custom warna di `settings.json` jika ingin:
  ```json
  "indentRainbow.colors": [
    "rgba(255,255,64,0.07)",
    "rgba(127,255,127,0.07)",
    "rgba(255,127,255,0.07)",
    "rgba(79,236,236,0.07)"
  ]
  ```

> 💡 Sangat berguna untuk Python, YAML, dan HTML yang sangat bergantung pada indentasi.

---

#### Better Comments
**ID:** `aaron-bond.better-comments`

Warnai komentar berdasarkan tipe sehingga lebih mudah dibaca dan diprioritaskan.

**Cara pakai:**
- Langsung aktif setelah install
- Gunakan prefix ini saat menulis komentar:

  | Prefix | Warna | Fungsi |
  |--------|-------|--------|
  | `//!` | 🔴 Merah | Peringatan / hal kritis |
  | `//?` | 🔵 Biru | Pertanyaan / perlu investigasi |
  | `// TODO` | 🟠 Oranye | Tugas yang belum dikerjakan |
  | `//` | ~~Abu~~ | Komentar yang diabaikan |
  | `// *` | 🟢 Hijau | Highlight / info penting |

- Contoh:
  ```js
  //! Jangan hapus fungsi ini — dipakai di modul payment
  //* Berhasil dioptimasi, dari 200ms jadi 40ms
  // TODO: Tambahkan validasi input sebelum deploy
  //* return bisa null jika user belum login
  ```

---

### 🐙 Version Control

---

#### GitLens
**ID:** `eamodio.gitlens`

Supercharge fitur Git bawaan VS Code. Lihat siapa yang nulis baris kode, kapan, dan kenapa — langsung di editor.

**Cara pakai:**
- **Inline blame:** Hover di baris kode mana saja → muncul info commit, author, dan waktu
- **File history:** Klik kanan file → `GitLens: Open File History` untuk lihat semua perubahan
- **Line history:** `Ctrl + Shift + P` → `GitLens: Show Line History`
- **Compare branch:** Buka panel GitLens di sidebar kiri untuk compare antar branch
- **Anotasi blame:** Klik ikon GitLens di gutter (sisi kiri editor) untuk toggle

> 💡 Fitur gratis GitLens sudah sangat powerful — versi Pro tidak wajib.

---

## 🟡 Ekstensi Opsional

Ekstensi ini **tidak wajib**, tapi bisa meningkatkan pengalaman ngoding tergantung kebutuhan dan preferensi.

---

### 🎨 Tema & Tampilan

Tema yang nyaman mengurangi eye strain saat ngoding berjam-jam.

| Ekstensi | ID | Cara Aktifkan |
|----------|----|---------------|
| **One Dark Pro** | `zhuangtongfa.material-theme` | `Ctrl+K Ctrl+T` → pilih "One Dark Pro" |
| **Catppuccin** | `Catppuccin.catppuccin-vsc` | `Ctrl+K Ctrl+T` → pilih varian Catppuccin |
| **Dracula Official** | `dracula-theme.theme-dracula` | `Ctrl+K Ctrl+T` → pilih "Dracula" |
| **Material Icon Theme** | `PKief.material-icon-theme` | `Ctrl+Shift+P` → `File Icon Theme` → pilih Material |
| **Peacock** | `johnpapa.vscode-peacock` | `Ctrl+Shift+P` → `Peacock: Change to a Favorite Color` |

**Panduan singkat:**
- Ganti tema: `Ctrl + K`, lalu `Ctrl + T`
- Peacock berguna untuk bedain window VS Code kalau buka banyak proyek sekaligus — tiap proyek beda warna border

---

### 🧭 Navigasi & Produktivitas

Mempercepat navigasi dan manajemen kode sehari-hari.

#### Todo Tree
**ID:** `Gruntfuggly.todo-tree`

Kumpulkan semua komentar `TODO`, `FIXME`, `HACK` di seluruh proyek dalam satu panel.

**Cara pakai:**
- Klik ikon pohon di sidebar kiri setelah install
- Semua `TODO` di seluruh file proyek muncul terkelompok
- Klik item untuk langsung jump ke baris tersebut
- Tambahkan tag custom di `settings.json`:
  ```json
  "todo-tree.general.tags": ["TODO", "FIXME", "HACK", "NOTE", "REVIEW"]
  ```

---

#### Bookmarks
**ID:** `alefragnani.Bookmarks`

Tandai baris penting dan lompat antar bookmark dengan cepat.

**Cara pakai:**
- `Ctrl + Alt + K` — toggle bookmark di baris aktif
- `Ctrl + Alt + J` — jump ke bookmark sebelumnya
- `Ctrl + Alt + L` — jump ke bookmark berikutnya
- Lihat semua bookmark di panel sidebar Bookmarks

---

#### Project Manager
**ID:** `alefragnani.project-manager`

Kelola dan switch antar proyek tanpa harus buka folder manual.

**Cara pakai:**
- Klik ikon Project Manager di sidebar
- Tambah proyek: `Ctrl + Shift + P` → `Project Manager: Save Project`
- Switch proyek: klik nama proyek di daftar, atau `Ctrl + Shift + P` → `Project Manager: List Projects`

---

#### Auto Rename Tag
**ID:** `formulahendry.auto-rename-tag`

Rename tag HTML/JSX opening & closing secara bersamaan otomatis.

**Cara pakai:**
- Langsung aktif — tidak perlu konfigurasi
- Edit tag pembuka (misal `<div>` → `<section>`) → tag penutup `</div>` otomatis ikut berubah
- Berlaku untuk HTML, JSX, TSX, XML

---

### 🌐 Web Development

Khusus untuk yang fokus di frontend atau fullstack web.

#### Live Server
**ID:** `ritwickdey.LiveServer`

Preview HTML langsung di browser dengan hot reload saat file disimpan.

**Cara pakai:**
- Klik tombol **Go Live** di status bar kanan bawah
- Atau klik kanan file HTML → `Open with Live Server`
- Browser otomatis refresh setiap kali file disimpan
- Default berjalan di `http://localhost:5500`

> 💡 Ideal untuk proyek HTML/CSS/JS statis. Untuk React/Vue, pakai dev server bawaan framework.

---

#### CSS Peek
**ID:** `pranaygp.vscode-css-peek`

Lihat dan lompat ke definisi CSS langsung dari HTML tanpa buka file CSS secara manual.

**Cara pakai:**
- Hover di class name di HTML → muncul preview CSS-nya inline
- `Ctrl + Click` pada class name → langsung jump ke definisi di file CSS
- `F12` juga bisa digunakan untuk Go to Definition CSS

---

#### Color Highlight
**ID:** `naumovs.color-highlight`

Preview warna hex, rgb, hsl langsung di kode sebagai kotak warna kecil.

**Cara pakai:**
- Langsung aktif setelah install
- Kotak warna muncul otomatis di samping setiap kode warna
- Mendukung format: `#fff`, `#ffffff`, `rgb()`, `rgba()`, `hsl()`, `hsla()`

---

#### Highlight Matching Tag
**ID:** `vincaslt.highlight-matching-tag`

Highlight tag HTML/JSX yang berpasangan saat kursor berada di salah satunya.

**Cara pakai:**
- Langsung aktif — klik atau letakkan kursor di tag pembuka/penutup
- Tag pasangannya otomatis di-highlight
- Sangat membantu untuk HTML dengan struktur nested yang dalam

---

### 🛠️ Utility & Debug

Alat bantu untuk testing, debugging, dan pengelolaan environment.

#### REST Client
**ID:** `humao.rest-client`

Test API HTTP langsung dari VS Code — tanpa perlu buka Postman atau Insomnia.

**Cara pakai:**
- Buat file dengan ekstensi `.http` atau `.rest`
- Tulis request langsung di file:
  ```http
  GET https://api.example.com/users
  Authorization: Bearer token123

  ###

  POST https://api.example.com/users
  Content-Type: application/json

  {
    "name": "Budi",
    "email": "budi@example.com"
  }
  ```
- Klik **Send Request** yang muncul di atas setiap request
- Response muncul di panel samping

> 💡 Simpan file `.http` di repo untuk dokumentasi API yang bisa langsung dijalankan.

---

#### Error Lens
**ID:** `usernamehw.errorlens`

Tampilkan pesan error dan warning langsung inline di baris kode — tidak perlu hover lagi.

**Cara pakai:**
- Langsung aktif setelah install
- Error/warning muncul sebagai teks merah/kuning di ujung baris
- Tidak perlu hover untuk tahu apa masalahnya
- Bisa dinonaktifkan sementara via `Ctrl + Shift + P` → `Error Lens: Toggle`

---

#### Docker
**ID:** `ms-azuretools.vscode-docker`

Manage container, image, dan Docker Compose langsung dari VS Code.

**Cara pakai:**
- Klik ikon Docker di sidebar kiri
- Lihat daftar container, image, network, volume yang aktif
- Klik kanan container untuk start/stop/restart/remove
- Buka terminal langsung di dalam container: klik kanan → `Attach Shell`
- Syntax highlighting otomatis untuk `Dockerfile` dan `docker-compose.yml`

---

#### Thunder Client
**ID:** `rangav.vscode-thunder-client`

GUI ringan untuk test REST dan GraphQL API langsung di VS Code.

**Cara pakai:**
- Klik ikon Thunder Client di sidebar
- Buat request baru dengan tombol **New Request**
- Set method, URL, headers, dan body
- Klik **Send** dan lihat response
- Simpan request ke Collection untuk dipakai ulang

> 💡 Mirip Postman tapi lebih ringan dan terintegrasi langsung di VS Code.

---

### 🤝 Kolaborasi

Untuk kerja tim dan pair programming.

#### Live Share
**ID:** `MS-vsliveshare.vsliveshare`

Coding bareng secara real-time — rekan tim bisa edit, debug, dan lihat terminal yang sama.

**Cara pakai:**
- Klik ikon Live Share di status bar atau sidebar
- Login dengan akun GitHub/Microsoft
- Klik **Start Collaboration Session** → copy link yang muncul
- Bagikan link ke rekan tim — mereka bisa langsung join tanpa install proyek
- Host bisa kontrol siapa yang punya akses edit atau hanya view

> 💡 Rekan tim tidak perlu clone repo atau setup environment — langsung bisa coding.

---

#### Draw.io Integration
**ID:** `hediet.vscode-drawio`

Buat diagram arsitektur, flowchart, dan ERD langsung di VS Code.

**Cara pakai:**
- Buat file baru dengan ekstensi `.drawio` atau `.drawio.svg`
- Editor diagram visual muncul otomatis di VS Code
- Drag and drop shape dari panel kiri
- File disimpan sebagai XML yang bisa di-commit ke Git
- Buka dengan `Ctrl + Shift + P` → `Draw.io: Open`

---

## ⚡ Quick Install

Salin dan jalankan di terminal untuk install semua ekstensi krusial sekaligus:

```bash
code --install-extension GitHub.copilot \
  && code --install-extension esbenp.prettier-vscode \
  && code --install-extension dbaeumer.vscode-eslint \
  && code --install-extension EditorConfig.EditorConfig \
  && code --install-extension christian-kohler.path-intellisense \
  && code --install-extension ms-python.vscode-pylance \
  && code --install-extension oderwat.indent-rainbow \
  && code --install-extension aaron-bond.better-comments \
  && code --install-extension eamodio.gitlens
```

---

> 💡 **Tips:** Jangan install semua ekstensi sekaligus — terlalu banyak ekstensi bisa memperlambat VS Code. Pasang sesuai kebutuhan proyek dan stack yang kamu pakai.
