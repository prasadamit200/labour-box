# Labour Box

Labour Box is an independent, bilingual (Hindi / English) guide to Jharkhand labour law under the new Labour Codes.
It is **not** a government portal.

**Live site:** https://prasadamit200.github.io/labour-box/

## Features
- **Minimum wage lookup:** Jharkhand rates including VDA (October 2026), Zones A/B/C and contract order 1808.
- **Wage arrears calculator:** shortfall against the minimum wage, overtime at 2×, the 50% deduction limit (§18), the payment deadline (§17) and possible compensation under §45. Results can be saved as CSV or printed.
- **Complaint registration:** workers prepare a complete complaint application with sections and a reference number, then send it on WhatsApp or print it.
- **LEO notice generator:** wages, cess, records and contract-labour notices with sections from the Code on Wages, the Social Security Code and the OSH Code.
- **Other tools:** a welfare scheme finder, a skill category search, an LEO desk and an official reference library.

All calculations run in the browser. No data is sent to or stored on any server.

## Updating the site
Replace `index.html` and push to `main`. GitHub Pages republishes within about a minute.
When the State notifies a new VDA, update the `rates` object in `index.html`.

## Disclaimer
This site is an educational aid. Verify every rate, section and time limit against the current Code, Rules and State notification before you rely on it.
