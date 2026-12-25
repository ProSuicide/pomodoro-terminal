# pomodoro-terminal

**Simple Pomodoro Timer for Terminal Productivity**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/joybisnisakun-create/pomodoro-terminal?style=social)](https://github.com/joybisnisakun-create/pomodoro-terminal)
[![GitHub forks](https://img.shields.io/github/forks/joybisnisakun-create/pomodoro-terminal?style=social)](https://github.com/joybisnisakun-create/pomodoro-terminal)

---

## 📋 Deskripsi

`pomodoro-terminal` adalah aplikasi timer produktivitas sederhana untuk terminal Linux/Mac yang mengikuti teknik **Pomodoro**. Script ini menawarkan countdown work/break session dengan progress ring visual, tracking history, dan konfigurasi yang fleksibel.

Didesain untuk developer yang butuh timer yang ringan, tidak memerlukan dependencies ekstra, dan berjalan di mana saja di sistem Linux/Mac.

---

## ✨ Fitur

| Fitur | Deskripsi |
|-------|-----------|
| `work <menit>` | Start work session dengan countdown (default: 25 menit). Menampilkan progress ring berupa `=[======>...]` dan persentase completions |
| `break <menit>` | Start break session dengan countdown (default: 5 menit). Mirror fitur work session |
| `reset` | Reset konfigurasi ke default (WORK=25, BREAK=5) dan hapus log session |
| `history` | Tampilkan riwayat session terakhir 20 entry beserta timestamp dan mode |
| Config file `~/.pomodoro/config` | Simpan durasi work/break yang di-customize (persisten across sessions) |
| Log CSV `~/.pomodoro/log.csv` | Catat riwayat semua session yang sudah selesai untuk tracking produktivitas |

---

## 🛠️ Instalasi

```bash
# Clone repo
git clone https://github.com/joybisnisakun-create/pomodoro-terminal.git

# Atau install script langsung
cd pomodoro-terminal
chmod +x pomodoro

# Atau copy script ke PATH (tanpa clone repo)
cp pomodoro ~/.local/bin/
chmod +x ~/.local/bin/pomodoro
```

---

## 🚀 Cara Penggunaan

```bash
# Start work session 25 menit (default)
pomodoro work

# Start work session 50 menit
pomodoro work 50

# Start break session 10 menit
pomodoro break 10

# Reset konfigurasi ke default
pomodoro reset

# Lihat riwayat session
pomodoro history
```

---

## 📁 Struktur File

Setelah di-install, script akan membuat direktori di home:

```
~/.pomodoro/
├── pomodoro        # Script utama (sudah ikut repo)
├── config          # File konfigurasi (dibuat otomatis)
└── log.csv         # Log session CSV (dibuat otomatis)
```

---

## ⚙️ Konfigurasi

File konfigurasi `~/.pomodoro/config` berisi:

```bash
WORK_DURATION=25
BREAK_DURATION=5
```

Dapat di-edit manual untuk mengubah durasi default work dan break session.

---

## 📊 Contoh Output

**Work Session Countdown:**
```
[==============================                    ] 60% 15:00/25:00
[==================================================] 100% 0:00/0:00
```

**History Output:**
```
Waktu,Tanggal,Mode,Durasi,Status
14:30,2026-12-25,work,1500,completed
14:35,2026-12-25,break,300,completed
```

---

## 🐛 Known Issues

- Countdown berjalan di foreground (blokir terminal selama session)
- Notifikasi `notify-send` hanya bekerja di environment dengan GUI/X11
- Untuk session yang sangat lama, progress tampilan mungkin sedikit kelihatan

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
- **GitHub:** [@joybisnisakun-create](https://github.com/joybisnisakun-create)
- **Repo:** [pomodoro-terminal](https://github.com/joybisnisakun-create/pomodoro-terminal)