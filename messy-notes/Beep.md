# The Kernel Beep

## Classic hardware speaker, configuration

- Basic diagnostics

      beep --verbose -f 1000 -l 200

- Kernel driver, if necessary

      sudo modprobe pcspkr

  - If it isn't enough, force the add event

        sudo modprobe -r pcspkr && sudo modprobe pcspkr

- The solution does _not_ require `input` group membership.
  `/etc/udev/rules.d/70-pcspkr-beep.rules`:

      ACTION=="add|change", SUBSYSTEM=="input", ATTRS{name}=="PC Speaker", ENV{DEVNAME}!="", TAG+="uaccess"

- Check for the device

      ls -la /dev/input/by-path/platform-pcspkr-event-spkr
      lrwxrwxrwx - root 29 Nov 19:38 /dev/input/by-path/platform-pcspkr-event-spkr -> ../event5

- Without logging out
  - Simple

        sudo udevadm control --reload-rules && sudo udevadm trigger

  - Targeted

        sudo udevadm control --reload-rules
        sudo udevadm trigger --action=add /dev/input/event5

- Check

      getfacl -p /dev/input/by-path/platform-pcspkr-event-spkr
      # file: /dev/input/by-path/platform-pcspkr-event-spkr
      # owner: root
      # group: input
      user::rw-
      user:username:rw-  # This one is the key
      group::rw-
      mask::rw-
      other::---

## ALSA sound card driver for the PC speaker

- Kernel drivers
  - Unload

        sudo modprobe -r pcspkr

  - Load

        sudo modprobe snd-pcsp

### If there's no `snd-pcsp`

- List the available audio devices

      lspci -k | grep -A 3 -i audio

- Create `/etc/modprobe.d/hda-beep.conf`

      echo "options snd-hda-intel beep_mode=1" | sudo tee /etc/modprobe.d/hda-beep.conf

- Reboot and check (`/etc/modules-load.d/pcspkr.conf`)

      lsmod | grep pcspkr
