Nice — this’ll make reinstalling or rebuilding super easy 🔧

Below is a Debian 13 preseed-style (automated) setup that:
	•	Builds your RAID1 (100 GB) for /
	•	Builds your RAID5 (~4 TB) for /data
	•	Sets up EFI boot on all 3 NVMe drives
	•	Uses ext4 everywhere (you can swap /data to btrfs if you prefer)
	•	Finishes ready for use as a K3s + NFS + VM host

⸻

🧾 Debian 13 Preseed / Auto-install Script

Save this as, for example:
preseed.cfg or auto.cfg
Then boot the Debian installer with:

auto url=file:///cdrom/preseed.cfg priority=critical

(or from PXE/USB with preseed/file= pointing to it)

⸻


# ===============================
# Debian 13 Automated Install
# Host: Minisforum MS01 (3x2TB NVMe)
# Layout: RAID1 (OS) + RAID5 (Data)
# ===============================

d-i debian-installer/locale string en_CA.UTF-8
d-i keyboard-configuration/xkb-keymap select us
d-i time/zone string America/Vancouver
d-i clock-setup/utc boolean true
d-i clock-setup/ntp boolean true

# --- Networking ---
d-i netcfg/choose_interface select auto
d-i netcfg/get_hostname string homelab
d-i netcfg/get_domain string local

# --- Mirrors ---
d-i mirror/country string manual
d-i mirror/http/hostname string deb.debian.org
d-i mirror/http/directory string /debian
d-i mirror/http/proxy string

# --- Users ---
d-i passwd/root-login boolean false
d-i passwd/user-fullname string admin
d-i passwd/username string admin
d-i passwd/user-password password changeme
d-i passwd/user-password-again password changeme

# --- Partitioning ---
d-i partman-auto/method string raid
d-i partman-lvm/device_remove_lvm boolean true
d-i partman-md/device_remove_md boolean true
d-i partman/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nooverwrite boolean true

# Define drives
d-i partman-auto/disk string /dev/nvme0n1 /dev/nvme1n1 /dev/nvme2n1
d-i partman-auto/expert_recipe string                         \
      raidboot ::                                             \
        512 512 512 fat32                                    \
          $primary{ } $bootable{ } method{ efi } format{ } . \
        102400 102400 102400 ext4                            \
          method{ raid } .                                   \
        1900000 1900000 1900000 ext4                         \
          method{ raid } .

# RAID setup
d-i partman-md/confirm boolean true
d-i partman-md/confirm_nooverwrite boolean true
d-i partman-md/device_remove_md boolean true
d-i partman-md/0/device string /dev/nvme0n1 /dev/nvme1n1
d-i partman-md/0/level string 1
d-i partman-md/0/numspares string 1
d-i partman-md/0/raid-devices string 2
d-i partman-md/0/active boolean true
d-i partman-md/0/device_list string /dev/nvme0n1p2 /dev/nvme1n1p2
d-i partman-md/0/label string mdboot
d-i partman-md/1/device string /dev/nvme0n1 /dev/nvme1n1 /dev/nvme2n1
d-i partman-md/1/level string 5
d-i partman-md/1/numspares string 0
d-i partman-md/1/raid-devices string 3
d-i partman-md/1/active boolean true
d-i partman-md/1/device_list string /dev/nvme0n1p3 /dev/nvme1n1p3 /dev/nvme2n1p3
d-i partman-md/1/label string mddata

# Filesystem setup
d-i partman-auto/choose_recipe select raidboot
d-i partman-auto/raid/recipe string \
    1 2 0 ext4 /dev/md/mdboot     \
      method{ format } format{ } use_filesystem{ } filesystem{ ext4 } \
      mountpoint{ / } . \
    1 3 0 ext4 /dev/md/mddata     \
      method{ format } format{ } use_filesystem{ } filesystem{ ext4 } \
      mountpoint{ /data } .

# --- Bootloader ---
d-i grub-installer/only_debian boolean true
d-i grub-installer/bootdev string /dev/nvme0n1 /dev/nvme1n1 /dev/nvme2n1
d-i grub-installer/efi boolean true
d-i finish-install/reboot_in_progress note

# --- Packages ---
tasksel tasksel/first multiselect standard, ssh-server
d-i pkgsel/include string curl vim mdadm btrfs-progs nfs-kernel-server qemu-kvm libvirt-daemon-system virt-manager cockpit
d-i pkgsel/upgrade select full-upgrade

# --- Post-install commands ---
d-i preseed/late_command string \
    in-target systemctl enable fstrim.timer ; \
    in-target mdadm --detail --scan >> /etc/mdadm/mdadm.conf ; \
    in-target update-initramfs -u ; \
    in-target mkdir -p /data/longhorn /data/vm /data/nfs


⸻

🧰 After Install

Once it reboots:

cat /proc/mdstat
sudo mdadm --detail /dev/md0
sudo mdadm --detail /dev/md1
lsblk

You should see:
	•	/dev/md0 → RAID1 (mounted at /)
	•	/dev/md1 → RAID5 (mounted at /data)
	•	EFI partitions on all NVMEs

Then:

sudo fstrim -av
sudo systemctl enable --now fstrim.timer


⸻

💡 Optional Tweaks

If you want /data as btrfs (better for Longhorn or snapshots), just edit this line in the preseed:

filesystem{ ext4 }

→

filesystem{ btrfs }


⸻

Would you like me to make a cloud-init version of this (so you can reuse it for automated rebuilds with Debian 13 cloud images too)? It’s great if you later manage the host through Proxmox or Cockpit.