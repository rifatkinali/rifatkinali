# Rıfat Kınalı

Maritime OT cybersecurity researcher. I work on the security of ship networks: the navigation data on the bridge (NMEA 0183, NMEA 2000, AIS) and the machinery control network.

Part of that work is fuzzing the open-source software that reads this data and fixing what turns up in the projects themselves.

## Fixes merged upstream

| Project | What was fixed | Pull request | Released in |
|---|---|---|---|
| **[NMEA2000](https://github.com/ttlappalainen/NMEA2000)**, C++ library for NMEA 2000 devices | Three memory-safety bugs in Actisense, SeaSmart and device-list input | [#490](https://github.com/ttlappalainen/NMEA2000/pull/490) | 4.25.1 |
| **[Signal K](https://github.com/SignalK/nmea0183-signalk)**, vessel data server (NMEA 0183 parser) | DSE, GSV, GNS and DSC sentence handling | [#399](https://github.com/SignalK/nmea0183-signalk/pull/399), [#400](https://github.com/SignalK/nmea0183-signalk/pull/400), [#401](https://github.com/SignalK/nmea0183-signalk/pull/401), [#407](https://github.com/SignalK/nmea0183-signalk/pull/407) | 3.22.3 |
| **[canboat](https://github.com/canboat/canboat)**, NMEA 2000 decoder | Input bounds in the PGN analyzer | [#1024](https://github.com/canboat/canboat/pull/1024), [#1025](https://github.com/canboat/canboat/pull/1025) | 9.0.0 |
| **[canboatjs](https://github.com/canboat/canboatjs)**, NMEA 2000 library for Node.js | Malformed N2K text lines and BITLOOKUP reads | [#522](https://github.com/canboat/canboatjs/pull/522) | 4.0.0-beta.3 |
| **[OpenCPN](https://github.com/OpenCPN/OpenCPN)**, chart plotter | Multipart AIS accumulation, DSE lookup and ship name copy | [#5479](https://github.com/OpenCPN/OpenCPN/pull/5479) | not yet released |
| **[GeoGate](https://github.com/fulup-bzh/GeoGate)** (npm `ggencoder`), AIS decoder used by Signal K | Multipart AIS sessions bounded and fragments released | [#71](https://github.com/fulup-bzh/GeoGate/pull/71) | ggencoder 1.0.14 |
| **[pyais](https://github.com/M0r13n/pyais)**, AIS decoder | Encoding of truncated type 6, 8 and 24 messages; the [#227](https://github.com/M0r13n/pyais/issues/227) report is credited in the changelog | [#231](https://github.com/M0r13n/pyais/pull/231) | 3.3.1 |

## In review

[PX4 GPS drivers](https://github.com/PX4/PX4-GPSDrivers/pulls?q=is%3Apr+is%3Aopen+author%3Arifatkinali) (5), [ArduPilot](https://github.com/ArduPilot/ardupilot/pulls?q=is%3Apr+is%3Aopen+author%3Arifatkinali) (2), [OpenCPN](https://github.com/OpenCPN/OpenCPN/pulls?q=is%3Apr+is%3Aopen+author%3Arifatkinali) (3), [Signal K NMEA 2000](https://github.com/SignalK/n2k-signalk/pulls?q=is%3Apr+is%3Aopen+author%3Arifatkinali) (1)

## How

Fuzzing harnesses (libFuzzer, Atheris, Jazzer.js) under ASan, UBSan and MSan. A finding becomes a pull request only with a regression test that fails on the unpatched code. Disclosure follows each project's security policy. Fixes and tests are written with AI assistance (Claude Code), stated in each pull request.
