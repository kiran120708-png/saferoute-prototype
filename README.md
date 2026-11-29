# SafeRoute

**Safer Journeys, Stronger Communities.**

SafeRoute is a mobile-first interactive prototype for women’s mobility, community observations, route planning, private incident documentation, and emergency assistance.

## Run locally

Serve this folder over HTTP (the map and browser location APIs need a web origin):

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

- `index.html` — app entry point
- `prototype.js` and `prototype.css` — SafeRoute prototype bundle and styles
- `enhancements.js` and `enhancements.css` — on-screen keyboard, language labels, Google Maps link, and Home SOS demo

## Prototype boundaries

- Community reports and routes are demo data; they are not confirmed incidents or safety guarantees.
- Browser location access is requested only when the user selects a location action.
- Location sharing is a simulated prototype flow. It does not provide a connected live tracking service.
- The SOS alarm plays on this device only. It does not notify NGOs, contacts, or emergency responders.
- Emergency helpline buttons open the phone dialler; SafeRoute does not dispatch responders.
- No facility or contact directory is connected to a verified live data service.
