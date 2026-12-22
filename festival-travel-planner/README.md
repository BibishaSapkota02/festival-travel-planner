# Festival travel and business planner

A prototype tool for a summer music festival in Finland. It estimates how much CO2 visitors cause when they travel to the festival, and it tests what the festival can do about it, and at what cost.

**Live demo:** https://bibishasapkota02.github.io/festival-travel-planner/

## Why I made this

My bachelor's thesis (Haaga-Helia, 2026) was about what motivates young Finnish visitors to travel to summer music festivals. Travel is a big part of a festival's climate impact, so I wanted to connect tourism research with business decisions: what can a festival do to cut travel emissions, and what does it cost?

## What the tool does

- **Overview:** total travel emissions today and with the chosen measures, by travel mode and by home region.
- **Visitors and travel:** number of visitors, where they come from, and how they travel.
- **Measures:** four ideas a festival can test:
  - train ticket discount with the rail operator
  - shuttle coaches from big cities
  - carpool reward
  - green ticket add-on (funds the other measures)
- **Business case:** costs, revenue, net cost per visitor, and a ranking of measures by euros per tonne of CO2 saved.
- **Visitor calculator:** compares CO2 and cost for one visitor's trip by car, train, coach or plane.
- **Method and sources:** formulas, sources and limits.

## How it calculates

1. Visitors per region = total visitors × region share.
2. Each region's visitors are split between car, train, coach, plane and local transport.
3. Car emissions = people × return distance ÷ people per car × 170 g. Other modes = people × return distance × value per passenger-km.
4. Measures change the split (more train, coach or people per car).
5. Cost per tonne = (cost − revenue) ÷ tonnes of CO2e saved.

## Data

Emission values are in [`data/emission-factors.csv`](data/emission-factors.csv), with links to the sources (HSL, Visit Finland / Travel and Climate, Sitra).

All other numbers (visitors, regions, travel shares, prices, costs and how people react to measures) are **sample values** for testing. They are marked "Sample" in the tool. A real plan would need a visitor survey and real prices from rail and coach companies.

## Limits

- Sample business data, not data from a real festival.
- Walking and cycling use the local transport value.
- Flights do not include travel to and from the airport.
- Only travel is counted, not food, energy or waste at the festival.

## Technology

One HTML file with plain HTML, CSS and JavaScript. No installation needed: open `index.html` in a browser.

The code was written with help from an AI assistant (Claude). I chose the idea, the measures and the data sources, and I tested and checked the results.

## Author

Bibisha Sapkota, Bachelor of Hospitality Management (Haaga-Helia University of Applied Sciences, 2026)
