# Rıfat Kınalı

Maritime OT cybersecurity researcher. I work on the security of ship networks: the navigation data on the bridge (NMEA 0183, NMEA 2000, AIS) and the machinery control network.

Part of that work is fuzzing the open-source software that reads this data and fixing what turns up in the projects themselves.

## Fixes merged upstream

- **[NMEA2000](https://github.com/ttlappalainen/NMEA2000)**, C++ library for NMEA 2000 devices: three memory-safety bugs in Actisense, SeaSmart and device-list input, released in 4.25.1 ([#490](https://github.com/ttlappalainen/NMEA2000/pull/490))
- **[OpenCPN](https://github.com/OpenCPN/OpenCPN)**, chart plotter: bounded multipart AIS accumulation ([#5479](https://github.com/OpenCPN/OpenCPN/pull/5479))
- **[Signal K](https://github.com/SignalK/nmea0183-signalk)**, vessel data server: DSE, GSV and GNS sentence handling ([#399](https://github.com/SignalK/nmea0183-signalk/pull/399), [#400](https://github.com/SignalK/nmea0183-signalk/pull/400), [#401](https://github.com/SignalK/nmea0183-signalk/pull/401))
- **[canboat](https://github.com/canboat/canboat)** and **[canboatjs](https://github.com/canboat/canboatjs)**, NMEA 2000 decoders: input bounds ([#1024](https://github.com/canboat/canboat/pull/1024), [#1025](https://github.com/canboat/canboat/pull/1025), [#522](https://github.com/canboat/canboatjs/pull/522))
- **[pyais](https://github.com/M0r13n/pyais)**, AIS decoder: encoding fix, credited in 3.3.1 ([#231](https://github.com/M0r13n/pyais/pull/231))

## In review

[PX4 GPS drivers](https://github.com/PX4/PX4-GPSDrivers/pulls?q=is%3Apr+author%3Arifatkinali) (5), [ArduPilot](https://github.com/ArduPilot/ardupilot/pulls?q=is%3Apr+author%3Arifatkinali) (2), [OpenCPN](https://github.com/OpenCPN/OpenCPN/pulls?q=is%3Apr+author%3Arifatkinali+is%3Aopen) (3), Signal K ([NMEA 0183](https://github.com/SignalK/nmea0183-signalk/pulls?q=is%3Apr+author%3Arifatkinali+is%3Aopen) 1, [NMEA 2000](https://github.com/SignalK/n2k-signalk/pulls?q=is%3Apr+author%3Arifatkinali) 1), [GeoGate](https://github.com/fulup-bzh/GeoGate/pulls?q=is%3Apr+author%3Arifatkinali) (1)

## How

Fuzzing harnesses (libFuzzer, Atheris, Jazzer.js) under ASan, UBSan and MSan. A finding becomes a pull request only with a regression test that fails on the unpatched code. Disclosure follows each project's security policy. Fixes and tests are written with AI assistance (Claude Code), stated in each pull request.
