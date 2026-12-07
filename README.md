# Workplace Spring Length Calculator (`workplacespringapp`)

Offline-capable torsion spring wire run length calculator built for quick shop-floor measurements.

## Formula Used

```text
Wire Run (inches) = ((ID + Wire Diameter) × π) × (Coil Length / Wire Diameter)
```

- Uses `π = 3.14` by default (matching shop charts), with an optional checkbox for exact `Math.PI` (`3.14159`).
- Also displays **Feet & Inches**, **Mean Diameter** (`ID + Wire`), and **Active Coils** (`Length / Wire`).

## Features
- **Zero external dependencies** — works offline directly from local disk or GitHub Pages.
- **Quick-tap presets** for common torsion spring IDs (`1.75"`, `2.00"`, `2.625"`, `3.75"`) and wire diameters (`.192`–`.273`).
- **Retina-crisp animated garage door readout** that rolls upward smoothly and flashes the calculated wire run.
- **Recent Calculations History** saved automatically in `localStorage`.
- **Dark & Light theme toggle**.

## Run Locally or Enable GitHub Pages
Open `index.html` directly in any browser, or push to `main` and enable **Settings → Pages → Deploy from branch (`main` / root)** on GitHub.
