# How to Root a Samsung Phone Using a PC
*(Note: I am not sure if this applies to other Android devices)*

> **⚠️ IMPORTANT:**
> This method is accurate as of this repository's latest update. If more than six months have passed since the last update, please verify with an AI assistant or online forums to ensure this method still works.

> additinaly this method uses magisk 30.7 if you want to use a later version you can or use this method and then update in the magisk app(this way might give you some trouble with updateing) or try to find anoter method online.

> lastlly i tried this method only with a52 and a32 but it should work with any samsung phone or android.

## Requirements

> **⚠️ WARNING:** Unlocking the bootloader **will wipe all data** on your phone! Please back up your device before proceeding.

Before you begin, ensure your phone meets the following criteria:
*   **Carrier:** Non-US and Non-Canada carrier models only.
*   **Software:** One UI version below 8.0.
*   **Processor:** Non-MediaTek chipsets(specifically: MediaTek Helio G99, MediaTek Dimensity 6100+ and 6300)(enter your phone's model number on [GSMArena](https://www.gsmarena.com/) to check).
*   **OS:** Android 9 through Android 14.

---

## 1. Unlock the Bootloader

### A. Enable Developer Mode & OEM Unlocking
1. Go to **Settings** -> **About phone** -> **Software information**.
2. Tap on **Build number** 7 times to enable Developer Mode.
3. Go back to **Settings** -> **Developer options**.
4. Enable **OEM unlocking** and **USB debugging**.

> **⚠️ NOTE:** If "OEM unlocking" doesn't show up, restarting the phone or connecting it to Wi-Fi should fix it.

### B. Bootloader Warning Menu
1. Connect your Samsung phone to another device using a USB cable. (You can use another phone or a PC, though a PC is highly recommended).

   > **Note:** If you are connecting to another phone, make sure the phone you are trying to root is the one that is actively charging from the other.

2. Restart your Samsung phone. The moment the Samsung logo disappears, **press and hold** the Volume Up and Volume Down buttons simultaneously.
3. You will enter the bootloader warning menu (it has a light blue background). You can now release the volume buttons.
4. Press and hold the **Volume Up** button to enter the Device Unlock mode, then press **Volume Up** once more to confirm unlocking the bootloader.
5. The phone will take about 3–6 minutes to wipe all data and boot to the initial setup screen. 
*While booting, the phone will display warnings that the bootloader is unlocked. This is perfectly normal; you don't need to touch anything (it may say "press power button to continue," but it will proceed regardless).*
6. After reaching the setup screen, go to **Settings** -> **Developer options**. Under OEM unlocking, it should now say **"Bootloader already unlocked."**

---

## 2. Download Required Apps and Files

### A. Magisk App (On Phone)
Magisk is the app that takes control of your phone to grant root access.
1. On your phone, go to the [Magisk GitHub Releases page](https://github.com/topjohnwu/magisk/releases).
2. Under "Magisk v30.7," tap on `Magisk-v30.7.apk` to download it.
3. Open the downloaded file, allow any requested permissions, and install the app.

### B. Odin (On PC)
Odin is the desktop software used to flash the root files onto your phone.
1. On your PC, go to [this Odin download page](https://www.thecustomdroid.com/download-odin-flash-tool/).
2. Press `Ctrl + F` on your keyboard and search for "Patched Odin v3.14.1_3B".
3. Click the download link, which will take you to a Google Drive page.
4. Download the file and extract the folder on your PC.

### C. Your Phone's Firmware (On PC)
1. On your PC, go to [Samfw.com](https://samfw.com/).
2. Enter your phone's exact model code, choose your country, and select your Android version. *(If you are unsure which file to pick, consult an AI or a forum).*
3. Download the firmware using your preferred method (Google Drive is usually the most reliable, though I could be wrong). You may need to allow pop-ups or permissions for the download to start.
4. Once downloaded, extract the firmware folder on your PC.

---

## 3. Patch the AP File in Magisk

1. Connect your phone to your PC with a USB cable.
2. Open your PC's File Explorer, navigate to the extracted firmware folder, and copy the file starting with **`AP`** (e.g., `AP(...).tar` or `AP(...).tar.md5`) to your phone's internal storage.
3. On your phone, open the Magisk app.
4. Tap the **Install** button located in the top Magisk card.
5. Choose **"Select and patch a file,"** then locate and select the `AP` file you just copied over.
6. Tap **"Let's Go"** and wait until Magisk displays "All done!".
7. Magisk will generate a new patched file named `magisk_patched-[random_characters].tar` in your phone's Download folder.
8. Using your PC's File Explorer, move this newly patched `magisk_patched` file from your phone back to your PC.

---

## 4. Rooting the Phone

### A. Open Odin and Enter Download Mode
1. On your PC, open the extracted Odin folder, right-click the Odin `.exe` file, and select **"Run as administrator."**
2. Put your phone into Download Mode by returning to the light blue screen. To do this, repeat the steps found in the [Bootloader Warning Menu](#b-bootloader-warning-menu) section, ensuring your phone is connected to the PC.
3. Once on the light blue warning screen, press **Volume Up once** to enter Download Mode. 
4. In Odin on your PC, you should now see a blue or yellow rectangle in the top-left corner (under ID:COM), indicating your phone is recognized.

### B. Prepare Odin Files and Flash
> **⚠️ WARNING:** When loading the files below, Odin may freeze for a moment while processing them. This is normal—just wait for it to respond.

1. In Odin, load the following files into their respective slots by clicking the corresponding buttons:
   * **BL:** Choose the `BL(...).tar` or `BL(...).tar.md5` file from your firmware folder.
   * **AP:** Choose the **`magisk_patched-[random_characters].tar`** file that we generated in Magisk and moved to the PC.
   * **CP:** Choose the `CP(...).tar` or `CP(...).tar.md5` file from your firmware folder.
   * **CSC:** Choose the `CSC(...).tar` or `CSC(...).tar.md5` file from your firmware folder.
   
   > **⚠️ CRITICAL:** Do **NOT** choose the file starting with `HOME_CSC`.

2. On the left side of Odin, click the **Options** tab and ensure:
   * **Auto Reboot** is CHECKED ✅
   * **F. Reset Time** is CHECKED ✅
   * **Re-Partition** is UNCHECKED ❌

3. Click **Start** in Odin. 
4. Odin will flash your phone. After about 5 minutes, it should display **"PASS!"** in green.
5. Your phone will restart automatically to a Recovery Mode screen. That is okay! You now need to perform a factory reset from that menu. This will take about 5 more minutes and then bring you to the setup screen again.

   > **Note:** Depending on your phone model and Android version, Magisk may require some additional setup or permission steps after you finish the initial phone setup screen. Don't worry—the general steps after flashing remain the same.

6. After completing the setup screen, open the Magisk app (if it was deleted during the flash, simply download and install the APK again). Magisk may ask to install "Additional Setup Required"—allow it to do so and let the phone reboot if needed.

### C. Verify Root Access
1. Once done, return to the Magisk app and look at the tabs at the bottom. If you see a tab called **"Superuser"** and it lets you open it, your phone is successfully rooted! :)
2. That tab is where you will choose which apps are granted superuser privileges (full control).
