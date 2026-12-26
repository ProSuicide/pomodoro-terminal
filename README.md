# dotfiles-collector

**Centralized dotfiles manager for Linux/Mac** - scans, backs up, and auto-sets up dotfiles

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/ProSuicide/dotfiles-collector?style=social)](https://github.com/ProSuicide/dotfiles-collector)
[![GitHub forks](https://img.shields.io/github/forks/ProSuicide/dotfiles-collector?style=social)](https://github.com/ProSuicide/dotfiles-collector)

---

## 📋 Deskripsi

`dotfiles-collector` adalah script baris perintah (CLI) yang dirancang untuk membantu pengelolaan konfigurasi dotfiles di sistem Linux/Mac. Script ini memungkinkan Anda untuk:

- **Scan** konfigurasi dotfiles di home directory
- **Backup** konfigurasi ke Git repo lokal
- **Setup** konfigurasi ke mesin baru via symlink
- **Suggest** package/plugin yang butuh (missing configs)
- **Status** perbandingan antara local dan backup

---

## ✨ Fitur

| Fitur | Deskripsi |
|-------|-----------|
| `scan` | Memindai semua file dotfiles (file yang mulai dengan `.`) di home directory dan generate inventory JSON dengan daftar 19 config files ter-deteksi di sistem Linux Mint Cinnamon |
| `backup` | Backup konfigurasi ke Git repo lokal di `~/dotfiles/` dengan auto-commit dan tracking perubahan |
| `setup` | Apply konfigurasi ke mesin baru melalui symlink - membuat link simbolis dari repo ke home directory |
| `suggest` | Menampilkan rekomendasi konfigurasi yang missing (seperti: shell rc file, git config, editor config vim/neovim, tmux config) |
| `status` | Menampilkan status perbandingan antara konfigurasi local dan backup repo (jumlah files, last backup timestamp) |

---

## 🛠️ Instalasi

```bash
# Clone repo
git clone https://github.com/ProSuicide/dotfiles-collector.git

# Atau install script langsung
cd dotfiles-collector
chmod +x .local/bin/dotfiles-collector

# Atau copy script ke PATH
cp .local/bin/dotfiles-collector ~/.local/bin/
chmod +x ~/.local/bin/dotfiles-collector
```

---

## 🚀 Cara Penggunaan

```bash
# Scan dotfiles di home directory
dotfiles-collector scan

# Backup ke Git repo lokal
dotfiles-collector backup

# Apply konfigurasi ke mesin baru (buat symlink)
dotfiles-collector setup

# Lihat rekomendasi konfigurasi yang missing
dotfiles-collector suggest

# Lihat status perbandingan local vs backup
dotfiles-collector status
```

---

## 📁 Konfigurasi

Script otomatis generate dua file konfigurasi:

1. **`~/.dotfiles-collector/inventory.json`** - Inventaris semua config files yang ter-scan beserta metadata (name, path, size, hash)
2. **`~/.dotfiles-collector/config.json`** - Konfigurasi preferensi (shell, backup remote, include/exclude patterns)

---

## 🐛 Known Issues

- Warning `local: can only be used in a function` di line 199 - **tidak mengganggu** eksekusi
- Backup hanya ke repo lokal, tidak ke remote Git/GitHub otomatis
- Filter exclude pattern untuk `.cache` dan `.local` masih basic

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).

---

## 🙋‍♂️ Kontribusi

Contributions sangat diterima! Untuk kontribusi:

1. Fork repo ini
2. Buat branch fitur baru (`git checkout -b fitur-baru`)
3. Commit perubahan (`git commit -m 'Menambahkan fitur baru'`)
4. Push ke branch (`git push origin fitur-baru`)
5. Buat Pull Request

---

## 📞 Kontak

- **Author:** Joy Felix Sidabutar
- **GitHub:** [@ProSuicide](https://github.com/ProSuicide)
- **Repo:** [dotfiles-collector](https://github.com/ProSuicide/dotfiles-collector)