# Operations & Cost Tracking Dashboard — Mining Sector

## Overview
A multi-page Power BI dashboard built to track service request operations, 
equipment rehabilitation status, and cost/materials analysis for a property 
maintenance operation serving a copper mining client in Sonora, Mexico.

## Business Problem
The operations team needed a centralized way to monitor:
- Service request status and turnaround times
- Equipment rehabilitation tracking across multiple work orders
- Cost and materials consumption against budget

Previously, this data lived in scattered spreadsheets and manual reports, 
making it difficult for management to get real-time visibility.

## Solution
Built a 3-page Power BI report connected to Excel workbooks (populated with 
data referenced from SAP ECC purchase reservations), with:
- A custom Calendar table for accurate time intelligence
- DAX measures for KPI tracking (cost variance, rehabilitation status, 
  service request aging)
- Filter context handling for date-based fields (e.g. closing dates)
- Corporate branding theme matching company visual identity

The dashboard is used by three levels of management to monitor daily 
operations and monthly cost performance.

## Tech Stack
- **Power BI Desktop** — data modeling, DAX, visualization
- **Excel** — data source, prepared from SAP ECC purchase reservation records
- **SAP ECC** — origin system for purchase order and reservation numbers

## Screenshots

![Service Requests Dashboard](dashboard-solicitudes.jpg)
![Rehabilitation Tracking](dashboard-rehabilitaciones.jpg)
![Cost Analysis](dashboard-costos.jpg)

## Key Features
- Dynamic date filtering with custom Calendar table
- SELECTEDVALUE-based workarounds for handling closing date filter context
- Automated KPI cards for at-a-glance status
- Drill-through capability between summary and detail views

## About This Project

Built and maintained as part of my role as Purchasing & Warehouse Coordinator,
where I independently designed and implemented this reporting solution
to give management better visibility into operations — without prior
formal training in Power BI or DAX.

AI tools (Claude) were used throughout development to accelerate DAX formula 
design, troubleshoot filter context issues, and structure this documentation — 
reflecting a practical, modern approach to building efficient solutions with 
available resources.
