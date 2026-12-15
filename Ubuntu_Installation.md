# Dual-Booting Ubuntu 26.04 LTS on a Windows 11 Laptop with an RTX 5060

Installing Ubuntu 26.04 LTS as a dual-boot on your Windows 11 laptop with an RTX 5060 is a straightforward process, but the RTX 5060 specifically introduces a known issue during the live USB boot that you must work around. The key is to disable Secure Boot and use the `nomodeset` kernel parameter to get the installer running, then install the proprietary NVIDIA driver afterward.

---

## ⚠️ Critical First Steps & Backups

Before touching partitions, you must prepare Windows to avoid data loss or boot failures.

1. **Back Up Everything:** This cannot be stressed enough. Back up your personal files, but most importantly, **back up your BitLocker Recovery Key** if you use BitLocker. Resizing partitions can trigger a recovery prompt, and without the key, you could be locked out of Windows permanently./Turn off BitLocker [Done]

2. **Disable Fast Startup:** In Windows, go to Control Panel > Power Options > Choose what the power buttons do > Change settings that are currently unavailable. Uncheck **Turn on fast startup**. This prevents Windows from hibernating, which can corrupt files when Linux accesses the drive. [Done]

3. **Disable Secure Boot (Required for RTX 5060):** Users report that the Ubuntu 26.04 live USB will hang or fail to boot with the RTX 5060 if Secure Boot is enabled due to driver signature issues. Reboot into your BIOS/UEFI (usually F2, F10, or Del) and set **Secure Boot to Disabled**.     [Done]

4. **Create Unallocated Space:** In Windows run, open Disk Management (`diskmgmt.msc`). Right-click your main drive (usually C:) and select "Shrink Volume." Shrink it by at least **80GB** (150GB+ is recommended for development). Leave the space as **Unallocated**; do not create a new volume.
(1024 * 300 for 300GB) [Done]

---

## 💾 Create the Ubuntu Bootable USB [Done]

1. Download the **Ubuntu 26.04 LTS Desktop** ISO from the official Ubuntu website.
2. Download **Rufus** (rufus.ie) on your Windows machine.
3. Insert a USB drive (8GB+). Open Rufus, select your USB device, and select the Ubuntu ISO.
4. Set **Partition scheme** to **GPT** and **Target system** to **UEFI (non CSM)**. Click Start and wait for it to finish.

---

## 🛠️ Boot the Installer (RTX 5060 Workaround)

This is the most critical step for your specific GPU.

1. Reboot your laptop and enter the boot menu (F12, F10, etc.). Select your USB drive.
1.5 Enter BIOS using F2 and turn on F12 Boot Menu if it does not work
2. When the GRUB menu appears, **do not** just hit Enter on "Try or Install Ubuntu." This will likely result in a black screen due to the RTX 5060.  (Does not matter)
3. Highlight the "Try or Install Ubuntu" option, press **`e`** to edit the boot parameters.
4. Find the line that starts with `linux` and look for `quiet splash`. Add **`nomodeset`** to the end of that line (e.g., `quiet splash nomodeset`).
5. Press **F10** or **Ctrl+X** to boot. You should now reach the live desktop environment.

---

## 📦 Installation & Partitioning

1. Once on the live desktop, click **Install Ubuntu**. Connect to Wi-Fi when prompted.
2. Choose **Interactive installation** and the **Default selection** (or Extended if you want more tools).
3. At the **Disk setup** screen, choose **Manual installation**. This is safer than "Install alongside" to ensure you use the exact unallocated space.
4. Locate the **free space** you created earlier. Create the following partitions (sizes are suggestions):
    * **EFI System Partition:** ~1GB (if you are installing on the same disk as Windows, the installer might automatically use the existing Windows EFI partition. **Do not format it**; just ensure it is mounted as `/boot/efi`).
    * **Root (`/`):** 30–50GB, Format: **ext4**.
    * **Home (`/home`):** The remaining space (or a large portion), Format: **ext4**.
5. **Crucial:** At the bottom "Device for boot loader installation," ensure it points to the **entire disk** (e.g., `/dev/nvme0n1`), not a specific partition like `/dev/nvme0n1p1`. Double-check that you are not formatting any Windows NTFS partitions.
6. Click **Install Now** and proceed with the timezone and user setup.

---

## 🎮 Post-Install: NVIDIA Driver & Boot

1. **First Boot:** Reboot and remove the USB. You should see the GRUB menu where you can select Ubuntu or Windows.
2. **Install the Driver:** Once logged into Ubuntu, open a Terminal (`Ctrl+Alt+T`). Run the following command to install the recommended proprietary driver:
    ```bash
    sudo ubuntu-drivers install