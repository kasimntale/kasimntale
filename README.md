# Ntale Kasim

**Software development · Data engineering · Open-source software**

Computer Science student based in Uganda, building practical applications and reliable data tools. Creator and lead maintainer of **[UGData](https://github.com/kasimntale/UGData)**, an open-source Python library for Ugandan statistics and historical geographic data.

[Portfolio source](https://github.com/kasimntale/portfolio) · [All repositories](https://github.com/kasimntale?tab=repositories) · [UGData documentation](https://kasimntale.github.io/UGData/)

## Selected repositories

| Project | Description | Technologies |
| --- | --- | --- |
| **[UGData](https://github.com/kasimntale/UGData)** · [PyPI](https://pypi.org/project/ugdata/) · [Docs](https://kasimntale.github.io/UGData/) | Published Python library with 29 reviewed datasets, versioned snapshots, offline recovery, statistical validation and optional GIS support. | Python, pandas, GeoPandas, GitHub Actions |
| **[MirrorLoad](https://github.com/kasimntale/MirrorLoad)** | Experimental desktop testing tool for authorized HTTP and browser workloads, with isolated sessions, resource controls and local reporting. | Tauri, React, Go, Playwright, SQLite |
| **[Simunel Africa](https://github.com/kasimntale/simunel-africa)** | Business website for a logistics and international trade company, with quotation and enquiry workflows, search optimization and prerendering. | React, TypeScript, Vite, Tailwind CSS |
| **[KCM Trading Journal](https://github.com/kasimntale/Trade-Journal)** | Local-first trading journal with trade logging, performance calendars, equity charts and browser-based persistence. | Next.js, TypeScript, Dexie, Recharts |
| **[East Africa Mobile Money Adoption](https://github.com/kasimntale/east-africa-mobile-money)** | Reproducible analysis of World Bank Global Findex survey data across Uganda, Kenya, Tanzania and Rwanda. | Python, pandas, data visualization |

## Featured open-source release

### UGData v0.1.0

[![PyPI](https://img.shields.io/pypi/v/ugdata?label=PyPI&style=flat-square)](https://pypi.org/project/ugdata/)
[![CI](https://github.com/kasimntale/UGData/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kasimntale/UGData/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](https://github.com/kasimntale/UGData/blob/main/LICENSE)

- 29 reviewed datasets covering demographics, economics, health, education, infrastructure, agriculture, technology and historical geography.
- 14,352 statistical source rows, with source nulls and provenance preserved.
- Cross-platform CI covering Windows, Ubuntu and native Apple Silicon macOS on Python 3.10–3.15.
- Reproducible package builds, verified historical WDI snapshots and protected package publishing.

```bash
pip install ugdata
```

```python
import ugdata as ug

population = ug.load("population.national", start_year=2000)
print(population.tail())
```

[Dataset catalog](https://kasimntale.github.io/UGData/catalog.html) · [Release notes](https://github.com/kasimntale/UGData/releases/tag/v0.1.0)

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Languages | Python, JavaScript, TypeScript |
| Web development | React, Next.js, Vite, Node.js, Tailwind CSS |
| Data and analytics | pandas, NumPy, GeoPandas, Jupyter, Matplotlib |
| Storage and persistence | SQLite, IndexedDB, Dexie, Supabase |
| Engineering and delivery | Git, GitHub Actions, pytest, Ruff, PyPI |
| Currently learning | Flutter, machine learning, distributed systems |

## About my work

I focus on software that is usable, maintainable and reliable under real-world constraints, including limited connectivity and modest hardware. My interests span offline-first applications, data pipelines, developer tooling and applied AI.

My background in data annotation and quality review informs my approach to validation, consistency and reproducibility. Alongside my Computer Science studies, I continue to develop practical software engineering and data science skills through independent projects.

## Collaboration

Open to software development opportunities, open-source collaboration and practical data engineering projects in Uganda and internationally.

Explore my repositories, raise an issue or suggest an improvement.

[Browse all repositories](https://github.com/kasimntale?tab=repositories)
