<img src="icon-512.png" width="120" alt="Issue One icon">

# Issue One

Every trip is an issue. Issue One turns travel plans into a magazine a client can flip through: a cover, a route map, days with attractions and tours, places to stay and eat, a live budget slide and an A4 PDF.

![Home](docs/home.jpg)
![Cover](docs/cover.jpg)

## What it does

- **Creates itineraries** from one or several places, dates and a budget, ordered by direct flights
- **Learns from each trip**: a library of places and general facts that later trips use again, after you approve them
- **Reads trip PDFs** and lays them out without adding facts that are not in them
- **Swaps** hotels, attractions, tours and restaurants in front of the client
- **Budget slide** with sliders and scenarios, in 12 currencies
- **Four layouts**: Adventure Magazine, Luxury Editorial, Modern Minimalist, Dynamic Explorer
- **PDF export** with real text, page numbers and a back cover

## The identity

- The mark is a barcode whose tallest bar is the figure 1.
- The app icon turns that barcode into a globe, with the 1 rising out of it.
- Each trip gets an issue number and its own barcode: one bar for each day, tall bars for the days you move.
- Colours: vermilion `#EF4A23`, ink `#15201D`, white. Headlines in Barlow Condensed.

![Back cover](docs/back.jpg)

## Run it

Plain HTML, CSS and JavaScript, no build step.

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Opened this way you get the example trip, editing, presenting and PDF export, saved in your browser. Creating itineraries needs Claude, and live prices need Expedia: the form's button opens the [Claude version](https://claude.ai/artifact/1oYxosGufTU9E1Bcc9UWbf) with everything already filled in.

## The library

After a trip, **Review** lists what it taught: places, tours, food, hotels, fares and general facts, each with its source and dates. What you approve goes to the library.

- A new trip gets only the notes for its destinations. Lasting facts are used again, prices and opening hours are checked again, and seasonal notes count only for their month.
- Client names, dates, travellers, budgets, wishes and uploaded files are never copied. Notes typed by hand pass a check for client details, which can miss something, so read them before saving.
- In Claude each person has a private library. Opened anywhere else, it stays in that browser, and the two do not sync.

## Files

| Path | What is in it |
| --- | --- |
| `js/core.js` | trip data, dates, photo matching, PDF reading |
| `js/planner.js` | itinerary creation and budget |
| `js/knowledge.js` | the library: review, search, freshness, privacy check |
| `js/prices.js` | currencies, today's prices, scenarios |
| `js/render.js` | web and A4 layouts |
| `js/brand.js` | mark, issue number, barcode |
| `js/art.js` | illustrations for places without a photo |
| `js/pdf.js` | PDF export |
| `js/app.js` | the workspace |
| `data/` | cities, coastlines, photos, rates and a made-up example trip |

Photo, font and library credits are in [CREDITS.md](CREDITS.md).
