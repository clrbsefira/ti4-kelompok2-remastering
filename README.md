# remastering-ubuntu-macos
Skrip dan konfigurasi remastering sistem operasi Linux Ubuntu dengan tema MacOS.

# Remastering Ubuntu 26.04.1 Bertema macOS

Kumpulan command berurutan untuk mengubah tampilan Ubuntu 26.04.1 (GNOME) menjadi bertema macOS, lalu mengemasnya menjadi ISO dengan Cubic. Disusun dari laporan Tugas Akhir Sistem Operasi Kelompok 2, Teknik Informatika, Universitas Negeri Semarang.

## Ringkasan lingkungan

| Komponen | Nilai |
| --- | --- |
| Distro dasar | Ubuntu 26.04.1 Desktop (Minimal Installation) |
| Desktop | GNOME |
| Alat remastering | Cubic (Custom Ubuntu ISO Creator) |
| Virtualisasi | VirtualBox, VM bernama `kelompok_2` |
| VM | RAM 9 GB, 4 CPU, disk 50 GB, video memory 128 MB, USB 3.0 |

> **Catatan**
> - **Bagian A** mengikuti langkah di laporan. Bagian ini mengubah sistem yang **terinstal** di VM.
> - **Bagian B** (membangun ISO dengan Cubic) adalah tambahan. Laporan menyebut Cubic sebagai alat, tetapi tidak merinci langkah membangun ISO-nya. Command Bagian B belum diuji pada 26.04.1.
> - Nama folder paket tema dan file wallpaper dari arsip kustomisasi tidak disebut di laporan. Ganti semua `<...>` dengan nama aslinya.

## Daftar isi

- [Bagian A. Kustomisasi tema macOS](#bagian-a-kustomisasi-tema-macos)
  - [A1. Buat VM](#a1-buat-vm)
  - [A2. Instal Ubuntu](#a2-instal-ubuntu)
  - [A3. Atur dock](#a3-atur-dock)
  - [A4. Instal paket tema, ikon, kursor](#a4-instal-paket-tema-ikon-kursor)
  - [A5. Wallpaper, GNOME Tweaks, Extension Manager](#a5-wallpaper-gnome-tweaks-extension-manager)
  - [A6. Terapkan tema](#a6-terapkan-tema)
  - [A7. Visual Studio Code](#a7-visual-studio-code)
  - [A8. Flatpak, Flathub, FreeCAD](#a8-flatpak-flathub-freecad)
- [Bagian B. Bangun ISO dengan Cubic](#bagian-b-bangun-iso-dengan-cubic)
- [Daftar paket](#daftar-paket)
- [Troubleshooting](#troubleshooting)

## Bagian A. Kustomisasi tema macOS

### A1. Buat VM

Lewat GUI VirtualBox: nama `kelompok_2`, tipe Linux, versi Ubuntu (64-bit), RAM 9 GB, 4 prosesor, hard disk virtual 50 GB. Setelah dibuat, naikkan video memory ke 128 MB dan ubah USB controller ke USB 3.0.

Padanan lewat command line (jalankan di terminal host; pada Windows, `VBoxManage.exe` ada di `C:\Program Files\Oracle\VirtualBox\`):

```bash
VBoxManage createvm --name kelompok_2 --ostype Ubuntu_64 --register
VBoxManage modifyvm kelompok_2 --memory 9097 --cpus 4 --vram 128 --usbxhci on

VBoxManage createmedium disk --filename kelompok_2.vdi --size 51200
VBoxManage storagectl kelompok_2 --name SATA --add sata
VBoxManage storageattach kelompok_2 --storagectl SATA --port 0 --device 0 \
  --type hdd --medium kelompok_2.vdi

VBoxManage storagectl kelompok_2 --name IDE --add ide
VBoxManage storageattach kelompok_2 --storagectl IDE --port 0 --device 0 \
  --type dvddrive --medium ubuntu-26.04.1-desktop-amd64.iso
```

Jika nama opsi (misalnya `--usbxhci`) ditolak oleh versi VirtualBox-mu, atur lewat GUI.

### A2. Instal Ubuntu

Jalankan VM, lalu pilih **Install Ubuntu**:

1. Bahasa dan tata letak papan ketik: English (US).
2. Tipe instalasi: **Minimal Installation**, centang **Download updates while installing Ubuntu**.
3. Zona waktu: Jakarta. Nama pengguna: `kelompok_2`.
4. Restart setelah instalasi selesai, lalu login.

### A3. Atur dock

Lewat Settings: sesuaikan ukuran ikon, aktifkan **Auto-hide the Dock**, dan matikan **Panel mode** agar dock mengambang di bawah.

Padanan lewat terminal (opsional):

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
gsettings set org.gnome.shell.extensions.dash-to-dock extend-height false
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 32
```

### A4. Instal paket tema, ikon, kursor

Ekstrak arsip bahan kustomisasi (4 folder paket dan 1 file wallpaper), lalu jalankan `install.sh` di setiap folder secara berurutan:

```bash
cd ~/Downloads
unzip <nama-arsip>.zip -d ~/macOS-theme      # atau: tar -xf <nama-arsip>.tar.xz -C ~/macOS-theme
cd ~/macOS-theme

sudo -i                                      # masuk mode superuser (root)
cd /home/kelompok_2/macOS-theme
for dir in <folder-1> <folder-2> <folder-3> <folder-4>; do
  (cd "$dir" && chmod +x install.sh && ./install.sh)
done
exit
```

Urutan folder mengikuti yang dipakai di laporan. Periksa keluaran tiap `install.sh` sebelum lanjut ke folder berikutnya.

### A5. Wallpaper, GNOME Tweaks, Extension Manager

```bash
# Wallpaper bertema macOS (1080p)
gsettings set org.gnome.desktop.background picture-uri      "file:///home/kelompok_2/macOS-theme/<wallpaper>.jpg"
gsettings set org.gnome.desktop.background picture-uri-dark "file:///home/kelompok_2/macOS-theme/<wallpaper>.jpg"

# GNOME Tweaks dan Extension Manager (laporan memasangnya lewat Ubuntu Software)
sudo apt update
sudo apt install -y gnome-tweaks gnome-shell-extension-manager
```

Pasang tiga ekstensi lewat tab **Browse** di Extension Manager, lalu aktifkan:

1. **Blur my Shell**: efek blur dan transparansi pada panel dan menu.
2. **Compiz alike magic lamp effect**: animasi genie saat membuka atau meminimalkan jendela.
3. **User Themes**: dukungan tema GNOME Shell kustom.

### A6. Terapkan tema

Lewat **GNOME Tweaks, Appearance**: ubah **Applications**, **Cursor**, **Icons**, dan **Shell** ke tema macOS yang dipasang di A4.

Padanan lewat terminal (ganti nama tema sesuai yang terpasang; lihat dengan `ls /usr/share/themes ~/.themes /usr/share/icons ~/.icons`):

```bash
gsettings set org.gnome.desktop.interface gtk-theme    '<nama-tema-gtk>'
gsettings set org.gnome.desktop.interface icon-theme   '<nama-ikon>'
gsettings set org.gnome.desktop.interface cursor-theme '<nama-kursor>'
gsettings set org.gnome.shell.extensions.user-theme name '<nama-tema-shell>'
```

### A7. Visual Studio Code

Laporan memasangnya dari Ubuntu Software. Padanan lewat terminal (paket snap resmi):

```bash
sudo snap install --classic code
```

### A8. Flatpak, Flathub, FreeCAD

Mengikuti panduan Flathub untuk Ubuntu:

```bash
sudo apt install -y flatpak
sudo apt install -y gnome-software-plugin-flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Restart sistem sesuai instruksi Flathub, lalu pasang FreeCAD:

```bash
sudo reboot
# setelah login kembali:
sudo flatpak install -y flathub org.freecad.FreeCAD
flatpak run org.freecad.FreeCAD
```

## Bagian B. Bangun ISO dengan Cubic

Cubic membuka terminal `chroot` di dalam ISO yang diekstrak, sehingga paket dan tema bisa dimasukkan ke ISO baru.

### B1. Pasang Cubic

Jalankan di mesin atau VM Ubuntu (bukan di host Windows):

```bash
sudo apt-add-repository universe
sudo apt-add-repository ppa:cubic-wizard/release
sudo apt update
sudo apt install -y --no-install-recommends cubic
```

Periksa halaman proyek Cubic untuk instruksi terbaru jika PPA belum mendukung 26.04.

### B2. Buat proyek

Jalankan `cubic`, pilih folder proyek (misalnya `~/cubic/macos-remix`), pilih ISO dasar `ubuntu-26.04.1-desktop-amd64.iso`, isi nama dan versi ISO baru, lalu lanjut sampai terminal chroot terbuka.

### B3. Kustomisasi di terminal chroot Cubic

Salin dulu folder tema ke dalam chroot lewat panel **Copy** Cubic (misalnya ke `/root/macOS-theme`). Di terminal chroot:

```bash
apt-get update
apt-get install -y gnome-tweaks gnome-shell-extension-manager flatpak gnome-software-plugin-flatpak

# Instal paket tema, ikon, kursor (urutan seperti Bagian A4)
cd /root/macOS-theme
for dir in <folder-1> <folder-2> <folder-3> <folder-4>; do
  (cd "$dir" && chmod +x install.sh && ./install.sh)
done

# Wallpaper
mkdir -p /usr/share/backgrounds
cp /root/macOS-theme/<wallpaper>.jpg /usr/share/backgrounds/macos.jpg
```

Setel tema sebagai bawaan untuk semua pengguna lewat override GSettings, karena `gsettings set` hanya berlaku untuk pengguna yang sedang login:

```bash
cat > /usr/share/glib-2.0/schemas/99_macos-theme.gschema.override <<'EOF'
[org.gnome.desktop.interface]
gtk-theme='<nama-tema-gtk>'
icon-theme='<nama-ikon>'
cursor-theme='<nama-kursor>'

[org.gnome.desktop.background]
picture-uri='file:///usr/share/backgrounds/macos.jpg'
picture-uri-dark='file:///usr/share/backgrounds/macos.jpg'
EOF

glib-compile-schemas /usr/share/glib-2.0/schemas
```

Ekstensi GNOME (Blur my Shell, Magic Lamp, User Themes) umumnya dipasang per pengguna lewat Extension Manager, bukan lewat `apt`, sehingga tidak otomatis ikut ke ISO. Cara yang bisa dicoba: pasang dan atur ekstensi di sistem terinstal (Bagian A), lalu salin ke `/etc/skel` di chroot Cubic dan ekspor pengaturannya:

```bash
# Di sistem terinstal (Bagian A)
dconf dump /org/gnome/shell/ > ~/gnome-shell.dconf
tar -C ~ -czf ~/gnome-extensions.tar.gz .local/share/gnome-shell/extensions

# Di chroot Cubic, setelah file di atas disalin ke /root
mkdir -p /etc/skel
tar -C /etc/skel -xzf /root/gnome-extensions.tar.gz
```

Langkah `dconf` dan `/etc/skel` ini belum diuji. Pastikan hasilnya lewat boot ISO di VM.

Sebelum keluar dari chroot:

```bash
apt-get autoremove -y
apt-get clean
rm -rf /tmp/* ~/.bash_history
```

### B4. Hasilkan ISO

Lanjutkan wizard Cubic sampai halaman kompresi, pilih **Generate**, lalu tunggu sampai file ISO terbentuk di folder proyek. Hasilkan checksum:

```bash
cd ~/cubic/macos-remix
sha256sum <nama-iso-baru>.iso > <nama-iso-baru>.iso.sha256
```

Uji ISO di VirtualBox: buat VM baru, pasang ISO, boot mode live, lalu coba instalasi.

## Daftar paket

**Ditambahkan:** paket tema GTK, Shell, ikon, dan kursor macOS; GNOME Tweaks; Extension Manager; ekstensi Blur my Shell, Compiz alike magic lamp effect, dan User Themes; Visual Studio Code; Flatpak (dengan repositori Flathub); FreeCAD.

**Dihapus:** tidak ada paket yang dihapus secara manual.

## Troubleshooting

| Gejala | Solusi |
| --- | --- |
| Boot live di VirtualBox menampilkan error `vmwgfx seems to be running on an unsupported hypervisor` | Ganti Graphics Controller dari VMSVGA ke VBoxVGA di Settings, Display. Pesan ini tidak selalu berarti VM gagal jalan. |
| `install.sh` ditolak (permission denied) | Jalankan `chmod +x install.sh`, lalu ulangi sebagai root. |
| Tema muncul di Tweaks tetapi tidak berubah | Pastikan ekstensi **User Themes** aktif, lalu logout dan login ulang. |
| FreeCAD gagal dipasang | Pastikan repositori Flathub sudah ditambahkan dan sistem sudah di-restart setelahnya. |
| Tema tidak ikut ke ISO hasil Cubic | Setel bawaan lewat override GSettings (Bagian B3). Perubahan lewat `gsettings set` hanya berlaku untuk pengguna yang sedang login. |

## Referensi

- Laporan Tugas Akhir Sistem Operasi, Remastering Sistem Operasi Linux dengan Tema macOS, Kelompok 2, Universitas Negeri Semarang (2026)
- [Flathub, Setup Ubuntu](https://flathub.org/setup/Ubuntu)
- [Cubic, Custom Ubuntu ISO Creator](https://github.com/PJ-Singh-001/Cubic)
