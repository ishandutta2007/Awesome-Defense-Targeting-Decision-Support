# Awesome-Defense-Targeting-Decision-Support

# Top Defense Targeting & Decision Support Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Sensor-to-Shooter Workflows, Multi-Sensor Fusion, Geospatial Target Detection, Resource-to-Task Pairing, Ballistic/Trajectory Modeling & Decision Support*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Defense Targeting & Decision Support**. These tools streamline sensor-to-shooter workflows, fuse EO/IR, SAR, RF, and OSINT intelligence feeds, automate geospatial object detection and tracking, optimize multi-asset resource-to-task assignment, model 3D terrain viewsheds and trajectories, and enforce auditable human-in-the-loop governance across defense and national security operations.

**Examples** include Palantir Target Identification and Effector Pairing, Anduril Lattice, Shield AI, Helsing, Primer AI, Rebellion Defense, Scale AI, Northrop Grumman, Raytheon, and Lockheed Martin (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, geospatial computer vision, multi-object tracking, combinatorial task/resource optimization, 3D terrain line-of-sight analysis, and policy-as-code human-in-the-loop guardrails — ideal for defense software engineers, operations research analysts, geospatial ML researchers, and C4ISR architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Defense Solutions (Target Identification & Effector Pairing / AIP)](https://palantir.com)**  
  AI-powered defense decision-support platform that fuses multi-source intelligence, identifies high-priority tracks, evaluates optimal asset-to-target pairings, and enforces human-in-the-loop approval workflows.

- **[Anduril Lattice OS](https://anduril.com)**  
  Autonomous command-and-control software platform integrating radar, electro-optical/infrared (EO/IR), and RF sensors to detect, classify, track, and cue unmanned systems in real time.

- **[Shield AI (Hivemind)](https://shield.ai)**  
  Autonomous edge AI pilot enabling unmanned aircraft to dynamically perceive, identify, and coordinate tactical objectives in GPS- and communications-denied environments.

- **[Helsing](https://helsing.ai)**  
  European defense AI platform specializing in real-time multi-sensor fusion, electronic warfare signal processing, and software-defined reconnaissance and decision support.

- **[Primer AI](https://primer.ai)**  
  AI-native intelligence analysis platform leveraging NLP and foundation models to extract entities, geolocate events, and synthesize unstructured intelligence for rapid operational decision-making.

- **[Rebellion Defense](https://rebelliondefense.com)**  
  Defense technology provider building AI-driven mission autonomy, cyber readiness, and tactical decision-support software for national security and allied forces.

- **[Scale AI Defense (Donovan)](https://scale.com)**  
  AI data and decision-support platform providing defense operators with curated satellite/sensor training datasets, model evaluation, and LLM-powered operational planning tools.

- **[Northrop Grumman IBCS & Battle Management](https://northropgrumman.com)**  
  Integrated air and missile defense battle command architecture fusing disparate radar and sensor feeds into a unified fire-control network for optimal interceptor pairing.

- **[Raytheon (RTX) Multi-Domain Command & Control](https://rtx.com)**  
  Enterprise defense battle management, sensor fusion, and precision engagement decision-support systems supporting joint and coalition operations.

- **[Lockheed Martin C4ISR & Joint All-Domain Operations](https://lockheedmartin.com)**  
  Integrated battle management, autonomous mission systems, and AI-assisted sensor-to-shooter decision aids across air, land, sea, space, and cyber domains.

## Open-Source GitHub Projects

- **[OR-Tools (Google Operations Research)](https://github.com)**  
  Industry-leading open-source combinatorial optimization suite for solving complex Weapon-Target Assignment (WTA), vehicle routing, asset allocation, and multi-constraint scheduling problems.

- **[Timefold Solver (formerly OptaPlanner)](https://github.com)**  
  Open-source constraint satisfaction and planning engine in Java/Python for optimizing multi-asset task pairing, sortie scheduling, and resource allocation under strict operational rules.

- **[Pyomo](https://github.com)**  
  Open-source Python optimization modeling language supporting linear, mixed-integer, and nonlinear programming for operations research, logistics, and optimal asset assignment.

- **[SciPy (`scipy.optimize`)](https://github.com)**  
  Foundational open-source scientific computing library implementing linear sum assignment (Hungarian algorithm), trajectory integration, and numerical optimization for tracking and pairing.

- **[TorchGeo (Microsoft)](https://github.com)**  
  Open-source PyTorch domain library providing geospatial datasets, samplers, and pre-trained models for automated object detection and classification in satellite and aerial imagery.

- **[Ultralytics YOLO / YOLOv8-OBB](https://github.com)**  
  High-speed open-source real-time object detection framework supporting Oriented Bounding Boxes (OBB) widely used for detecting vehicles, vessels, and aircraft in overhead EO/IR imagery.

- **[MMRotate (OpenMMLab)](https://github.com)**  
  Open-source oriented object detection toolbox built on PyTorch tailored specifically for arbitrary-oriented targets in aerial and satellite remote sensing imagery.

- **[SAHI (Slicing Aided Hyper Inference)](https://github.com)**  
  Lightweight open-source vision library for performing sliced inference and fine-tuning to detect small, distant objects in high-resolution satellite and drone imagery.

- **[ByteTrack](https://github.com)**  
  High-performance open-source multi-object tracking (MOT) algorithm associating both high- and low-confidence detections to maintain continuous track IDs across video frames.

- **[Supervision (Roboflow)](https://github.com)**  
  Reusable open-source computer vision utilities for polygon geofence zone intrusion detection, object tracking overlays, and real-time sensor stream annotation.

- **[Stone Soup (Dstl)](https://github.com)**  
  Open-source Python framework developed by the UK Defence Science and Technology Laboratory (Dstl) for multi-target tracking, Kalman filtering, sensor fusion, and state estimation.

- **[FilterPy](https://github.com)**  
  Open-source Python library implementing Extended Kalman Filters (EKF), Unscented Kalman Filters (UKF), and particle filters for noisy radar, EO/IR, and telemetry target tracking.

- **[CesiumJS](https://github.com)**  
  Flagship open-source 3D geospatial globe and map engine used to visualize 3D terrain line-of-sight, sensor coverage domes, orbital mechanics, and real-time track trajectories.

- **[QGIS](https://github.com)**  
  Leading open-source Geographic Information System (GIS) for Digital Elevation Model (DEM) viewshed analysis, intervisibility calculation, and tactical geospatial intelligence.

- **[GRASS GIS](https://github.com)**  
  Powerful open-source geospatial analysis engine offering high-precision 3D viewshed modeling (`r.viewshed`), line-of-sight profiling, and terrain cost-surface computation.

- **[ATAK / FreeTAKServer (Team Awareness Kit Ecosystem)](https://github.com)**  
  Open-source tactical situational awareness server and client ecosystem supporting Cursor-on-Target (CoT) track sharing, geofencing, and blue-force deconfliction.

- **[milsymbol](https://github.com)**  
  Pure JavaScript open-source library for rendering standardized NATO APP-6 and US MIL-STD-2525 military unit, sensor, and track symbology on decision-support maps.

- **[GNU Radio](https://github.com)**  
  Industry-standard open-source software-defined radio (SDR) framework for RF spectrum monitoring, direction finding, signal classification, and electronic support measures (ESM).

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF declarative policy-as-code engine used to enforce Rules of Engagement (ROE) constraints, no-strike zone geofences, and human-in-the-loop authorization guardrails.

- **[Drools (Apache KIE)](https://github.com)**  
  Enterprise open-source Business Rules Management System (BRMS) and DMN decision engine for codifying deterministic doctrinal rules and multi-criteria decision trees.

### Additional Strong Open-Source Options

- **[PostGIS](https://github.com)** — Spatial database extender for PostgreSQL supporting 3D distance queries, polygon no-strike zone intersections, and real-time track indexing.
- **[JSBSim](https://github.com)** — Open-source 6-DoF flight dynamics and trajectory simulation engine used to model aerodynamic performance and range envelopes.
- **[Orekit](https://github.com)** — Low-level open-source space dynamics library in Java for satellite orbit propagation, pass prediction, and space situational awareness (SSA).
