# Dual Boot Installation Guide: Ubuntu + Windows 11

## Step 1: Prep in Windows
1. Back up your data (external drive or cloud).
2. Free up space: `Win+X` → Disk Management → Shrink C: by 100GB+. Leave space unallocated.
3. Download [Ubuntu 24.04 LTS Desktop ISO](https://ubuntu.com/download/desktop).
4. Make a bootable USB (use [Rufus](https://rufus.ie) with GPT + UEFI).

## Step 2: BIOS/UEFI Check
1. Enter BIOS (F2/Del at boot).
2. Ensure Secure Boot = Enabled, Boot Mode = UEFI.

## Step 3: Install Ubuntu
1. Boot from USB (F12 menu).
2. Choose **Try or Install Ubuntu**.
3. Select **Install Ubuntu alongside Windows Boot Manager** if shown.  
   If not, use **Something Else** and partition manually (`/`, swap, `/home`).
4. Install and set up username + password.

## Step 4: Bootloader & First Boot
1. Reboot → GRUB menu appears with Ubuntu + Windows Boot Manager.
2. Select Ubuntu (default can be changed later).

## Step 5: Post-Install Tweaks
1. Update:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
2. Enable GPU/Wi-Fi drivers: **Settings → Software & Updates → Additional Drivers**.
3. Essentials:
   ```bash
   sudo apt install curl git build-essential gnome-tweaks vlc gparted -y
   ```
4. Cybersecurity tools:
   ```bash
   sudo apt install wireshark nmap john aircrack-ng metasploit-framework -y
   ```

## Step 6: Make Ubuntu Default (Optional)
Run:
```bash
sudo grub-set-default 0 && sudo update-grub
```
(Sets Ubuntu as default in GRUB).
