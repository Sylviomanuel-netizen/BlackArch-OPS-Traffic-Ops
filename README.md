![BLACKARCH OPS | Traffic Ops](<BlackArch Traffic Ops Cyberpunk Banner.png>)
<h1 align="center">BlackArch OPS | Traffic Ops</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <a href="https://blackarch.org/"><img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-101015?style=for-the-badge&amp;logo=python&amp;logoColor=E82127"></a>
  <img alt="VirtualBox" src="https://img.shields.io/badge/VirtualBox-101015?style=for-the-badge&amp;logo=virtualbox&amp;logoColor=E82127">
  <img alt="Local Lab" src="https://img.shields.io/badge/Local_Lab-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNOSAzaDZtLTUgMHY3TDQgMTlhMSAxIDAgMCAwIDEgMmgxNGExIDEgMCAwIDAgMS0ybC02LTlWM003IDE1aDEwIi8%2BPC9zdmc%2B">
</p>

[Español](README.es.md)

Controlled HTTP performance research with a real-time tactical dashboard and VM telemetry in an isolated laboratory.

> **ISOLATION FIRST:** This documentation concerns a dedicated local fixture in an authorized guest VM. No external targets, production traffic or availability disruption.

## Project at a glance

| Field | Details |
|:---|:---|
| Research focus | HTTP performance and defensive observability |
| Environment | BlackArch Linux guest VM / VirtualBox |
| Visualization | Rich terminal dashboard, CPU/RAM telemetry |
| Laboratory version | V4 (operator-validated benchmark) |
| Publication status | Documentation and benchmark data; executable source review pending |

## Technical modules

| **MODULE** | **REFERENCE** | **PURPOSE** |
|:---|:---|:---|
| **01 / Architecture** | [Architecture](docs/ARCHITECTURE.md) | Scheduling and telemetry boundaries |
| **02 / Environment** | [Lab setup](docs/LAB_SETUP.md) | Authorized guest isolation |
| **03 / Controls** | [Lab controls](docs/LAB_CONTROLS.md) | Operator workflow |
| **04 / Evidence** | [Benchmarks](docs/BENCHMARKS.md) | Results and measurement limitations |

## Verified laboratory results (operator reported)

| Version | Target (req/s) | Actual (req/s) | P95 (ms) | Failed | Skipped |
|:---|---:|---:|---:|---:|---:|
| V2 | 50 | 36.1 | 10.1 | 0 | Not reported |
| V3 | 50 | 49.1 | 8.2 | 0 | 26 |
| V3 | 100 | 67.1 | 10.9 | 0 | 979 |
| V4 | 100 | 98.8 | 10.7 | 0 | 25 |

V4 completed **2,975 of 3,000 nominal slots** with zero failed requests and a 97.4% reduction in skipped slots versus V3 at the same target. These observations do not establish server capacity or a denial-of-service outcome. See [CSV results](examples/benchmark-results.csv).

## Security and release status

Source distribution is pending verification of transport restrictions and managed process identity. The results refer to the original tested laboratory build. See [Security](SECURITY.md) and [Changelog](CHANGELOG.md).

**BLACKARCH OPS | Observe. Measure. Validate. Preserve.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [Slow HTTP Defense](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Slow-HTTP-Defense) · [VM Hardening Guide](https://github.com/Sylviomanuel-netizen/BlackArch-VM-Hardening-Guide) · [Versión en español](README.es.md)
