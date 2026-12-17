<div align="center">

<img src="assets/banner.svg" alt="Awesome Defense Targeting & Decision Support Banner" width="100%" />

<br />

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <img src="https://img.shields.io/badge/Focus-C4ISR%20%26%20Targeting-00b4d8?style=flat-square" alt="Focus: C4ISR & Targeting" /> <img src="https://img.shields.io/badge/Updated-December%202026-10b981?style=flat-square" alt="Updated December 2026" /> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

# 🎯 Awesome Defense Targeting & Decision Support

**Curated List of Defense AI, C4ISR, Sensor-to-Shooter & Decision Support Platforms (SaaS & Open-Source)**

*Focused on Sensor-to-Shooter Workflows, Multi-Sensor Fusion (EO/IR, SAR, RF, OSINT), Geospatial Target Detection, Weapon-Target Assignment (WTA), Ballistic/Trajectory Modeling & Human-in-the-Loop Governance.*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial defense platforms** and **open-source GitHub projects** for **Defense Targeting & Decision Support**. These tools streamline sensor-to-shooter kill chains, fuse multi-domain intelligence feeds, automate geospatial object detection and multi-object tracking (MOT), optimize combinatorial resource-to-task pairing, model 3D terrain viewsheds and trajectories, and enforce auditable human-in-the-loop (HITL) Rules of Engagement (ROE) across defense and national security operations.

**Ideal for:** Defense software engineers, C4ISR architects, operations research analysts, geospatial ML researchers, and autonomous systems developers.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **C4ISR and defense targeting decision-support market** is estimated at **$141.5B–$151.4B in 2026** (up from ~$133.4B–$143.5B in 2025), driven by multi-billion-dollar modernization programs such as JADC2 and AI-enabled kill-chain automation. The sector exhibits a **hybrid market structure**: it is **highly concentrated** at the Tier-1 hardware and prime contractor level (dominated by RTX, Lockheed Martin, and Northrop Grumman), while the **AI software and tactical decision-support layer is moderately fragmented and rapidly contested** by venture-backed defense-tech disruptors (such as Palantir, Anduril, and Shield AI).

---

## 🏢 SaaS / Hosted Platforms

*Sorted by Company Size (Market Cap / Valuation / Annual Revenue, descending).*

| Platform | Company Size (Valuation / Revenue) | Description | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Defense Solutions (AIP / Foundry)](https://palantir.com)** | **~$415B–$420B Market Cap** (~$8.15B–$8.53B 2026E Rev) | AI-powered defense decision-support platform that fuses multi-source intelligence, identifies high-priority tracks, evaluates optimal asset-to-target pairings, and enforces human-in-the-loop approval workflows. | Enterprise contracts typically start at **$100,000+ / year** (up to multi-million-dollar DoD awards) | **Free Forever AIP Developer Tier ($0):** capped at ~5 collaborators and restricted Ontology object types for prototyping; **AIP Bootcamps** for short-term enterprise pilots |
| **[Raytheon (RTX) Multi-Domain Command & Control](https://rtx.com)** | **~$95.99B TTM Revenue** ($88.60B 2025 Rev) | Enterprise defense battle management, sensor fusion, and precision engagement decision-support systems supporting joint and coalition operations. | Multi-award IDIQ & GSA MAS vehicles (e.g., **$900M** Army Modernization Priorities IDIQ; **$8B** ceiling NC3 terminals) | **No free tier or trial:** procured exclusively through federal contracting vehicles (IDIQ / GSA MAS) |
| **[Lockheed Martin C4ISR & JADO](https://lockheedmartin.com)** | **~$79.12B TTM Revenue** ($75.05B 2025 Rev) | Integrated battle management, autonomous mission systems, and AI-assisted sensor-to-shooter decision aids across air, land, sea, space, and cyber domains. | **$66M – $72M** per hull (USCG NSC C4ISR); **$130M – $240M+** for Aegis/C2BMC modeling & combat systems engineering | **No free tier or trial:** procured via CPFF/CPIF/FFP/IDIQ government defense contracts |
| **[Anduril Lattice OS](https://anduril.com)** | **$61B Valuation** (~$4.3B 2026E Rev) | Autonomous command-and-control software platform integrating radar, electro-optical/infrared (EO/IR), and RF sensors to detect, classify, track, and cue unmanned systems in real time. | Government contract vehicles (e.g., **$87M** counter-UAS C2 task order under a 10-year **$20B** U.S. Army vehicle) | **Free Lattice SDK Sandboxes ($0):** provided free to approved developers with unlimited API calls and simulated data (no public self-serve OS trial) |
| **[Northrop Grumman IBCS & Battle Management](https://northropgrumman.com)** | **~$43.59B TTM Revenue** ($41.95B 2025 Rev) | Integrated air and missile defense battle command architecture fusing disparate radar and sensor feeds into a unified fire-control network for optimal interceptor pairing. | Major DoD production contracts (e.g., **$21M** mobile prototype, **$481M** 5-year software extension, **$1.4B** LRIP/FRP) | **No free tier or trial:** procured exclusively via U.S. Army and allied Foreign Military Sales (FMS) contracts |
| **[Scale AI Defense (Donovan)](https://scale.com)** | **$29B+ Valuation** (~$1B+ 2026E Rev) | AI data and decision-support platform providing defense operators with curated satellite/sensor training datasets, model evaluation, and LLM-powered operational planning tools. | Mid-market enterprise contracts average **~$93,000 / year**; AWS Marketplace *Scale Donovan* (up to 250 users) listed at **$1,000,000 / month** ceiling | **Self-serve free tier retired** (historically 1,000 labeling units / 10,000 images); now requires direct sales engagement |
| **[Helsing](https://helsing.ai)** | **$18B Valuation** (~$502M ARR) | European defense AI platform specializing in real-time multi-sensor fusion, electronic warfare signal processing, and software-defined reconnaissance and decision support. | **£10,000 – £250,000+** for Evaluation Licences (EL) on public sector frameworks; Configuration/Product Licences scale to multi-million-euro contracts | **No free tier:** paid **Evaluation Licences (EL)** with a minimum **2-week** term for proof-of-concept testing |
| **[Shield AI (Hivemind)](https://shield.ai)** | **$12.7B Valuation** (~$540M 2026E Rev) | Autonomous edge AI pilot enabling unmanned aircraft to dynamically perceive, identify, and coordinate tactical objectives in GPS- and communications-denied environments. | Program-based OEM/DoD licensing (no public self-serve rate card; custom defense acquisition) | **Hivemind Catalyst Trial Program:** structured **3-month** evaluation with embedded Shield AI engineers and simulation environments (no self-serve download) |
| **[Rebellion Defense](https://rebelliondefense.com)** | **~$1B Valuation** (~$51.8M Est. Rev) | Defense technology provider building AI-driven mission autonomy, cyber readiness, and tactical decision-support software for national security and allied forces. | Federal/DoD procurement & SBIR contracts (e.g., U.S. Navy *Iris* / U.S. Army *Nova* awards; no public rate card) | **No self-serve free trial:** formal product demonstrations and briefings available only to authorized government/defense entities |
| **[Primer AI](https://primer.ai)** | **~$500M+ Est. Valuation** (~$14.5M Est. Rev) | AI-native intelligence analysis platform leveraging NLP and foundation models to extract entities, geolocate events, and synthesize unstructured intelligence for rapid operational decision-making. | Enterprise/DoD deployment contracts via direct sales (no public self-serve tier for `primer.ai` defense) | **No self-serve free trial:** gated behind formal product demos and scoped government/enterprise evaluations |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[Ultralytics YOLO / YOLOv8-OBB](https://github.com/ultralytics/ultralytics)** [![GitHub_Stars](https://img.shields.io/github/stars/ultralytics/ultralytics?style=social&color=white)](https://github.com/ultralytics/ultralytics/stargazers)  
  High-speed open-source real-time object detection framework supporting Oriented Bounding Boxes (OBB) widely used for detecting vehicles, vessels, and aircraft in overhead EO/IR imagery.

- **[Supervision (Roboflow)](https://github.com/roboflow/supervision)** [![GitHub_Stars](https://img.shields.io/github/stars/roboflow/supervision?style=social&color=white)](https://github.com/roboflow/supervision/stargazers)  
  Reusable open-source computer vision utilities for polygon geofence zone intrusion detection, object tracking overlays, and real-time sensor stream annotation.

- **[ArduPilot](https://github.com/ArduPilot/ardupilot)** [![GitHub_Stars](https://img.shields.io/github/stars/ArduPilot/ardupilot?style=social&color=white)](https://github.com/ArduPilot/ardupilot/stargazers)  
  Battle-tested open-source autonomous vehicle autopilot suite supporting mission planning, waypoint routing, and multi-domain unmanned systems (air, ground, sea).

- **[CesiumJS](https://github.com/CesiumGS/cesium)** [![GitHub_Stars](https://img.shields.io/github/stars/CesiumGS/cesium?style=social&color=white)](https://github.com/CesiumGS/cesium/stargazers)  
  Flagship open-source 3D geospatial globe and map engine used to visualize 3D terrain line-of-sight, sensor coverage domes, orbital mechanics, and real-time track trajectories.

- **[SciPy (`scipy.optimize`)](https://github.com/scipy/scipy)** [![GitHub_Stars](https://img.shields.io/github/stars/scipy/scipy?style=social&color=white)](https://github.com/scipy/scipy/stargazers)  
  Foundational open-source scientific computing library implementing linear sum assignment (Hungarian algorithm), trajectory integration, and numerical optimization for tracking and pairing.

- **[QGIS](https://github.com/qgis/QGIS)** [![GitHub_Stars](https://img.shields.io/github/stars/qgis/QGIS?style=social&color=white)](https://github.com/qgis/QGIS/stargazers)  
  Leading open-source Geographic Information System (GIS) for Digital Elevation Model (DEM) viewshed analysis, intervisibility calculation, and tactical geospatial intelligence.

- **[deck.gl](https://github.com/visgl/deck.gl)** [![GitHub_Stars](https://img.shields.io/github/stars/visgl/deck.gl?style=social&color=white)](https://github.com/visgl/deck.gl/stargazers)  
  GPU-powered WebGL2 geospatial data visualization framework for rendering massive real-time track streams, heatmaps, and multi-sensor coverage layers.

- **[OR-Tools (Google Operations Research)](https://github.com/google/or-tools)** [![GitHub_Stars](https://img.shields.io/github/stars/google/or-tools?style=social&color=white)](https://github.com/google/or-tools/stargazers)  
  Industry-leading open-source combinatorial optimization suite for solving complex Weapon-Target Assignment (WTA), vehicle routing, asset allocation, and multi-constraint scheduling problems.

- **[PX4 Autopilot](https://github.com/PX4/PX4-Autopilot)** [![GitHub_Stars](https://img.shields.io/github/stars/PX4/PX4-Autopilot?style=social&color=white)](https://github.com/PX4/PX4-Autopilot/stargazers)  
  Open-source flight control software for drones and unmanned vehicles with MAVLink/ROS2 integration for autonomous mission execution and swarm coordination.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF declarative policy-as-code engine used to enforce Rules of Engagement (ROE) constraints, no-strike zone geofences, and human-in-the-loop authorization guardrails.

- **[ByteTrack](https://github.com/FoundationVision/ByteTrack)** [![GitHub_Stars](https://img.shields.io/github/stars/FoundationVision/ByteTrack?style=social&color=white)](https://github.com/FoundationVision/ByteTrack/stargazers)  
  High-performance open-source multi-object tracking (MOT) algorithm associating both high- and low-confidence detections to maintain continuous track IDs across video frames.

- **[GNU Radio](https://github.com/gnuradio/gnuradio)** [![GitHub_Stars](https://img.shields.io/github/stars/gnuradio/gnuradio?style=social&color=white)](https://github.com/gnuradio/gnuradio/stargazers)  
  Industry-standard open-source software-defined radio (SDR) framework for RF spectrum monitoring, direction finding, signal classification, and electronic support measures (ESM).

- **[Drools (Apache KIE)](https://github.com/apache/incubator-kie-drools)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/incubator-kie-drools?style=social&color=white)](https://github.com/apache/incubator-kie-drools/stargazers)  
  Enterprise open-source Business Rules Management System (BRMS) and DMN decision engine for codifying deterministic doctrinal rules and multi-criteria decision trees.

- **[GDAL (Geospatial Data Abstraction Library)](https://github.com/OSGeo/gdal)** [![GitHub_Stars](https://img.shields.io/github/stars/OSGeo/gdal?style=social&color=white)](https://github.com/OSGeo/gdal/stargazers)  
  Essential open-source translator library for raster and vector geospatial data formats, powering satellite imagery ingestion, orthorectification, and terrain elevation pipelines.

- **[SAHI (Slicing Aided Hyper Inference)](https://github.com/obss/sahi)** [![GitHub_Stars](https://img.shields.io/github/stars/obss/sahi?style=social&color=white)](https://github.com/obss/sahi/stargazers)  
  Lightweight open-source vision library for performing sliced inference and fine-tuning to detect small, distant objects in high-resolution satellite and drone imagery.

- **[GeoPandas](https://github.com/geopandas/geopandas)** [![GitHub_Stars](https://img.shields.io/github/stars/geopandas/geopandas?style=social&color=white)](https://github.com/geopandas/geopandas/stargazers)  
  Open-source Python library extending pandas to enable spatial operations, geofence intersections, and tactical geospatial data analysis.

- **[TorchGeo (Microsoft)](https://github.com/microsoft/torchgeo)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/torchgeo?style=social&color=white)](https://github.com/microsoft/torchgeo/stargazers)  
  Open-source PyTorch domain library providing geospatial datasets, samplers, and pre-trained models for automated object detection and classification in satellite and aerial imagery.

- **[FilterPy](https://github.com/rlabbe/filterpy)** [![GitHub_Stars](https://img.shields.io/github/stars/rlabbe/filterpy?style=social&color=white)](https://github.com/rlabbe/filterpy/stargazers)  
  Open-source Python library implementing Extended Kalman Filters (EKF), Unscented Kalman Filters (UKF), and particle filters for noisy radar, EO/IR, and telemetry target tracking.

- **[Pyomo](https://github.com/Pyomo/pyomo)** [![GitHub_Stars](https://img.shields.io/github/stars/Pyomo/pyomo?style=social&color=white)](https://github.com/Pyomo/pyomo/stargazers)  
  Open-source Python optimization modeling language supporting linear, mixed-integer, and nonlinear programming for operations research, logistics, and optimal asset assignment.

- **[JSBSim](https://github.com/JSBSim-Team/jsbsim)** [![GitHub_Stars](https://img.shields.io/github/stars/JSBSim-Team/jsbsim?style=social&color=white)](https://github.com/JSBSim-Team/jsbsim/stargazers)  
  Open-source 6-DoF flight dynamics and trajectory simulation engine used to model aerodynamic performance and range envelopes.

- **[PostGIS](https://github.com/postgis/postgis)** [![GitHub_Stars](https://img.shields.io/github/stars/postgis/postgis?style=social&color=white)](https://github.com/postgis/postgis/stargazers)  
  Spatial database extender for PostgreSQL supporting 3D distance queries, polygon no-strike zone intersections, and real-time track indexing.

- **[MMRotate (OpenMMLab)](https://github.com/open-mmlab/mmrotate)** [![GitHub_Stars](https://img.shields.io/github/stars/open-mmlab/mmrotate?style=social&color=white)](https://github.com/open-mmlab/mmrotate/stargazers)  
  Open-source oriented object detection toolbox built on PyTorch tailored specifically for arbitrary-oriented targets in aerial and satellite remote sensing imagery.

- **[Timefold Solver (formerly OptaPlanner)](https://github.com/TimefoldAI/timefold-solver)** [![GitHub_Stars](https://img.shields.io/github/stars/TimefoldAI/timefold-solver?style=social&color=white)](https://github.com/TimefoldAI/timefold-solver/stargazers)  
  Open-source constraint satisfaction and planning engine in Java/Python for optimizing multi-asset task pairing, sortie scheduling, and resource allocation under strict operational rules.

- **[GRASS GIS](https://github.com/OSGeo/grass)** [![GitHub_Stars](https://img.shields.io/github/stars/OSGeo/grass?style=social&color=white)](https://github.com/OSGeo/grass/stargazers)  
  Powerful open-source geospatial analysis engine offering high-precision 3D viewshed modeling (`r.viewshed`), line-of-sight profiling, and terrain cost-surface computation.

- **[FreeTAKServer (ATAK Ecosystem)](https://github.com/FreeTAKTeam/FreeTakServer)** [![GitHub_Stars](https://img.shields.io/github/stars/FreeTAKTeam/FreeTakServer?style=social&color=white)](https://github.com/FreeTAKTeam/FreeTakServer/stargazers)  
  Open-source tactical situational awareness server supporting Cursor-on-Target (CoT) track sharing, geofencing, and blue-force deconfliction.

- **[milsymbol](https://github.com/spatialillusions/milsymbol)** [![GitHub_Stars](https://img.shields.io/github/stars/spatialillusions/milsymbol?style=social&color=white)](https://github.com/spatialillusions/milsymbol/stargazers)  
  Pure JavaScript open-source library for rendering standardized NATO APP-6 and US MIL-STD-2525 military unit, sensor, and track symbology on decision-support maps.

- **[Stone Soup (Dstl)](https://github.com/dstl/Stone-Soup)** [![GitHub_Stars](https://img.shields.io/github/stars/dstl/Stone-Soup?style=social&color=white)](https://github.com/dstl/Stone-Soup/stargazers)  
  Open-source Python framework developed by the UK Defence Science and Technology Laboratory (Dstl) for multi-target tracking, Kalman filtering, sensor fusion, and state estimation.

- **[Orekit](https://github.com/CS-SI/Orekit)** [![GitHub_Stars](https://img.shields.io/github/stars/CS-SI/Orekit?style=social&color=white)](https://github.com/CS-SI/Orekit/stargazers)  
  Low-level open-source space dynamics library in Java for satellite orbit propagation, pass prediction, and space situational awareness (SSA).

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to add new open-source tools, update pricing/valuation figures, or fix broken links. Keep descriptions factual and link to official sites or repositories.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Defense-Targeting-Decision-Support&typeddate&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Defense-Targeting-Decision-Support&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Defense Targeting & Decision Support**! 🙏

If you find this curated resource useful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your network and colleagues
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

This repository is a curated index of publicly available commercial platforms and open-source software for research, engineering, and educational purposes. Pricing, valuation, and contract figures are compiled from public disclosures and market estimates and are subject to change.
