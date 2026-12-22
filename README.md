# GreenBin — E-waste collection capstone

GreenBin is a browser-based prototype for e-waste classification, safe disposal guidance, resident rewards, and smart-bin collection planning.

## Run the app

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. Sign in or create an account after starting the API and configuring MySQL.

The route page tries the Express API first and displays a clearly identified sample route when the API is unavailable. The scanner does not automatically recognize objects: no trained computer-vision model is included yet, so its current item classifications are curated sample data.

## API and database

The frontend requires the Express/MySQL API in `backend/server.js` for sign-in, account creation, and saved scans. Configure a local MySQL database and required schema in `backend/.env`, then start the API from `backend/` with `node server.js`.

## Review flow

1. Sign in or create an account.
2. Choose an e-waste item and run a scan.
3. Review the material and hazard classification.
4. Open Dashboard and Route to see the product views; generate a route to exercise the local fallback.
5. Open Profile to inspect points and try a reward redemption.

## Current prototype limits

- Item classification uses curated sample data, not an actual ML inference pipeline.
- The route fallback is illustrative sample data; live bin data and database-backed operation require the optional API and MySQL setup.
