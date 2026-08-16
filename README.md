# Telco Deal Negotiator

Historical browser front end for demonstrating negotiated telco offers backed by SAS Real-Time Decision Manager.

The UI lets a user add customer accounts, compare customer indicators, retrieve candidate bundles, and record an offer response.

## Historical development setup

The project used Node.js 4+, Gulp 3, Bower, Sass, Bootstrap, and browser-side JavaScript:

```bash
npm install
bower install
gulp serve
```

The application also expects organization-specific decision-service endpoints and data contracts. It is not functional as a standalone static site.

## Status and safety

This is unmaintained 2016 demo code with obsolete dependencies and no supported deployment. Do not connect it to customer data or a production decision service without a full modernization and security review.
