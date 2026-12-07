GNU Radio for arm64 Linux, offline
===================================

Two ways to install; pick one.

1. gnuradio-3.10.12.0-linux-arm64.tar.gz - built from source, self-contained
-----------------------------------------------------------------------------
GNU Radio 3.10.12.0 compiled from source. The bundle brings everything it needs -
its own C library, Python 3.12, NumPy/SciPy/Matplotlib, Qt5, GTK3 and SDR drivers -
and uses nothing from the system it runs on, so it works on any arm64 (aarch64)
Linux without installing packages or needing root.

  tar xzf gnuradio-3.10.12.0-linux-arm64.tar.gz
  cd gnuradio-3.10.12.0-linux-arm64
  bin/gnuradio-companion          the flowgraph editor (needs a desktop / X11 or Wayland)
  bin/gnuradio-config-info --version
  bin/python3 my_flowgraph.py     run a flowgraph with the bundled Python

Add the bin folder to PATH to use the programs by name, e.g. in ~/.bashrc:

  export PATH=/path/to/gnuradio-3.10.12.0-linux-arm64/bin:$PATH

Everything in bin/ is a launcher; the real files are in root/. Keep the folder
together; it can be moved anywhere.

Included: all standard GNU Radio modules (analog, audio, blocks, channels,
digital, dtv, fec, fft, filter, iio, network, pdu, qtgui, soapy, trellis, uhd,
video-sdl, vocoder, wavelet, zeromq) and the companion GUI. SDR hardware through
SoapySDR (RTL-SDR, HackRF, Airspy, BladeRF, LimeSDR, ...) and UHD (Ettus USRP):
bin/SoapySDRUtil --find, bin/uhd_find_devices.

2. gnuradio-ubuntu-arm64-debs.tar - Ubuntu's packages
------------------------------------------------------
Ubuntu's own GNU Radio packages plus everything they depend on:

  ubuntu-22.04/   GNU Radio 3.10.1
  ubuntu-24.04/   GNU Radio 3.10.9

  tar xf gnuradio-ubuntu-arm64-debs.tar
  cd gnuradio-ubuntu-arm64-debs
  sudo ./install.sh

install.sh picks the folder for your Ubuntu release and installs it with apt.
Nothing is downloaded, and apt will not remove any installed package; if
something can't be satisfied it stops without changes.

Tested offline on a release-day Ubuntu Server image and a minimal Ubuntu image
for each release. A desktop install that has never been updated may have older
versions of some desktop libraries; if apt stops with a dependency error there,
use the self-contained build instead.

Notes
-----
  * USB SDRs need permission to access the device: run as root, or install the
    vendor's udev rules on the target.
  * USRPs need UHD FPGA images, which are downloaded from the internet; copy them
    from a connected machine and set UHD_IMAGES_DIR to their folder.
  * volk_profile, run once, makes GNU Radio's math kernels faster on your CPU.
  * gr-osmosdr is not part of GNU Radio and is not included; use the Soapy blocks.
