# Security fixes in open-source marine software

Fuzzing the parsers that read a vessel's navigation data (GNSS, AIS, NMEA 0183, NMEA 2000) and fixing what it finds upstream. Every fix comes with a regression test that fails on the unpatched code. Disclosure follows each project's security policy.

Status as of 2 December 2026.

## Merged

| Project | On board | Pull request | Fix | Merged |
|---|---|---|---|---|
| [NMEA2000](https://github.com/ttlappalainen/NMEA2000) | C++ library for NMEA 2000 devices | [#490](https://github.com/ttlappalainen/NMEA2000/pull/490) | Three memory-safety bugs in Actisense, SeaSmart and device-list input; released in 4.25.1. CVE requests under review at MITRE. | 19 Oct 2026 |
| [OpenCPN](https://github.com/OpenCPN/OpenCPN) | Chart plotter | [#5479](https://github.com/OpenCPN/OpenCPN/pull/5479) | Bound multipart AIVDO accumulation and zero-fill the AIS bitstring | 11 Oct 2026 |
| [Signal K nmea0183-signalk](https://github.com/SignalK/nmea0183-signalk) | Vessel data server | [#399](https://github.com/SignalK/nmea0183-signalk/pull/399) | Ignore a DSE whose address is not an MMSI | 1 Dec 2026 |
| | | [#400](https://github.com/SignalK/nmea0183-signalk/pull/400) | Ignore a GSV group announcing more than nine sentences | 1 Dec 2026 |
| | | [#401](https://github.com/SignalK/nmea0183-signalk/pull/401) | Look up the GNS navigational status as an own key only | 1 Dec 2026 |
| [canboat](https://github.com/canboat/canboat) | NMEA 2000 decoder | [#1024](https://github.com/canboat/canboat/pull/1024) | Reject PLAIN lines with fewer data bytes than declared | 10 Oct 2026 |
| | | [#1025](https://github.com/canboat/canboat/pull/1025) | Bound extractNumber() to 64 bits and define its outputs on every path | 10 Oct 2026 |
| [canboatjs](https://github.com/canboat/canboatjs) | NMEA 2000 decoder (JavaScript) | [#522](https://github.com/canboat/canboatjs/pull/522) | Reject malformed N2K text lines, read a BITLOOKUP within the data | 18 Oct 2026 |
| [pyais](https://github.com/M0r13n/pyais) | AIS decoder (Python) | [#231](https://github.com/M0r13n/pyais/pull/231) | Treat None dispatch fields as defaults in encode_dict; credited in 3.3.1 | 11 Oct 2026 |

## In review

| Project | On board | Pull request | Fix |
|---|---|---|---|
| [PX4 GPS drivers](https://github.com/PX4/PX4-GPSDrivers) | GNSS drivers of the PX4 autopilot | [#261](https://github.com/PX4/PX4-GPSDrivers/pull/261) | SBF: keep room for the timeout when reading command replies |
| | | [#262](https://github.com/PX4/PX4-GPSDrivers/pull/262) | Ashtech: only act on the survey-in result the driver started |
| | | [#263](https://github.com/PX4/PX4-GPSDrivers/pull/263) | Emlid: return on a read error |
| | | [#264](https://github.com/PX4/PX4-GPSDrivers/pull/264) | Ashtech: end sentences at the checksum |
| | | [#265](https://github.com/PX4/PX4-GPSDrivers/pull/265) | SBF: handle only the PVT fields a block carries |
| [ArduPilot](https://github.com/ArduPilot/ardupilot) | Autopilot | [#34802](https://github.com/ArduPilot/ardupilot/pull/34802) | NMEA: range-check numeric fields, reject non-finite KSXT/AGRICA values |
| | | [#35427](https://github.com/ArduPilot/ardupilot/pull/35427) | u-blox: bound the CFG-GNSS block count and RXM-RAW/RAWX counts |
| [OpenCPN](https://github.com/OpenCPN/OpenCPN) | Chart plotter | [#5579](https://github.com/OpenCPN/OpenCPN/pull/5579) | Dashboard: bound the satellite count in GSV |
| | | [#5580](https://github.com/OpenCPN/OpenCPN/pull/5580) | Check the JSON types of Signal K input before using them |
| | | [#5581](https://github.com/OpenCPN/OpenCPN/pull/5581) | NMEA 2000 network driver: check frame lengths before reading header fields |
| [Signal K nmea0183-signalk](https://github.com/SignalK/nmea0183-signalk) | Vessel data server | [#407](https://github.com/SignalK/nmea0183-signalk/pull/407) | DSC: remember the positions of the most recent stations only |
| [Signal K n2k-signalk](https://github.com/SignalK/n2k-signalk) | Vessel data server | [#463](https://github.com/SignalK/n2k-signalk/pull/463) | Keep the texts of the alerts heard most recently only |
| [GeoGate](https://github.com/fulup-bzh/GeoGate) | AIS decoder | [#71](https://github.com/fulup-bzh/GeoGate/pull/71) | Bound the multipart AIS session and release fragments |

## Method

libFuzzer (C/C++), Atheris (Python) and Jazzer.js (TypeScript) harnesses under AddressSanitizer, UndefinedBehaviorSanitizer and MemorySanitizer. A finding becomes a pull request only after a regression test reproduces it on the unpatched tree and passes with the fix. Fixes and tests are written with AI assistance (Claude Code), stated in each pull request.
