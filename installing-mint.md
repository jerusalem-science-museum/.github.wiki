# Installing Linux Mint

This guide walks you through installing Linux Mint Cinnamon on a kiosk computer. This is the first step in setting up a new kiosk.

## What You Need

- A USB stick (at least 4 GB)
- The computer you want to install Mint on
- A separate computer to download the ISO and flash the USB (or do this in advance)
- An internet connection

## Steps

1. Download the Linux Mint ISO from the [official Mint website](https://linuxmint.com/download.php). Choose the **Cinnamon** edition.
2. Download [Balena Etcher](https://etcher.balena.io/#download-etcher) — a tool for writing the ISO to a USB stick.
3. Open Balena Etcher, select the Mint ISO file, select your USB stick, and click Flash.
4. Plug the USB into the kiosk computer. Turn it on and press **F10**, **F12**, or **F2** during boot to open the boot menu (the key depends on the computer brand). Select the USB drive or "Linux Mint Cinnamon".
5. Once Mint loads from the USB, click the **"Install Linux Mint"** button on the desktop. Select **English** as the language.
6. When asked about multimedia codecs, check the box to install them:
   <img width="177" height="27" alt="image" src="https://github.com/user-attachments/assets/339eccfa-2159-4f19-ab77-0252842388c1" />
7. For the installation type, select **"Erase disk and install Linux Mint"** (this wipes the hard drive and does a clean install). Click Install, then Continue. Select **Jerusalem** as the timezone.
   <img width="258" height="23" alt="image" src="https://github.com/user-attachments/assets/241e313d-95df-4449-b923-2df0fc8c7aaf" />
8. Enter a username and password for the computer. Select **"Log in automatically"** — this is important for a kiosk since nobody will be there to type a password on boot.
   <img width="156" height="24" alt="image" src="https://github.com/user-attachments/assets/c82d922b-7ade-4ab4-b3ce-aa3af3d553b6" />
9. Wait for the installation to finish. When it's done, remove the USB stick and click **Restart Now**. The computer will reboot into Linux Mint.

## What's Next

Now that Mint is installed, run the kiosk base setup script: **[[Kiosk Base Setup]]**
