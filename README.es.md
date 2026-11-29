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

[English](README.md)

Investigación controlada del rendimiento HTTP con un panel táctico en tiempo real y telemetría de una máquina virtual aislada.

> **AISLAMIENTO PRIMERO:** Esta documentación se limita a un servicio local de pruebas dentro de una máquina virtual autorizada. No incluye objetivos externos, tráfico de producción ni interrupciones de disponibilidad.

## Resumen del proyecto

| Campo | Detalles |
|:---|:---|
| Investigación | Rendimiento HTTP y observabilidad defensiva |
| Entorno | BlackArch Linux / VirtualBox |
| Visualización | Panel Rich, telemetría de CPU y RAM |
| Versión de laboratorio | V4 (mediciones reportadas por el operador) |
| Publicación | Documentación y datos; revisión del código ejecutable pendiente |

## Módulos técnicos

| **MÓDULO** | **REFERENCIA** | **PROPÓSITO** |
|:---|:---|:---|
| **01 / Arquitectura** | [Arquitectura](docs/ARCHITECTURE.md) | Planificación y telemetría |
| **02 / Entorno** | [Configuración](docs/LAB_SETUP.md) | Aislamiento autorizado |
| **03 / Controles** | [Controles](docs/LAB_CONTROLS.md) | Flujo operativo |
| **04 / Evidencia** | [Mediciones](docs/BENCHMARKS.md) | Resultados y límites |

## Resultados del laboratorio (reportados por el operador)

| Versión | Objetivo (req/s) | Real (req/s) | P95 (ms) | Fallos | Intervalos omitidos |
|:---|---:|---:|---:|---:|---:|
| V2 | 50 | 36.1 | 10.1 | 0 | Sin datos |
| V3 | 50 | 49.1 | 8.2 | 0 | 26 |
| V3 | 100 | 67.1 | 10.9 | 0 | 979 |
| V4 | 100 | 98.8 | 10.7 | 0 | 25 |

V4 completó **2,975 de 3,000 intervalos previstos** sin fallos y redujo los intervalos omitidos un 97.4 % frente a V3 con el mismo objetivo. Esto no demuestra la capacidad máxima del servidor ni una denegación de servicio. [Datos CSV](examples/benchmark-results.csv).

## Seguridad y estado de publicación

La distribución del código está pendiente de validar las restricciones de transporte y la identidad del proceso administrado. Las mediciones corresponden a la versión original del laboratorio. Consulta [Seguridad](SECURITY.md) y [Cambios](CHANGELOG.md).

**BLACKARCH OPS | Observar. Medir. Validar. Preservar.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [Slow HTTP Defense](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Slow-HTTP-Defense) · [VM Hardening Guide](https://github.com/Sylviomanuel-netizen/BlackArch-VM-Hardening-Guide) · [English version](README.md)
