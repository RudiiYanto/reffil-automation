# Material Refill Automation

## Interactive browser demo

[Open Material Refill Automation](https://rudiiyanto.github.io/reffil-automation/)

This portfolio edition runs entirely in your browser with fictional, in-memory sample data. No installation, login, database, or production service is required. Changes reset when you refresh the page or select **Reset this demo**. Email sending is simulated; label printing uses the browser print dialog; material processing uses a simplified CSV workflow.

The standalone demo is in `docs/`. GitHub Pages publishes from **main /docs**. Application master folders are maintained separately and are not modified by this demo.

To run locally, serve `docs/` with any static HTTP server, for example `python -m http.server 8080 --directory docs`, then open `http://localhost:8080/`.

A root `index.html` also forwards visitors to the demo when Pages is configured to publish from main / (root).
