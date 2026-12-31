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
- A plain sentence at the top of Overview and Prices says what changed, worked out from the data
- Unusual monthly changes, and consumer prices by group back to 2017
- An Ask page that works as a conversation in Arabic or English: ready questions, follow-ups, two questions in one message, explanations and printable reports, history kept on the device. Every figure is computed from the data; a written sentence with a number or cause that is not in the figures is rejected
- Search any good or country from the first page, by everyday name, in either language
- A page for every good (suppliers, price per kilo, season) and for every country (both directions, month by month), to print, share or download
- Which large imports lean on one country, and who started or stopped supplying a good
- What an amount from an earlier month is worth today, from the official price index
- A button on each chart that says what it compares, in which unit and how to read it
- What rose, what fell, what is new and what stopped, by goods or by country
- One picture of what changed this month, ready to send
- Opens with the last figures when there is no network
- Average price per kilo by country, cheapest first, and the months each product usually rises
- A monthly report and a year summary to print, open in Excel, copy, or produce with an n8n workflow
- Share any view as a link or a picture
- A saved list on your device, with an optional n8n alert for advanced users that writes a Gmail draft when an item moves sharply
- A one-tap problem report, with an optional note and photo
- Daily data check: if an update looks wrong, or an old figure changed, the published figures stay until the change is confirmed
- A log of every new or changed figure, old value beside new, and a feed of new figures (RSS)
- Opens from the phone home screen with its own icon; every page is checked for accessibility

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
    <td><img src="images/laptop-en-search.jpg" alt="Search on the first page"><br>Search a good or a country</td>
    <td><img src="images/laptop-ar-search.jpg" alt="Search on the first page in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-country.jpg" alt="Country page"><br>Trade with one country</td>
    <td><img src="images/laptop-ar-country.jpg" alt="Country page in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-movers.jpg" alt="What rose and fell"><br>What rose and what fell</td>
    <td><img src="images/laptop-ar-movers.jpg" alt="What rose and fell in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-good.jpg" alt="Page for one good"><br>One page per good</td>
    <td><img src="images/laptop-ar-good.jpg" alt="Page for one good in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-depend.jpg" alt="One-country goods"><br>Imports that lean on one country</td>
    <td><img src="images/laptop-ar-depend.jpg" alt="One-country goods in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-chart-explained.jpg" alt="Chart explanation"><br>Every chart says how to read it</td>
    <td><img src="images/laptop-ar-chart-explained.jpg" alt="Chart explanation in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-about.jpg" alt="About page"><br>The idea and the features</td>
    <td><img src="images/laptop-ar-about.jpg" alt="About page in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-trade.jpg" alt="Trade by goods"><br>Goods and who supplies them</td>
    <td><img src="images/laptop-ar-trade.jpg" alt="Trade by goods in Arabic"><br>Trade page in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-year.jpg" alt="Year summary"><br>The year in one page</td>
    <td><img src="images/laptop-ar-year.jpg" alt="Year summary in Arabic"><br>Year summary in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/laptop-en-ask.jpg" alt="Ask page"><br>Ask about the numbers</td>
    <td><img src="images/laptop-ar-ask.jpg" alt="Ask page in Arabic"><br>Ask in Arabic</td>
  </tr>
  <tr>
    <td><img src="images/phone-en-ask.jpg" width="260" alt="Ask page on a phone"><br>Ready questions on a phone</td>
    <td><img src="images/phone-ar-ask.jpg" width="260" alt="Ask page on a phone in Arabic"><br>The same in Arabic</td>
  </tr>
  <tr>
    <td align="center"><img src="images/phone-en-overview.jpg" alt="Overview on a phone" width="260"><br>Phone</td>
    <td align="center"><img src="images/phone-ar-overview.jpg" alt="Overview on a phone in Arabic" width="260"><br>Phone, Arabic</td>
    <td align="center"><img src="images/phone-ar-good.jpg" alt="Page for one good on a phone in Arabic" width="260"><br>One good, Arabic</td>
  </tr>
  <tr>
    <td align="center"><img src="images/phone-en-country.jpg" alt="Country page on a phone" width="260"><br>A country on a phone</td>
    <td align="center"><img src="images/phone-ar-search.jpg" alt="Search on a phone in Arabic" width="260"><br>Search, Arabic</td>
    <td align="center"><img src="images/phone-ar-movers.jpg" alt="What rose and fell on a phone" width="260"><br>What rose and fell, Arabic</td>
  </tr>
  <tr>
    <td align="center"><img src="images/phone-en-good.jpg" alt="Page for one good on a phone" width="260"><br>One good on a phone</td>
    <td align="center"><img src="images/phone-en-feedback.jpg" alt="Problem report on a phone" width="260"><br>Report a problem</td>
    <td align="center"><img src="images/phone-ar-feedback.jpg" alt="Problem report on a phone in Arabic" width="260"><br>Report a problem, Arabic</td>
  </tr>
  <tr>
    <td align="center"><img src="images/phone-en-report.jpg" alt="Monthly report on a phone" width="260"><br>Monthly report</td>
    <td align="center"><img src="images/phone-en-year.jpg" alt="Year summary on a phone" width="260"><br>Year summary</td>
    <td align="center"><img src="images/phone-ar-report.jpg" alt="Monthly report on a phone in Arabic" width="260"><br>Monthly report, Arabic</td>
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
- n8n for the report and alert workflows

## Data

Source: [data.gov.bh](https://www.data.gov.bh), Bahrain Open Data Portal. Trade figures are non-oil, from January 2024; consumer prices from 2017. The site picks up each new month by itself.

Live: [furda.abdulrahmanbh.com](https://furda.abdulrahmanbh.com)
