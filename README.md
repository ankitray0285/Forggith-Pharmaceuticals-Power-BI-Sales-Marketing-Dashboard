# Forggith-Pharmaceuticals-Power-BI-Sales-Marketing-Dashboard

Forggith Pharmaceuticals – Power BI Sales & Marketing Dashboard
Project Overview

This project demonstrates the design and implementation of a Power BI dashboard for Forggith Pharmaceuticals, a pharmaceutical manufacturing company in Germany. The dashboard helps monitor and analyze sales and marketing performance across products, channels, locations, and teams.

The goal of this dashboard is to enable:

Sales Representatives to track their individual performance and plan marketing activities.

Team Managers to monitor team performance and make operational decisions.

Executives to track revenue numbers, compare with targets, and make strategic decisions.

Dataset Description

The dataset consists of the following tables:

Table	Description
SalesFact	Records of sales transactions including SalesRep, Distributor, Product, Quantity, and Location
Target	Monthly sales and volume targets per SalesRep and Product for years 2022–2025
DimLocation	Location details including City, Latitude, Longitude
DimSubChannel	Sub-channel information for sales distribution
DimChannels	Main channels for sales distribution
DimProduct	Product catalog including Product Name, Class, and Price
DimEmployees	Employee information including Name, Team, and Manager
Key Metrics & Calculations

The following DAX measures were created in Power BI:

Total Revenue, YTD Revenue, Previous Year Revenue, SPLY Revenue

Total Target, Target YTD, Achievement % (Revenue vs Target)

Revenue Month-on-Month % Change

Revenue Distribution by Location, Channel, and Product Class

Volume Achieved vs Target

Sales Representative & Team Performance

Product-level Revenue and Volume Achievement

Dashboard Pages & Visuals
1. Sales Performance Overview

KPI Cards: Total Revenue, YTD Revenue, Revenue vs Target

Line/Area Chart: Revenue Month-on-Month % Change

Map: Revenue by Location

Column/Stacked Charts: Revenue by Channel & Product Class

Slicers: Year, Month, Quarter, Team

2. Marketing Performance

Clustered Bar/Column Charts: Revenue & Volume Achieved vs Target

Tables/Matrices: Sales Rep Performance, Target Achievement %

Stacked Column Charts: Revenue Achievement by Team

Matrix/Column Charts: Revenue & Volume by Product

Slicers: Year, Quarter, Month, Product Category, Team

Skills Demonstrated

Data Modeling and Relationships in Power BI

DAX for advanced calculations (YTD, SPLY, % Achievement)

Visualization best practices and dashboard design

Interactive slicers and cross-filtering

Business understanding of sales and marketing KPIs

Usage

Open the .pbix file in Power BI Desktop.

Use slicers to filter by Year, Quarter, Month, Product Category, and Team.

Hover over charts for detailed insights and trends.

KPI Cards provide a snapshot of key performance metrics.
