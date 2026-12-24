# Smart Lost & Found — Phase 4 V3

An HCI prototype for reporting lost and found items, looking up reports, and recording an ownership verification answer. Phase 4 V3 adds an optional finder mobile number and reward points (10 per saved report after the first three in each category). The original extra home banner is removed. The Report Found card, How It Works guide, revised date fields and mobile navigation spacing are retained.

## Repository contents

- `src/`: editable React/TypeScript source, updated from the earlier original project to reproduce V3.
- `public/`: static assets and Netlify SPA redirect rule.
- `deployed/`: exact compiled website files from the V3 deployment ZIP, verified against the archive.
- `package.json`: standalone frontend dependencies.

## Run the editable project

Use Node.js 22+ and npm:
```sh
npm install
npm run dev
npm run typecheck
npm run build
```

The build output goes to `dist/`. Alternatively, the included `deployed/` directory can be served as a static site without rebuilding:

```sh
python -m http.server 8000 --directory deployed
```

The simple Python server supports the home URL but not direct SPA deep-link navigation; Netlify uses the provided `_redirects` file.

## Data and testing

Reports, drafts, optional mobile numbers, ownership answers and rewards are stored in the current browser only. No shared Firebase database, automatic matching, identity verification or real-world rewards are implemented. The compiled V3 code passed JavaScript syntax checks and local-storage logic tests. The editable source was reconstructed from the provided earlier TypeScript source with the V2/V3 changes; a fresh dependency install and build are still required to verify equivalence. The exact published bundle is included separately as a fallback.

Demo: https://timely-frangipane-719bb4.netlify.app/
