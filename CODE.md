this contains the code used in github codespace



#!/bin/bash
set -e

sudo apt-get update && sudo apt-get install -y live-build xorriso curl debian-archive-keyring
rm -rf feather-linux
mkdir -p /tmp/feather-linux && cd /tmp/feather-linux

lb config --mode debian --distribution trixie --binary-images iso-hybrid --bootloader none --linux-packages none --security false --initsystem systemd --mirror-bootstrap http://deb.debian.org/debian --mirror-chroot http://deb.debian.org/debian --mirror-binary http://deb.debian.org/debian

mkdir -p config/package-lists config/hooks/normal config/hooks/binary config/includes.chroot/etc/skel

cat << 'EOF' > config/package-lists/desktop.list.chroot
icewm lightdm lightdm-gtk-greeter xorg network-manager-gnome
kitty zsh starship fonts-jetbrains-mono
pcmanfm gvfs gvfs-backends firefox-esr
pipewire-audio pavucontrol flameshot feh rofi
git curl btop neovim unzip p7zip-full ripgrep fzf fastfetch
plymouth plymouth-themes
live-boot systemd-sysv
EOF

cat << 'EOF' > config/includes.chroot/etc/skel/.zshrc
eval "$(starship init zsh)"
alias ls='ls --color=auto'
alias ll='ls -lah'
EOF

cat << 'EOF' > config/hooks/normal/01-setup.hook.chroot
#!/bin/sh
set -e

# 1. Install Zen (Liquorix) Kernel
curl -s 'https://liquorix.net/install-liquorix.sh' | bash

# 2. Set Zsh as default shell
sed -i 's|DSHELL=/bin/bash|DSHELL=/bin/zsh|g' /etc/adduser.conf
chsh -s /bin/zsh root

# 3. Rebrand OS to "Feather"
echo "feather" > /etc/hostname
cat << 'OSREL' > /etc/os-release
PRETTY_NAME="Feather Linux (Trixie)"
NAME="Feather Linux"
VERSION_ID="1.0"
VERSION="1.0 (Light)"
ID=feather
ID_LIKE=debian
HOME_URL="https://debian.org"
OSREL

echo "Feather Linux \n \l" > /etc/issue
echo "Feather Linux" > /etc/issue.net

# 4. Set Debian logo boot splash (Plymouth) & update initramfs
plymouth-set-default-theme -R futureprototype
EOF
chmod +x config/hooks/normal/01-setup.hook.chroot

cat << 'EOF' > config/hooks/binary/01-limine.hook.binary
#!/bin/sh
set -e
LIMINE_VER="8.6.0"
curl -L "https://github.com/limine-bootloader/limine/releases/download/v${LIMINE_VER}/limine-${LIMINE_VER}.tar.gz
tar -xzf limine.tar.gz

mkdir -p binary/boot/limine binary/EFI/BOOT
cp limine-${LIMINE_VER}/bin/limine-bios.sys binary/boot/limine/
cp limine-${LIMINE_VER}/bin/limine-bios-cd.bin binary/boot/limine/
cp limine-${LIMINE_VER}/bin/limine-uefi-cd.bin binary/boot/limine/
cp limine-${LIMINE_VER}/bin/BOOTX64.EFI binary/EFI/BOOT/

cat << 'INNER' > binary/boot/limine/limine.conf
timeout: 5

/Feather Linux (IceWM + Zen Kernel)
    protocol: linux
    kernel_path: boot():/live/vmlinuz
    cmdline: boot=live components quiet splash
    module_path: boot():/live/initrd.img
INNER

xorriso -as mkisofs -b boot/limine/limine-bios-cd.bin \
  -no-emul-boot -boot-load-size 4 -boot-info-table \
  --efi-boot boot/limine/limine-uefi-cd.bin \
  -efi-boot-part --efi-boot-image --protective-msdos-label \
  binary -o feather-linux-amd64.iso

./limine-${LIMINE_VER}/bin/limine bios-install feather-linux-amd64.iso
EOF
chmod +x config/hooks/binary/01-limine.hook.binary

sudo lb build && cp /tmp/feather-linux/*.iso /workspaces/Feather/
