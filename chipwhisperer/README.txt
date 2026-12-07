ChipWhisperer 7.0.0 offline install for WSL on Windows
=======================================================

Supports Ubuntu 22.04 and 24.04 in WSL 2 on an x86-64 Windows PC. Nothing is
downloaded during the install.

Contents
  chipwhisperer-7.0.0-linux-offline.tar    everything for the WSL side
    chipwhisperer/      ChipWhisperer 7.0.0 source with the Jupyter tutorials
    cwgcc.tar.xz        NewAE's ARM compiler (the one their installer downloads)
    ubuntu-22.04/       apt packages and Python wheels for 22.04
    ubuntu-24.04/       apt packages and Python wheels for 24.04
    install.sh          the installer

You also need usbipd-win, which passes USB devices from Windows to WSL. It is
not included here; download it on a computer with internet access (step 1).

On 22.04, ChipWhisperer runs on Python 3.11 (Ubuntu's python3.11 package),
because ChipWhisperer 7 needs Python 3.11 or newer and 22.04's default is 3.10.


1. Windows: install usbipd-win
------------------------------
On a computer with internet access, download usbipd-win_5.3.0_x64.msi from

  https://github.com/dorssel/usbipd-win/releases/tag/v5.3.0

(under "Assets"), and copy it to the offline PC along with this folder. On the
offline PC, double-click the .msi and accept the prompts.


2. WSL: install ChipWhisperer
-----------------------------
Open your Ubuntu WSL terminal. If this folder is at C:\cw-offline, run:

  cd ~
  tar xf /mnt/c/cw-offline/chipwhisperer-7.0.0-linux-offline.tar
  ./chipwhisperer-offline/install.sh -u ~

This installs to ~/chipwhisperer and asks for your sudo password. The -u flag
sets up USB permissions. Afterwards you can delete ~/chipwhisperer-offline.

USB permissions need systemd running in WSL. Check with:
  cat /etc/wsl.conf
It should contain:
  [boot]
  systemd=true
If it doesn't, add those two lines (sudo nano /etc/wsl.conf).

Then restart WSL so the settings and the new group membership apply. In a
Windows terminal (PowerShell):
  wsl --shutdown
and open Ubuntu again.


3. Connect the ChipWhisperer to WSL (each time you plug it in)
-------------------------------------------------------------
Keep a WSL terminal open. In PowerShell:

  usbipd list
      Find the ChipWhisperer and note its BUSID, for example 2-3.

  usbipd bind --busid 2-3
      Needed only once per device and USB port. Run PowerShell as
      Administrator for this one.

  usbipd attach --wsl --busid 2-3 --auto-attach
      Leave this running. --auto-attach reconnects the device when it resets,
      for example during a firmware update.

Check that WSL sees it:
  lsusb | grep -i newae


4. Run ChipWhisperer
--------------------
  ~/chipwhisperer/runcw.sh

This starts Jupyter Lab and prints a link starting with
http://localhost:8888/... Open that link in your Windows web browser.

To use ChipWhisperer from a terminal or your own scripts instead:
  source ~/chipwhisperer/setup_cw_env.sh


If the install stops
--------------------
The installer will not remove any existing package. If apt reports a
dependency it cannot satisfy, it stops without changing the system. The usual
cause is a WSL distro that is not stock Ubuntu 22.04 or 24.04.
