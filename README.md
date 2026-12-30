# Furda / فرضة

> Bahrain's non-oil trade and consumer prices, month by month, in English and Arabic.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

## Overview

Official trade figures are published as large tables that are hard to read. Furda turns them into a dashboard: what Bahrain imports and exports, who it trades with, and what changed this month.

## Features

- Imports, exports and re-exports by country or by goods, with suppliers, buyers and two-way comparison
- Unusual monthly changes and consumer price movement by group
- Questions in plain Arabic or English; every figure is computed from the data, and unclear questions get no number
- A monthly report to print, open in Excel, copy, or produce with an n8n workflow
- Daily data check that keeps the previous figures if an update looks wrong

## How it works

```mermaid
flowchart LR
  A[data.gov.bh] --> B[Build and check]
  B --> C[Small data files]
  C --> D[Dashboard]
  C --> E[Question box]
  C --> F[Monthly report]
```

## Screenshots

<table>
  <tr>
    <td><img src="images/laptop-en-overview.jpg" alt="Overview"><br>This month at a glance</td>
    <td><img src="images/laptop-ar-overview.jpg" alt="Overview in Arabic"><br>The same page in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-trade.jpg" alt="Trade by goods"><br>Goods and who supplies them</td>
    <td><img src="images/laptop-ar-trade.jpg" alt="Trade by goods in Arabic"><br>Trade page in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-ask.jpg" alt="Question box"><br>Ask about the numbers</td>
    <td><img src="images/laptop-ar-ask.jpg" alt="Question box in Arabic"><br>Ask in Arabic</td>
  </tr>
  <tr>
    <td align="center"><img src="images/phone-en-overview.jpg" alt="Overview on a phone" width="260"><br>Phone</td>
    <td align="center"><img src="images/phone-ar-overview.jpg" alt="Overview on a phone in Arabic" width="260"><br>Phone, Arabic</td>
    <td align="center"><img src="images/phone-ar-trade.jpg" alt="Goods detail on a phone" width="260"><br>Goods detail in Arabic</td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/laptop-en-prices.jpg" alt="Consumer prices"><br>Consumer prices, change in a year</td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/n8n-workflow.jpg" alt="Report workflow in n8n"><br>Monthly report workflow in n8n</td>
  </tr>
</table>

## Tech stack

- TypeScript for the dashboard and the server
- Python for building and checking the data
- Cloudflare Workers and Durable Objects
- n8n for the report workflow

## Data

Source: [data.gov.bh](https://www.data.gov.bh), Bahrain Open Data Portal. Trade figures are non-oil, January 2024 to October 2026; consumer prices up to November 2026. Screenshots were taken from a local copy.
