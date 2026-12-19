# Linux kernel and drivers

## LTS (Long-Term Service) kernel

- Arch Linux

      sudo pacman -S linux-lts linux-lts-headers
      sudo update-grub

- Manjaro
  - Installed kernels

        mhwd-kernel -li

  - Available kernels

        mhwd-kernel -l

  - Install

        sudo mhwd-kernel -i linux618

  - Uninstall

        sudo mhwd-kernel -r linux612

  - Check file system (ext4 for save default)

        df -T /boot

  - Check GRUB

        grep -E 'GRUB_DEFAULT|GRUB_SAVEDEFAULT' /etc/default/grub

## Nvidia

- Arch Linux (for any kernel, `nvidia-open-dkms`)

      sudo pacman -S nvidia-open-lts
