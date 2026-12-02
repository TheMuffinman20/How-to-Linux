# FAQ

## How do I know whether my computer uses UEFI or BIOS?

In Windows, press **Win + R**, enter `msinfo32`, and press **Enter**. Under **BIOS Mode**, you will see **UEFI** or **Legacy** (BIOS).

## Why does my USB stick not appear in the boot menu?

Check that the USB stick was flashed correctly and that it is connected before you start the PC. If it still does not appear, open the BIOS/UEFI settings and manually select the USB stick as the boot option.

## What if BitLocker prevents me from starting Linux?

BitLocker may ask for a recovery key after you change the boot settings. Disable BitLocker in Windows before you begin. If you no longer know your recovery key, you can find it at [aka.ms/myrecoverykey](https://aka.ms/myrecoverykey).

## Why can I not open my Windows files from Linux?

**Fast Startup** in Windows locks your Windows partition, preventing Linux from opening it. Disable it by opening **PowerShell** as administrator and running:

```powershell
powercfg /h off
```

## What if the installer does not detect Windows?

Check whether you have created enough free space in Windows. If the installer still does not detect Windows, configure the partitions manually.

## Why is the clock incorrect in Windows after starting Linux?

Linux uses UTC for the hardware clock by default, while Windows uses local time. Configure Linux to use local time too:

```bash
timedatectl set-local-rtc 1 --adjust-system-clock
```

## Why can I not connect to eduroam?

Eduroam requires a username and a password, but the shell network settings only request a password. Create the connection with `nmcli`, NetworkManager's command-line tool:

```bash
nmcli connection add \
  type wifi \
  con-name eduroam \
  ifname wlan0 \
  ssid eduroam \
  wifi-sec.key-mgmt wpa-eap \
  802-1x.eap peap \
  802-1x.phase2-auth mschapv2 \
  802-1x.identity "USERNAME@institution.be" \
  802-1x.password "PASSWORD" \
  802-1x.system-ca-certs yes

nmcli connection up eduroam
```

Replace `wlan0` with the name of your Wi-Fi adapter (which you can find with `nmcli device`).

## What if I want to remove Linux later?

If you are using dual boot, you can delete the Linux partitions and return the free space to Windows.

> [!CAUTION]
> Only delete partitions that you created yourself for Linux. Leave the Windows EFI partition intact, otherwise Windows will no longer start.

**Using the graphical tool**

1. Enter **Create and format hard disk partitions** in your search bar.
2. Right-click the Linux boot partition (the small partition) and select **Delete volume**.
3. Right-click the Linux partition (the large partition) and select **Delete volume**.
4. Right-click your Windows partition (usually `C:`) and select **Extend volume**.
5. Click **Next** to add the freed space.

**Using Diskpart**

If you cannot delete a partition (you only see **Help**) or **Extend volume** is grayed out, another partition may remain between `C:` and the **Unallocated space**. Remove it with Diskpart:

1. Open **PowerShell** as administrator and enter `diskpart`.
2. Enter `list disk` and select your disk with `select disk <number>`.
3. Enter `list partition` and identify the Linux partitions by their size.
4. Select a partition with `select partition <number>`.
5. Delete it with `delete partition override`.
6. Repeat steps 4 and 5 for every Linux partition.

Then return to **Create and format hard disk partitions** and extend `C:` as described above.

> [!NOTE]
> For other questions, you can visit the IT Lab, where students and lecturers are ready to help you as quickly and effectively as possible. Feel free to stop by!