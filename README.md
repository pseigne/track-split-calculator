# Track Split Calculator

Enter a goal time and a race distance to get the even-pace split for every lap.

**[Open the calculator](https://pierceseigne.com/running-utilities/#track-splits)**

<img src=".github/images/calculator.png" alt="Lap splits for a 15:30 5,000m on a 400m track" width="560">

## Features

- Presets for the 800m, 1500m, mile, 3,000m, 5,000m, and 10,000m, plus any custom distance in meters
- 200m and 400m tracks, plus a custom track length
- Split and cumulative time for each lap, updated as you type
- When a race isn't a whole number of laps, the short lap comes first. A 5,000m on a 400m track opens with 200m, so every later split falls at the finish line.

## Run it locally

There is nothing to install or build. Clone the repository and open `index.html` in a browser.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure |
| `engine.js` | Split calculations and results table |
| `styles.css` | Layout and colors |

Built with HTML, CSS, and JavaScript.

## Related

[Running Utilities](https://github.com/pseigne/running-utilities) puts this calculator and the [Weekly Mileage Planner](https://github.com/pseigne/weekly-mileage-planner) on one page.
