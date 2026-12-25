# Changi vs Hong Kong: Airport Operations Dashboard (2019–2025)

A Power BI dashboard comparing Singapore Changi Airport and Hong Kong International Airport before, during and after COVID-19.

![Dashboard](dashboard.png)

## Key findings

| 2019–2025 total | Changi | Hong Kong |
|---|---|---|
| Passengers | 312.0M | 240.0M |
| Flights | 1.90M | 1.90M |
| Cargo (tonnes) | 13.2M | 32.5M |

- Hong Kong had more passengers in 2019. Changi led every year from 2020 to 2025.
- In 2025, Changi handled 70.0M passengers and Hong Kong 60.8M.
- Hong Kong handled more than twice as much cargo every year.

## Data sources

- Changi: [SingStat table M650031](https://tablebuilder.singstat.gov.sg/table/TS/M650031)
- Hong Kong: [Civil Aviation Department air traffic statistics](https://www.cad.gov.hk/english/statistics.html)

Changi passenger figures include transit passengers; Hong Kong figures exclude them. Hong Kong freight excludes air mail.

## Tools

Power BI and Excel. The monthly data was reshaped into one table with a row per airport per month.

## Files

- `Air_Data_final.pbix`: the Power BI report
- `changi_vs_hongkong_data.xlsx`: the cleaned monthly data
- `dashboard.png`: a preview of the dashboard
