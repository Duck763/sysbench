thermobench for arm64 Linux, offline
====================================

Thermobench (https://github.com/CTU-IIG/thermobench) runs a benchmark and records
temperature sensors, CPU load and frequency, and the benchmark's output into a
CSV file.

Everything here is a static binary: it runs on any arm64 (aarch64) Linux, with no
libraries needed.

  tar xzf thermobench-*-linux-arm64.tar.gz
  cd thermobench-*-linux-arm64
  ./thermobench --help
  ./thermobench --cpu-usage --time=60 --output=run.csv -- benchmarks/CPU/instr/read

With no --sensor or --sensors_file, all thermal zones in
/sys/devices/virtual/thermal/ are recorded. sensors.imx8 and sensors.tx2 are
example sensor files for i.MX8 and Jetson TX2 boards.

benchmarks/ holds the benchmark programs that come with thermobench (CPU and
memory loads, CoreMark, CoreMark-PRO, TACLeBench, tinyrenderer and others).
Benchmark threads pin themselves to CPUs; pass "-m <mask>" to the benchmark
to choose which, for example:  ./thermobench -- benchmarks/CPU/instr/read -m1
