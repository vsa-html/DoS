# 💀 SMASH MULTI — DoS Testing Tool

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20Windows-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-MIT-red?style=for-the-badge"/>
</p>

---

## 📌 Penjelasan

**SMASH MULTI** adalah tool pengujian jaringan berbasis Python yang berjalan langsung di terminal — Termux (Android) maupun Windows. Dibuat untuk keperluan stress testing dan analisis ketahanan jaringan / server.

Fitur yang tersedia:

| Menu | Fungsi |
|------|--------|
| 🌐 **DDOS WEB** | Stress test HTTP/TCP/UDP ke web target |
| 📡 **DDOS WIFI** | Flood device lokal di jaringan yang sama |
| 🎮 **MINECRAFT DDOS** | Stress test server Minecraft — Java Edition & Bedrock Edition |
| 🔍 **WEBSITE HACK** | Crawl, probe path sensitif, dan AI scan keamanan website |

UI menggunakan curses TUI (Android/Linux) dengan fallback numbered menu (Windows tanpa `windows-curses`).

---

## ⚠️ Peringatan

> **BACA SEBELUM MENGGUNAKAN**

- Tool ini dibuat **hanya untuk keperluan edukasi dan pengujian pada sistem yang kamu miliki atau memiliki izin eksplisit untuk diuji.**
- Menggunakan tool ini terhadap sistem orang lain **tanpa izin adalah ilegal** dan dapat dikenai sanksi pidana sesuai hukum yang berlaku di negaramu.
- Developer **tidak bertanggung jawab** atas segala penyalahgunaan tool ini.
- Gunakan dengan **bijak dan bertanggung jawab.**

---

## 🛠️ Instalasi

### Android (Termux)

```bash
pkg update && pkg upgrade
pkg install python nmap git
```

### Windows

```bash
# Python 3.8+ wajib terinstall
# Download: https://www.python.org/downloads/

pip install windows-curses
```

> `windows-curses` opsional — tanpa itu tool tetap jalan dengan numbered menu fallback.

### Semua Platform

Tidak ada dependency eksternal tambahan. Tool menggunakan stdlib Python murni.

---

## 📥 Clone

```bash
git clone https://github.com/vsa-html/DoS.git
```

---

## ▶️ Jalankan

```bash
cd DoS
python main.py
```

---

## 🔚 Penutup

Proyek ini open source dan terbuka untuk kontribusi.  
Jika menemukan bug atau ingin menambah fitur, buka **Issue** atau kirim **Pull Request**.

> _"With great power comes great responsibility."_

---

<p align="center">Made with 🖤 | SMASH MULTI v40</p> 
