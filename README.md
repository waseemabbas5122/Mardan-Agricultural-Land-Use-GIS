# Agricultural Land Use Mapping: Mardan, Pakistan

<p align="center">
  Exploring agricultural landscapes through GIS and remote sensing
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Software-ArcGIS%20Pro-blue?style=for-the-badge&logo=esri" alt="Software: ArcGIS Pro" />
  <img src="https://img.shields.io/badge/Field-GIS%20Mapping-green?style=for-the-badge" alt="Field: GIS Mapping" />
  <img src="https://img.shields.io/badge/Status-Ongoing-orange?style=for-the-badge" alt="Status: Ongoing" />
</p>

## Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Tools](#tools)
- [Work completed](#work-completed)
- [Project map](#project-map)
- [Repository structure](#repository-structure)
- [Scope and limitations](#scope-and-limitations)
- [Future development](#future-development)
- [What I am learning](#what-i-am-learning)
- [About me](#about-me)
- [Feedback](#feedback)

## Overview

Agriculture is important to the economy and livelihoods of communities in Mardan, Khyber Pakhtunkhwa. In this project I use ArcGIS Pro and satellite imagery to identify, digitize, measure and map agricultural land parcels.

It is an ongoing pilot, and a first step toward studying land suitability, crop distribution and the use of GIS and remote sensing in agricultural research.

## Objectives

- Digitize agricultural field boundaries
- Create and manage spatial datasets
- Calculate parcel area and perimeter
- Organize parcel attributes
- Produce thematic maps
- Build a base for future suitability analysis

## Tools

| Tool | Use |
|---|---|
| ArcGIS Pro | GIS mapping and spatial analysis |
| Satellite imagery | Visual reference for digitization |
| File geodatabase | Spatial data storage |
| GitHub | Documentation and version control |

## Work completed

**Data setup**
- Created an ArcGIS Pro project and file geodatabase
- Created the `Agricultural_Fields` polygon feature class

**Digitization and attributes**
- Digitized two agricultural field parcels
- Created parcel ID and attribute fields
- Calculated area (hectares) and perimeter (metres)

**Cartography**
- Designed an A4 landscape map layout
- Exported the final map as a PDF

## Project map

The first map shows two digitized parcels in the study area.

**[View the final map (PDF)](Final_Map/Agricultural_Land_Use_Map.pdf)**

## Repository structure

Intended layout of the project files:

```text
Mardan-Agricultural-Land-Use-GIS/
├── README.md
├── ArcGIS_Project/
│   ├── Agricultural_Land_Use_2.aprx
│   └── Agricultural_Land_Use_2.gdb.zip
└── Final_Map/
    └── Agricultural_Land_Use_Map.pdf
```

## Scope and limitations

> [!IMPORTANT]
> This is a learning and pilot project based on **two digitized parcels**. It does not represent all agricultural land in Mardan District, and crop types have not been independently verified. Reliable district-level conclusions will need field data, ground verification and satellite-based analysis.

## Future development

- [ ] Digitize more agricultural parcels
- [ ] Collect ground-truth data
- [ ] Identify crop types using verified data
- [ ] Explore Sentinel-2 imagery
- [ ] Develop land suitability maps
- [ ] Assess tobacco suitability in Mardan using GIS
- [ ] Investigate climate change impacts on agricultural land

## What I am learning

- GIS fundamentals and spatial data management
- Polygon digitization and attribute tables
- Area and perimeter calculations
- Cartographic layout design
- Geospatial project organization
- Applying GIS to real agricultural problems

## About me

I am an agriculture graduate with a postgraduate degree in Climate Change. I am interested in GIS, remote sensing, climate change and how new technologies can be applied to agricultural problems.

## Feedback

Suggestions and ideas for improving the project are welcome. If you work on or study GIS, remote sensing or agricultural applications, feel free to connect.

If you find the project useful, please consider giving the repository a star ⭐

---

*Learning, mapping and exploring one parcel at a time.*
