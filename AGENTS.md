# Forecast office website

The public site of the forecast office. Everything on `main` is online at once.

- Each forecast lives in `efo/<month-year>/index.html`, and is linked from `index.html`.
- A forecast is published at the time of the fiscal event, never before. Until then, its files stay off `main`.
- Figures come from `data/<month-year>.json`, and the page shows the same numbers.
- Nothing goes to `main` without a pull request. Its description says what to check.
