
#  Windows Pentest & Data Recovery Tools Suite

![Version](https://img.shields.io/badge/version-1.0-brightgreen)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Language](https://img.shields.io/badge/language-Batch%20%2F%20PowerShell-blueviolet)
![Tools](https://img.shields.io/badge/tools-70-red)

> **Koleksi 70 tools Batch untuk Windows Penetration Testing, Forensik, dan Data Recovery.**
> Dibuat untuk authorized cybersecurity professional dan penetration tester.

---

##  DAFTAR ISI

- [Tentang Project](#tentang-project)
- [Struktur Tools](#struktur-tools)
  - [Jilid 1: Pentest Tools (1-20)](#-jilid-1-pentest-tools-1-20)
  - [Jilid 2: Pentest Tools Advanced (21-50)](#-jilid-2-pentest-tools-advanced-21-50)
  - [Jilid 3: Data Recovery Tools (1-20)](#-jilid-3-data-recovery-tools-1-20)
- [Cara Penggunaan](#cara-penggunaan)
- [Persyaratan Sistem](#persyaratan-sistem)
- [⚠️ Peringatan & Disclaimer](#⚠️-peringatan--disclaimer)
- [Lisensi](#lisensi)

---

## TENTANG PROJECT

Tools Suite ini adalah kumpulan **70+ script Batch (.bat) dan PowerShell (.ps1)** untuk berbagai kebutuhan:

| Domain | Jumlah Tools | Deskripsi |
|--------|:------------:|-----------|
|  **Penetration Testing** | 50 tools | Network recon, credential dumping, privilege escalation, persistence detection |
|  **Data Recovery** | 20 tools | Recovery SSD/Flashdisk/HDD, file carving, forensik imaging |
|  **Total** | **70 tools** | Siap pakai tanpa dependencies tambahan |

---

##  JILID 1: PENTEST TOOLS (1-20)

### Network Reconnaissance

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 1 | **WiFi Password Extractor** | `wifi_extract.bat` | Mengekstrak semua password WiFi tersimpan |
| 2 | **WiFi Password Extractor + Banner** | `wifi_extract_full.bat` | Versi lengkap dengan ASCII banner |
| 9 | **ARP Scanner** | `arp_scanner.bat` | Menampilkan ARP table dan device discovery |
| 10 | **DNS Cache Viewer** | `dns_cache.bat` | Riwayat DNS lookup (situs yang pernah diakses) |
| 11 | **Firewall Rule Checker** | `firewall_check.bat` | Mengecek aturan firewall inbound/outbound |
| 4 | **Network Share Scanner** | `share_scanner.bat` | Enumerasi share folder lokal dan jaringan |
| 6 | **Process & Port Mapper** | `port_mapper.bat` | Mapping koneksi network per PID/process |

### Credential Harvesting

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 3 | **Browser Credential Locator** | `browser_cred.bat` | Lokasi database password Chrome/Edge/Firefox |
| 8 | **Credential Manager Viewer** | `cred_manager.bat` | Melihat credential RDP/FTP/Windows tersimpan |
| 15 | **RDP Connection History** | `rdp_history.bat` | Riwayat koneksi Remote Desktop |
| 12 | **Windows Product Key Extractor** | `product_key.bat` | Ekstrak product key Windows dari registry |

### Forensik & Artifact Collection

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 4 | **USB History Tracker** | `usb_history.bat` | Forensik USB device yang pernah ditancapkan |
| 14 | **Clipboard History Extractor** | `clipboard.bat` | Riwayat clipboard Windows 10/11 |
| 13 | **Internet History Extractor** | `ie_history.bat` | Riwayat browsing IE/Edge Legacy |
| 19 | **Hidden Files & Directory Finder** | `hidden_finder.bat` | Mendeteksi file/folder tersembunyi dan system |

### Persistence Detection

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 7 | **Startup & Persistence Analyzer** | `startup_check.bat` | Mendeteksi program auto-start (5 lokasi) |
| 8 | **Scheduled Task Enumerator** | `scheduled_tasks.bat` | Mendaftar semua scheduled task |

### System Information

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 10 | **Installed Software Inventory** | `software_list.bat` | Daftar semua software terinstal |
| 17 | **Environment Variable Dumper** | `env_dump.bat` | Menampilkan environment variables system |
| 20 | **System Information Profiler** | `sysinfo.bat` | Profil sistem lengkap (OS, user, IP, services) |
| 16 | **File Association Analyzer** | `file_assoc.bat` | Cek asosiasi file untuk potential abuse |

---

##  JILID 2: PENTEST TOOLS ADVANCED (21-50)

### Advanced Credential Dumping

| No | Nama Tools | Fungsi |
|:--:|------------|--------|
| 21 | **LSA Secrets Dumper** | Mengekstrak LSA secrets dari registry (butuh SYSTEM) |
| 22 | **SAM Hive Analyzer** | Menganalisa SAM registry untuk user hashes |
| 23 | **PowerShell History Extractor** | Mengambil history PowerShell (console + module logs) |
| 24 | **Browser History Viewer** | Melihat history browsing Chrome/Edge (10 entries) |
| 25 | **WiFi Profile XML Exporter** | Mengekspor semua profil WiFi ke file XML dengan password |
| 44 | **Credential File Finder** | Mencari file kredensial (.kdbx, .rdp, .vnc, dll) |

### Advanced Persistence Detection

| No | Nama Tools | Fungsi |
|:--:|------------|--------|
| 30 | **Registry Autorun (35 Lokasi)** | Memeriksa 35 lokasi registry untuk autorun |
| 31 | **Driver Enumerator** | Mendaftar kernel drivers (third-party vs Microsoft) |
| 32 | **Event Log Analyzer** | Menganalisa event log (failed logon, service install) |
| 33 | **Token Privilege Checker** | Mengecek token privileges dan group memberships |
| 36 | **Service Permission Checker** | Mendeteksi weak service permissions (PrivEsc) |
| 37 | **File Permission Analyzer** | Mencari world-writable files/folders |

### Privilege Escalation Checks

| No | Nama Tools | Fungsi |
|:--:|------------|--------|
| 38 | **AlwaysInstallElevated Checker** | Cek apakah AlwaysInstallElevated aktif |
| 39 | **UAC Status Checker** | Mengecek konfigurasi UAC (registry values) |
| 42 | **Weak Binary Paths Checker** | Mencari unquoted service paths (PrivEsc vector) |
| 43 | **DLL Hijacking Finder** | Mendeteksi potensi DLL hijacking |
| 40 | **LAPS Password Checker** | Cek apakah LAPS terinstall di sistem |
| 41 | **Group Policy Enumeration** | Menampilkan applied GPOs |

### Advanced Reconnaissance

| No | Nama Tools | Fungsi |
|:--:|------------|--------|
| 26 | **Network Interface Detail** | Detail NIC (MAC, speed, DNS, DHCP) |
| 27 | **Routing Table Analyzer** | Menampilkan routing table dan default gateway |
| 28 | **NetBIOS SMB Enumeration** | Enumerasi NetBIOS name table, SMB sessions |
| 29 | **Process Injection Checker** | Mendeteksi process dengan network activity mencurigakan |
| 35 | **Process Monitor (Real-time)** | Monitoring process real-time (refresh 3 detik) |
| 47 | **Network Connections Log** | Riwayat koneksi (DNS history, ARP, hosts file) |
| 48 | **Wireless Profile Backup** | Backup semua profil WiFi ke folder |

### PowerShell & Security Checks

| No | Nama Tools | Fungsi |
|:--:|------------|--------|
| 46 | **PowerShell Language Mode Check** | Cek LanguageMode, ExecutionPolicy, AMSI, Defender |
| 45 | **Remote Desktop Checker** | Cek status RDP (service, registry, port, firewall) |

### All-in-One

| No | Nama Tools | Fungsi |
|:--:|------------|--------|
| 49 | **Full System Recon** | Mengumpulkan 15 kategori data sistem ke folder |
| 50 | **Master Menu Launcher** | Menu utama untuk mengakses 20 tools cepat |

---

##  JILID 3: DATA RECOVERY TOOLS (1-20)

### Drive Detection & Identification

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 1 | **Drive Detector - Missing Drive Scanner** | `drive_detector.bat` | Mendeteksi drive yang hilang/tercabut |
| 2 | **DiskPart Helper - Partition Scanner** | `diskpart_helper.bat` | Membantu scan dan manage partisi |
| 6 | **Drive Letter Assigner** | `assign_letter.bat` | Assign drive letter ke volume tanpa letter |

### File System Check & Repair

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 4 | **CHKDSK - File System Check & Repair** | `chkdsk_tool.bat` | CHKDSK dengan 4 mode (scan, repair, recover, force) |
| 5 | **Bad Sector Scanner** | `bad_sector.bat` | Mendeteksi bad sector pada drive |
| 12 | **MFT Analyzer (NTFS Recovery)** | `mft_analyzer.bat` | Menganalisa Master File Table NTFS |

### Data Scanning & Recovery

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 3 | **RAW File Carver** | `raw_carver.bat` | Mencari file berdasarkan file signature |
| 10 | **File Extension Scanner** | `ext_scanner.bat` | Mencari file berdasarkan ekstensi (9 kategori) |
| 17 | **Quick Format Recovery Helper** | `quickfmt_recovery.bat` | Panduan recovery setelah quick format |
| 19 | **File Carving (PowerShell)** | `file_carving.ps1` | Signature-based file carving via PowerShell |

### Previous Versions & Backup

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 7 | **Volume Shadow Copy Explorer** | `shadow_copy.bat` | Mengeksplorasi Volume Shadow Copy |
| 8 | **File Previous Versions Checker** | `prev_versions.bat` | Cek previous versions file/folder |
| 16 | **File History Backup Checker** | `file_history.bat` | Cek konfigurasi File History Windows |

### Drive Health & Encryption

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 10 | **SSD Health & TRIM Checker** | `ssd_health.bat` | Cek kesehatan SSD dan status TRIM |
| 13 | **BitLocker Encryption Checker** | `bitlocker_check.bat` | Cek status enkripsi BitLocker |

### Forensik Imaging

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 15 | **Disk Image Creator** | `disk_imager.bat` | Membuat bit-by-bit image untuk forensik |

### Guides & Resources

| No | Nama Tools | File | Fungsi |
|:--:|------------|:----:|--------|
| 11 | **Complete Recovery Guide** | `recovery_guide.bat` | Panduan langkah demi langkah recovery data |
| 12 | **Download Recovery Tools** | `download_tools.bat` | Link download tools recovery eksternal |
| 20 | **Ultimate Recovery Dashboard** | `recovery_dashboard.bat` | Menu utama 16 tools recovery |

---

## CARA PENGGUNAAN

### Persyaratan Awal

```batch
1. Windows 7/8/10/11 (x86/x64)
2. Administrator privileges (kebanyakan tools butuh admin)
3. Tidak perlu dependencies tambahan (100% built-in)
```

### Menjalankan Tools

**Cara 1: Langsung jalankan file .bat**
```batch
- Klik kanan file → Run as Administrator
- Atau buka CMD as Admin → ketik: nama_file.bat
```

**Cara 2: Via PowerShell (untuk file .ps1)**
```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
.\nama_file.ps1
```

**Cara 3: Via Master Menu**
```batch
- Jalankan master_menu.bat (Tool #50)
- Pilih nomor tools yang ingin dijalankan
```

### Struktur File yang Direkomendasikan

```
PentestToolsSuite/
│
├── 01_Pentest/
│   ├── Jilid1_Basic/
│   │   ├── wifi_extract.bat
│   │   ├── browser_cred.bat
│   │   ├── usb_history.bat
│   │   └── ...
│   │
│   ├── Jilid2_Advanced/
│   │   ├── lsa_secrets.bat
│   │   ├── sam_analyzer.bat
│   │   ├── priv_esc_checks.bat
│   │   └── ...
│   │
│   └── master_menu.bat
│
├── 02_DataRecovery/
│   ├── drive_detector.bat
│   ├── chkdsk_tool.bat
│   ├── recovery_dashboard.bat
│   └── ...
│
├── README.md
└── LICENSE
```

---

## PERSYARATAN SISTEM

| Komponen | Persyaratan |
|----------|-------------|
| **OS** | Windows 7 SP1, Windows 8, Windows 10, Windows 11 |
| **Arsitektur** | x86 / x64 |
| **Privilege** | Administrator (untuk sebagian besar tools) |
| **Dependencies** | **None** — semua menggunakan built-in Windows commands |
| **.NET Framework** | 4.0+ (untuk beberapa PowerShell tools) |
| **Storage** | ~5 MB untuk semua script |

### Tools yang Membutuhkan Administrator

| Tool | Keterangan |
|:----:|------------|
| WiFi Password Extractor | ✅ Butuh admin untuk `netsh key=clear` |
| LSA Secrets Dumper | ⚠️ Butuh SYSTEM (bukan hanya admin) |
| SAM Hive Analyzer | ⚠️ Butuh SYSTEM |
| CHKDSK | ✅ Butuh admin untuk repair/recover |
| DiskPart Helper | ✅ Butuh admin |
| Firewall Rule Checker | ✅ Butuh admin |
| Event Log Analyzer | ✅ Butuh admin |
| Service Permission Checker | ✅ Butuh admin |

---

## ⚠️ PERINGATAN & DISCLAIMER

```batch
 ╔═══════════════════════════════════════════════════════════════════╗
 ║                                                                   ║
 ║  TOOLS INI HANYA UNTUK PENGGUNAAN YANG SAH DAN AUTHORIZED!        ║
 ║                                                                   ║
 ║  ❌ JANGAN gunakan untuk:                                        ║
 ║     - Mengakses sistem orang lain tanpa izin                     ║
 ║     - Mencuri data pribadi / kredensial                          ║
 ║     - Aktivitas ilegal / cybercrime                              ║
 ║                                                                   ║
 ║  ✅ HANYA gunakan untuk:                                         ║
 ║     - Penetration testing yang sudah mendapat izin tertulis      ║
 ║     - Security assessment pada sistem milik sendiri              ║
 ║     - Forensik digital legal                                     ║
 ║     - Recovery data pribadi yang sah                             ║
 ║     - Lab / edukasi / sertifikasi                                ║
 ║                                                                   ║
 ║  Pelanggaran dapat dikenakan sanksi pidana sesuai UU ITE         ║
 ║  dan undang-undang cybercrime yang berlaku.                      ║
 ║                                                                   ║
 ╚═══════════════════════════════════════════════════════════════════╝
```

### Tanggung Jawab Pengguna

- **Penulis tools tidak bertanggung jawab** atas penyalahgunaan
- Pastikan Anda memiliki **izin tertulis** sebelum menggunakan tools pentest
- Untuk data recovery, hentikan penggunaan drive yang bermasalah segera
- Tools disediakan "as is" tanpa jaminan data berhasil direcovery 100%

---

## LISENSI

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

##  KONTRIBUSI

Pull request dipersilakan! Untuk perubahan besar, buka issue terlebih dahulu.

### Cara Berkontribusi

1. Fork repository
2. Buat branch fitur: `git checkout -b fitur-baru`
3. Commit perubahan: `git commit -m 'Menambahkan fitur X'`
4. Push ke branch: `git push origin fitur-baru`
5. Buka Pull Request

---

## 📊 STATISTIK

| Metrik | Angka |
|--------|:-----:|
| **Total Tools** | 70 |
| **Batch (.bat)** | 68 |
| **PowerShell (.ps1)** | 2 |
| **Kategori Pentest** | 50 tools |
| **Kategori Recovery** | 20 tools |
| **Tools Butuh Admin** | ~30 tools |
| **Tools Butuh SYSTEM** | 2 tools (LSA, SAM) |
| **Baris Kode Total** | ~8,000+ lines |

---

**Dibuat dengan** ☕ oleh tim pentester, untuk pentester.
**70 tools siap pakai — No dependencies, No bullshit.**
