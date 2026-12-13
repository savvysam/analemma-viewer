# Analemma Viewer

See the figure-8 (the **analemma**) that the sun traces in the sky when you look at the same clock time every day for a year, from any place on Earth.

**Open it:** https://savvysam.github.io/analemma-viewer/

## How to use it

1. **Location:** type a city or street address and press Search (or use "Use my location").
2. **Time of day:** the local clock time at that place.
3. **Facing direction:** tap a compass direction (South is the default north of the equator).
4. **Daylight saving:** off gives the clean figure-8; on shows how clock changes split it in two.
5. Drag the **Time of day slider** or press its **Play** button to watch the whole 8 rise in the east, cross the sky and set in the west. The view turns to follow it, and the sky darkens at night.
6. Drag the **Date slider** or press its **Play** button to watch the sun move around the 8.
7. Scroll to **"Why isn't the earliest sunset on the shortest day?"** Two charts show sunrise, sunset and the moment the sun is highest, for every day of the year. The date you pick on the Date slider is marked on both. You can also tap or drag across a chart to pick a date. A short note below explains the puzzle for your place, and "See the numbers in a table" lists the times.

Everything lives in one file, `index.html`. To change the default place, colors, or view width, open it in a text editor and search for **EASY SETTINGS**.

## Credits

Sun positions by [Astronomy Engine](https://github.com/cosinekitty/astronomy). Time zones by [Luxon](https://moment.github.io/luxon/). Place search by [Open-Meteo Geocoding](https://open-meteo.com/en/docs/geocoding-api) and [OpenStreetMap Nominatim](https://nominatim.openstreetmap.org/) (© OpenStreetMap contributors).
