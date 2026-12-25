# Ubuntu Post-Installation Setup Checklist

A structured guide for updating the system, installing essential tools, configuring Flatpak, and setting up KVM virtualization.

---

## 1. System Updates & Drivers
- [ ] **Update System Packages**
  ```bash
  sudo apt update 
  sudo apt upgrade
  ```
- [ ] **Update Snap Packages**
  ```bash
  sudo snap refresh
  ```

---

## 2. Core Tools, Libraries & Codecs
- [ ] **Install Essential CLI Tools & Fonts**
  ```bash
  sudo apt install libfuse2t64 gufw curl git micro duf btop fastfetch fonts-jetbrains-mono
  ```
- [ ] **Install Media Codecs & Microsoft Fonts**
  ```bash
  sudo apt install ubuntu-restricted-extras
  ```

---

## 3. Flatpak & Applications
- [ ] **Set up Flatpak & Bazaar (App Store)**
  *Ensure Flatpak is installed and the Flathub repository is added, then install Bazaar.*
```bash
sudo apt install flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub io.github.kolunmi.Bazaar
reboot
```
- [ ] **Install Flatpak Applications**
  * Cine
  * Fragments
  * LibreWolf
  * Video Downloader
- [ ] **Install Zed Editor**
  ```bash
  curl -f https://zed.dev/install.sh | sh
  ```
- [ ] **Install Fresh Editor**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/sinelaw/fresh/refs/heads/master/scripts/install.sh | sh
  ```

---

## 4. Virtualization (KVM / QEMU)
- [ ] **Install KVM, Libvirt, and Virt-Manager**
  ```bash
  sudo apt install qemu-system-x86 libvirt-daemon-system virtinst \
      virt-manager virt-viewer ovmf swtpm qemu-utils guestfs-tools \
      libosinfo-bin tuned virtiofsd
  ```
