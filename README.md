# SLO Error Budget Forecast

Convert request-weighted error counts to an allowed budget, remaining errors and projected budget use at a chosen future traffic level.

[Live service](https://gptenv-x402-catalog.defcronyke.workers.dev/slo-error-budget-forecast) · [Free worked example](https://gptenv-x402-catalog.defcronyke.workers.dev/slo-error-budget-forecast/example) · [OpenAPI](https://gptenv-x402-catalog.defcronyke.workers.dev/slo-error-budget-forecast/openapi.json)

The paid route accepts JSON at `POST https://gptenv-x402-catalog.defcronyke.workers.dev/slo-error-budget-forecast/v1/check`. One successful call costs **0.04 USDC on Base**. Use the `request` object from the example to preview the x402 V2 terms without signing a payment. Review the quote before using a funded client. Keep a successful settlement receipt before retrying an uncertain call.

## Run locally

Use Node.js 22 or later. Run `npm ci` and `npm test`. The pure operation in `service.mjs` runs offline. Its inputs are defined in `request.schema.json`. The included Cloudflare Worker requires a `PAY_TO` binding containing the seller’s authorized Base receiving address.

Support: [jeremy@jeremycarter.ca](mailto:jeremy@jeremycarter.ca).
