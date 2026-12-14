### Hi, I'm Tomy - resource geologist who turns geology data into defensible resources, and builds the tools to do it

I work across the whole chain from the drill rig to the resource statement: exploration drillhole databases,
assay QA/QC, geological modelling and Mineral Resource estimation reported under JORC 2012. Alongside that I write
open-source Python that makes this work transparent, tested and able to run offline on an ordinary Windows PC.

**Experience:** 3+ years resource geology · 3 years drillhole database management and QA/QC · 2+ years exploration ·
precious metal, base metal and nickel laterite projects in Southeast Asia and the Middle East

---

#### How I can help

| Area | What I do |
|---|---|
| **Drillhole databases** | Design, clean-up and validation of SQL Server drillhole databases; import templates, survey and assay checks, audit trails |
| **Assay QA/QC** | CRM, blank and duplicate programmes, control charts, batch accept/reject decisions, re-assay tracking |
| **Resource estimation** | Domaining, compositing, top-cut, variography, ordinary and indicator kriging, block-model validation, classification, JORC 2012 reporting support |
| **Mine geology** | Grade control, ore/waste digmaps, survey depletion, stockpiles, F1/F2/F3 reconciliation |
| **Automation** | Python, R and SQL that replaces manual spreadsheet work: reports, dashboards, 3D viewers |

---

#### Open-source projects

**From the drillhole to the haul road** - each tool picks up where the previous one stops:

```mermaid
flowchart LR
    A["<b>geotoolkit</b><br/>exploration data<br/>validation · QA/QC · geochemistry"] --> B["<b>minegeo</b><br/>mine geology<br/>kriging · grade control · reconciliation"]
    B --> C["<b>geomineplan</b><br/>mine design<br/>pit optimiser · pits · stopes · tunnels"]
    C --> D["<b>geooperate</b><br/>operations<br/>haulage simulation · fleet · P10/P50/P90"]
```

| Project | What it does | Status |
|---|---|---|
| [**minegeo**](https://github.com/herawantomy/minegeo) | Daily mine geology in plain Python: drillhole QA/QC, desurvey, compositing, variograms and kriging, ore/waste digmaps, survey depletion, stockpiles and F1/F2/F3 reconciliation, with an offline browser app. Checked against 21 independent validation cases. | ![release](https://img.shields.io/github/v/release/herawantomy/minegeo?label=release) |
| [**geomineplan**](https://github.com/herawantomy/geomineplan) | Interactive open-pit and underground design in 3D: drag a pit wall, a stope or a decline and see tonnes, EBITDA and red/yellow/green safety checks update. Exact pit optimiser (minimum cut, the same problem as Lerchs-Grossmann). | ![release](https://img.shields.io/github/v/release/herawantomy/geomineplan?label=release) |
| [**geotoolkit**](https://github.com/herawantomy/geotoolkit) | Exploration and resource geology: drillhole database validation, CRM / blank / duplicate QA/QC with control charts, geochemistry, structural geology, resource-estimation checks and a 3D drillhole viewer. [Documentation](https://herawantomy.github.io/geotoolkit/) | ![release](https://img.shields.io/github/v/release/herawantomy/geotoolkit?label=release) |
| [**geooperate**](https://github.com/herawantomy/geooperate) | Haulage simulation for open-pit and underground mines: trucks, diggers and LHDs on a 3D road or tunnel network, for one shift or a whole mining plan, with P10/P50/P90 results and an offline 3D replay in the browser. | ![release](https://img.shields.io/github/v/release/herawantomy/geooperate?label=release) |

**Principles in every repo:** read-only on source data, results traceable back to the input, tests and CI on
Windows and Linux, MIT licence. Results support - never replace - the judgement of the Competent Person.

---

#### Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-589632?logo=qgis&logoColor=white)
![ArcGIS](https://img.shields.io/badge/ArcGIS-2C7AC3?logo=arcgis&logoColor=white)

Geology: VMS and polymetallic (Cu-Zn-Au-Ag), skarn, epithermal and vein-hosted gold, nickel laterite ·
**Education:** MSc Earth Resource Science (mineralogy and geochemistry of a Cu-Au volcanogenic massive sulfide
deposit) · BEng Geological Engineering

---

#### Let's talk

Interested in drillhole data, QA/QC, resource estimation or any of the tools above? Message me on LinkedIn or open
an issue in one of the repos.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tomy%20Herawan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tomyhidayatherawan/)
