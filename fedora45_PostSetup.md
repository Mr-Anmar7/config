# Fedora 45 Post-Installation Guide

## 1. Initial System Tweaks & Debloating

### Disable GNOME Software Auto-Updates
Prevent automatic background downloads to save bandwidth and avoid unexpected updates:
```bash
gsettings set org.gnome.software download-updates false
```

### Change Hostname
Replace `your-new-hostname` with your desired machine name:
```bash
sudo hostnamectl set-hostname your-new-hostname
```

### Remove Unwanted Pre-installed Apps
Remove LibreOffice, Weather, Contacts, Simple Scan, and Gnome Characters`):
```bash
sudo dnf remove libreoffice* gnome-weather gnome-contacts simple-scan gnome-characters
```

### Update /etc/dnf/dnf.conf
```bash
sudo tee -a /etc/dnf/dnf.conf << 'EOF'
installonly_limit=2
max_parallel_downloads=7
defaultyes=True
EOF
```

---

## 2. System & Firmware Updates

Update all system packages first so you are running the latest kernel before installing third-party repositories or GPU drivers:
```bash
sudo dnf update --refresh
```

### Update Firmware
Check for and apply hardware firmware updates:
```bash
sudo fwupdmgr get-devices
sudo fwupdmgr refresh --force
sudo fwupdmgr get-updates
sudo fwupdmgr update
```

> **Reboot Now** if a new kernel or firmware update was installed.

---

## 3. Repositories & Flatpak Setup

### Enable RPM Fusion (Free & Non-Free)
```bash
sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

### Install AppStream Metadata & Refresh
```bash
sudo dnf install rpmfusion-free-appstream-data rpmfusion-nonfree-appstream-data
sudo dnf update --refresh
```

### Switch Flatpak from Fedora to Flathub
Remove the filtered Fedora remote and add the full Flathub repository:
```bash
flatpak remote-delete fedora --force
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --if-not-exists --subset=verified flathub https://flathub.org/repo/flathub.flatpakrepo
```

---

## 4. NVIDIA Drivers & Secure Boot Check

### Check Secure Boot Status
If Secure Boot is enabled, you will need to enroll a MOK key after installing the NVIDIA drivers (or disable Secure Boot in BIOS):
```bash
mokutil --sb-state
```

### Install NVIDIA Drivers & CUDA Support
```bash
sudo dnf install akmod-nvidia xorg-x11-drv-nvidia-cuda
```

> **Important:** Wait about 5 minutes for `akmods` to finish building the kernel module before rebooting. You can check if it's done with:
> ```bash
> modinfo -F version nvidia
> ```
> Once it outputs a version number, **reboot your system**.

### Verify After Reboot
```bash
nvidia-smi
```

---

## 5. Multimedia Codecs & Hardware Acceleration

Enable the Cisco OpenH264 repo and install full audio/video codecs and GPU hardware acceleration drivers:
```bash
sudo dnf config-manager setopt fedora-cisco-openh264.enabled=1
# Note: On older DNF4 syntax, use: sudo dnf config-manager --set-enabled fedora-cisco-openh264

sudo dnf swap ffmpeg-free ffmpeg --allowerasing
sudo dnf update @multimedia --setopt="install_weak_deps=False" --exclude=PackageKit-gstreamer-plugin
sudo dnf install ffmpeg-libs libva libva-utils intel-media-driver libva-nvidia-driver
sudo dnf install openh264 gstreamer1-plugin-openh264 mozilla-openh264
```

---

## 6. GNOME Customization & Appearance

Install Tweaks, Extensions Manager, themes, icons, and the JetBrains Mono font:
```bash
sudo dnf install gnome-tweaks gnome-extensions-app yaru-icon-theme jetbrains-mono-fonts
```
OR just add the buttons
```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'appmenu:minimize,maximize,close'
# gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```
Extensions 
  * Hot Edge
  * Caffeine 
  * AppIndicator

---

## 7. Essential Utilities & Boot Optimization

### Install CLI & System Utilities
```bash
sudo dnf install fuse-libs fastfetch nvtop btop micro duf ncdu lm_sensors ntfs-3g wmctrl p7zip p7zip-plugins unrar
```
  
### Speed Up Boot Time
Disable the service that pauses boot while waiting for a network connection:
```bash
sudo systemctl disable NetworkManager-wait-online.service
```

### Install Flatpak Apps
```bash
flatpak install flathub io.github.kolunmi.Bazaar
flatpak install flathub io.github.diegopvlk.Cine
flatpak install flathub io.gitlab.librewolf-community
flatpak install flathub com.github.unrud.VideoDownloader
flatpak install flathub de.haeckerfelix.Fragments
```
OR 
```bash
sudo dnf install qbittorrent
```

---

## 8. Virtualization (KVM / QEMU / Virt-Manager)

Install the virtualization stack and add your user to the `libvirt` group:
```bash
sudo dnf install qemu-kvm libvirt virt-install virt-manager virt-viewer edk2-ovmf swtpm qemu-img guestfs-tools libosinfo tuned virt-top
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt $(whoami)
```

*(Log out and back in for the group change to take effect.)*

---

## 9. Development Environment

### MySQL Server
Install and start the MySQL service:
```bash
sudo dnf install mysql-server
sudo systemctl enable --now mysqld
systemctl status mysqld --no-pager
mysql --version; mysqld --version
```

Check current root authentication state:
```bash
sudo mysql -e "SELECT user, host, plugin, authentication_string = '' AS empty_pw FROM mysql.user;"
```

Set a root password safely via interactive prompt:
```bash
read -rsp "MySQL root password: " MYSQL_ROOT_PW; echo
sudo mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED BY '${MYSQL_ROOT_PW}';"
unset MYSQL_ROOT_PW
```

Verify root login:
```bash
mysql -u root -p
```

Disable service if not needed
```bash
sudo systemctl stop mysqld
sudo systemctl disable mysqld
```

### PHP & Composer
Install PHP with common extensions and Composer:
```bash
sudo dnf install php php-common php-mysqlnd php-xml php-json php-gd php-mbstring composer
```

### Zed Editor
Install the Zed code editor via its official install script:
```bash
curl -f https://zed.dev/install.sh | sh
```

### Install Fresh Editor
```bash
curl -fsSL https://raw.githubusercontent.com/sinelaw/fresh/refs/heads/master/scripts/install.sh | sh
```

### Steam
Install the Steam Game Launcher via RPM official:
```bash
sudo dnf install steam
```
*(First run from terminal incase of errors.)*
