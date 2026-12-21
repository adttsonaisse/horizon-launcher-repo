# horizon-launcher-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`horizon-launcher-bin`** (Horizon Minecraft Java Edition launcher rewritten in Rust) dari [https://github.com/horizon-rust/horizon](https://github.com/horizon-rust/horizon).

Workflow GitHub Actions berjalan otomatis setiap 4 jam untuk mengecek versi stable terbaru upstream, memperbarui `PKGBUILD`, build `.pkg.tar.zst` di container `archlinux:base-devel`, dan menerbitkan ke tag tetap **`repo`**.

## Install

Tambahkan ke bagian bawah `/etc/pacman.conf`:

```ini
[horizon-launcher-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/horizon-launcher-repo/releases/download/repo
```

Lalu sinkronkan dan install:

```bash
sudo pacman -Syu horizon-launcher-bin
```
