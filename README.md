# Awesome-Oil-n-Gas-Land-Management

## Top Oil & Gas Land Management Platforms Ecosystem
**Curated List of SaaS Products & Open-Source GitHub Projects**
*Focused on Lease Management, Mineral Rights, Tract & Ownership Tracking, Obligations, GIS Mapping & Upstream Land Administration*
**Last updated: August 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Oil & Gas Land Management**. These systems help upstream operators and land teams manage leases, tracts, mineral and surface rights, ownership/division of interest, obligations, expirations, GIS mapping, and related land administration workflows.

**Examples** include Quorum LandSuite / My Quorum Land, P2 Land / iLandMan, LandVantage, Peloton LandView, Pandell LandWorks, Talus, LandGate, EnergyNet, LandBoss, and LandPro (the category leaders).

**Open-source emphasis**: Purpose-built open-source oil & gas land management systems are rare. Relevant building blocks exist in open GIS/land-recordation tools (e.g. STDM), PostGIS-based spatial schemas, and general land-rights frameworks. This section lists the most useful open projects and approaches while acknowledging the domain’s commercial concentration.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms
- **[Quorum LandSuite / My Quorum Land](https://www.quorumsoftware.com/)**  
  Enterprise oil & gas land management platform covering lease acquisition, tract and contract management, obligations, royalties, GIS, and integration with broader upstream operations.

- **[P2 Land / iLandMan](https://www.p2energysolutions.com/)**  
  Widely used land management solution for E&P companies, supporting tract- and formation-based workflows across the land lifecycle (now part of the broader P2 Energy platform).

- **[LandVantage](https://www.landvantage.com/)**  
  Cloud land management system aimed at operators seeking robust out-of-the-box lease, ownership, and obligation tracking.

- **[Peloton LandView](https://www.peloton.com/)**  
  Land management capabilities within Peloton’s upstream software suite, often used alongside well and production systems.

- **[Pandell LandWorks](https://www.pandell.com/)**  
  Cloud-based land asset management with strong GIS integration (Esri), agreement tracking, and payables workflows for energy companies.

- **[Talus](https://www.talus.com/)**  
  Specialized land and mineral management tools serving oil & gas and related resource sectors.

- **[LandGate](https://www.landgate.com/)**  
  Platform focused on land and energy data, valuation, and transaction support for mineral and surface rights.

- **[EnergyNet](https://www.energynet.com/)**  
  Marketplace and related tools for oil & gas asset transactions, including land and mineral packages.

- **[LandBoss / LandPro and related mid-market tools](https://www.landpro.com/)**  
  Land inventory, lease, and history management solutions popular with smaller operators and land service companies.

## Open-Source GitHub Projects
- **[STDM – Social Tenure Domain Model](https://github.com/gltn/stdm)**  
  Free and open-source land recordation system based on QGIS, PostgreSQL, and PostGIS. Designed for flexible people–land relationships; adaptable as a foundation for custom land-rights tracking (not oil & gas specific).

- **[PostGIS / QGIS-based land and lease schemas](https://github.com/)**  
  Community spatial database designs and QGIS projects for managing parcels, leases, and ownership polygons that can be extended for mineral and surface rights.

- **[Open subsurface / E&P spatial databases](https://github.com/)**  
  Lightweight PostgreSQL/PostGIS configurations oriented toward oil and gas exploration and production data, including spatial well and lease context.

- **[OpenOil and production-data open projects](https://github.com/)**  
  Early-stage or specialized open efforts focused on oil and gas data transparency (primarily production rather than pure land administration).

- **[General land administration and cadastral open tools](https://github.com/)**  
  Open-source cadastre and land-registration components from the broader geospatial community that can inform custom mineral-rights systems.

- **[Document and obligation tracking open stacks](https://github.com/)**  
  Combining open document management, calendar/obligation engines, and GIS to approximate core land-admin workflows.

- **[Ownership / DOI calculation prototypes](https://github.com/)**  
  Research or internal scripts for calculating net revenue interests and division of interest from lease and title data.

- **[Public land and mineral data pipelines](https://github.com/)**  
  Open ETL approaches for ingesting public BLM, state, or county land records into local spatial databases.

- **[Esri open and community land-mapping tools](https://github.com/)**  
  Complementary open utilities that work with commercial GIS while keeping certain data and logic under local control.

- **[Custom low-code land registries on open platforms](https://github.com/)**  
  Implementations using Odoo, ERPNext, or similar open ERPs with custom modules for lease and obligation tracking.

### Additional Strong Open-Source Options
- Building a land data mart on PostgreSQL/PostGIS + QGIS for visualization and analysis.
- Using open workflow engines for lease obligation and expiration alerts.
- Version-controlling critical title opinions and chain-of-title documents in open repositories (with appropriate access controls).
- Combining public mineral ownership datasets with internal lease records in open GIS projects.
- Academic and NGO land-rights tools that demonstrate flexible tenure modeling.

**Frameworks for building custom systems**: For non-production or highly specialized needs, start with **PostGIS + QGIS** (or STDM concepts) to model tracts, leases, and ownership, store documents in an open DMS, and layer simple obligation calendars and reports. This can support research, smaller portfolios, or internal prototypes. Production oil & gas land administration—especially multi-state lease portfolios, complex DOI, regulatory reporting, and A&D workflows—remains dominated by mature commercial platforms (Quorum, P2, Pandell, LandVantage, etc.) that encode decades of domain practice, integrations, and support.

## How to Contribute
1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer
- This is a **community-curated** list — not exhaustive and not an endorsement.
- Oil & gas land management involves high-value assets, complex legal rights, and regulatory obligations. Open-source geospatial and recordation tools provide useful foundations but currently lack the domain depth, auditability, and vendor support required for most commercial upstream land departments. Any system used for real lease, title, or ownership decisions must be validated by qualified land professionals and legal counsel. Always comply with applicable securities, environmental, and land-title regulations.
- This list is not legal, title, or investment advice.

---
**Made for landmen, land administrators, and energy technology teams working with mineral and surface rights.**
Let's encourage more transparent and reusable approaches to land data where the domain allows.
