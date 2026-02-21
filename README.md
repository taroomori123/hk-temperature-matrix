# Hong Kong Monthly Temperature Matrix (Last 10 Years)

## Overview
This project visualizes the monthly temperature patterns of Hong Kong over the last 10 years using a matrix view.

- X-axis: Year
- Y-axis: Month
- Each cell represents one month in one year
- Background color encodes:
  - MAX mode: highest daily maximum temperature in that month
  - MIN mode: lowest daily minimum temperature in that month
- Each cell includes two mini line charts:
  - Green: daily maximum temperatures
  - Cyan: daily minimum temperatures
- Hover shows detailed tooltip
- Click toggles MAX / MIN mode

## How to Run

Open with Live Server in VS Code or run:
python -m http.server 8000
Then open:
http://localhost:8000