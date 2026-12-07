lm-sensors for arm64 Linux, offline
====================================

Two ways to install; pick one.

1. lm-sensors-3.6.2-linux-arm64.tar.gz - built from source (lm-sensors 3.6.2)
------------------------------------------------------------------------------
Static binaries: they run on any arm64 (aarch64) Linux, with no libraries needed.

  tar xzf lm-sensors-3.6.2-linux-arm64.tar.gz
  cd lm-sensors-3.6.2-linux-arm64
  ./bin/sensors                 run without installing
  sudo ./install.sh             or install to /usr/local and /etc

Contents:
  bin/sensors                 show sensor readings
  sbin/sensors-detect         probe for sensor chips (Perl script; Ubuntu has Perl)
  sbin/pwmconfig, fancontrol  fan speed control (shell scripts)
  etc/sensors3.conf           default chip configuration
  man/                        manual pages

2. lm-sensors-ubuntu-arm64-debs.tar - Ubuntu's packages (lm-sensors 3.6.0)
--------------------------------------------------------------------------
Ubuntu's lm-sensors and fancontrol packages plus everything they depend on, for
Ubuntu 22.04 and 24.04 on arm64.

  tar xf lm-sensors-ubuntu-arm64-debs.tar
  cd lm-sensors-ubuntu-arm64-debs
  sudo ./install.sh

install.sh picks the folder for your Ubuntu release and installs it with apt.
Nothing is downloaded, and apt will not remove any installed package.

Both were tested offline: the static build on Ubuntu 22.04, Ubuntu 24.04 and
Alpine; the packages on a release-day Ubuntu Server image and a minimal Ubuntu
image for each release.

On many ARM boards the CPU temperature comes from the kernel's thermal zones
rather than a hwmon chip; "sensors" shows those that the kernel exposes as hwmon
(for example cpu_thermal-virtual-0 on a Raspberry Pi).
