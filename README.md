# AI Finance Copilot

An independent portfolio prototype built for a TensorPass job application by Nino Maglakelidze. It demonstrates how a finance team can offer interactive management reporting and AI-assisted analysis without holding visitors' AI provider credentials.

**All financial figures are fictional (Meridian Distribution, July–December 2026, USD).** This is a demonstration, not financial advice or a production accounting system.

## Demo and evaluation

The project was privately deployed for initial testing: https://finance-copilot-nini.gloriouswallaby128.chatgpt.site. The private demo may not be accessible to reviewers. The candidate reported successful live tests with four AI accounts (Grok, Gemini, Claude and ChatGPT) and Auto mode. See [provider evaluation](docs/provider-evaluation.md) for the reported results, limitations and [product suggestions](docs/product-suggestions.md).

## Run locally on Windows

1. Extract this repository to a folder.
2. Install Node.js (for tests) and Python 3 (for the local server).
3. Open PowerShell in the repository folder and run:
   ```powershell
   node --test tests/finance.test.mjs
   py -m http.server 8000 --directory dist
   ```
4. Open http://localhost:8000/ in Chrome or Edge. The dashboard uses ES modules; do not double-click the HTML file.
5. Install AI Wallet via https://tensorpass.app and sign in to a supported AI account in the wallet.
6. Obtain your public TensorPass site key at https://plan.tensorpass.app/sites. For GitHub Pages, register maglakelidzen-byte.github.io; for testing a hosted domain use that domain. The docs say the key also works on localhost. Put the public tpk_… value into dist/config.js, then reload.
7. Connect/approve the site in AI Wallet and ask: "Summarize the selected period." Select a different month and ask again. The AI should call financial_summary for the current selection.
8. Check the 10% collection-delay scenario for December: the expected closing cash is $76,200.

## Architecture

- `dist/index.html`: Dashboard and genuine AI Connect inline custom element.
- `dist/style.css`: Responsive financial workspace.
- `dist/finance.mjs`: Canonical dataset, accounting calculations, and read-only tool definitions.
- `dist/app.mjs`: Renders reporting period and charts, cash sensitivity, CSV export, and integrates the SDK.
- `dist/config.js`: Optional public site key; no provider API keys.
- `tests/finance.test.mjs`: Node unit tests.
- `.github/workflows/pages.yml`: Optional GitHub Pages deployment.

The application loads the official @tensorpass/aiconnect-elements version 0.1.27 from jsDelivr. It sets the element's documented tools property before the SDK loads. The wallet handles approval and provider credentials. The assistant requests local deterministic tools via the SDK, which returns JSON to the model. No MCP server is required for this static proof of concept. No fake response generator is used.

Read-only tools:
- financial_summary: selected period's calculated P&L, budget, cash and receivables.
- monthly_trend: monthly actuals and calculated reports.
- collection_sensitivity: delayed collection impact on cash (no write actions).

The data is fictional and static. Operating profit excludes interest and taxes; it is not net profit. The cash sensitivity holds opening cash and payments constant; it is not a full forecast. H2 flows are summed; opening cash and closing receivables are point-in-time balances. Unexplained differences are not assigned invented causes.

## Testing and limitations

Automated tests passed for December reconciliation, monthly cash roll-forward, H2 balances and flows, sensitivity calculations, and all three local tool handlers. Syntax checks passed for app.mjs. The candidate tested the deployed prototype and supplied live responses from Grok, Gemini, Claude and ChatGPT; the candidate also reported testing Auto mode. The builder did not independently observe a tool-call trace, browser session, provider identity or exact latency. Live functionality requires network access, a compatible browser and an approved wallet/account; a public site key enables additional features. If SDK loading fails, the dashboard still renders and reports the error. The key is deliberately blank in this repository; no credentials are embedded. The official documentation notes that the wallet-only flow may work without a site key but the SDK warns and key-backed features are unavailable.

## Publish on GitHub

Repository: https://github.com/maglakelidzen-byte/ai-finance-copilot. Upload the extracted contents (including dist, tests, docs, README, and the hidden .github directory). To deploy, go to Settings → Pages → Build and deployment → Source: GitHub Actions, then run the Deploy GitHub Pages workflow or push to main. Wait for the published URL. Add the public site key for the deployed domain to dist/config.js. Verify live wallet/chat in a supported browser before making any claims of a successful end-to-end integration.

Do not upload provider credentials or confidential data. The visitor's selected AI provider may receive questions and tool results; production deployment would require controls for data minimization, consent, access, retention, and the provider's terms.

## References

- TensorPass AI Connect: https://github.com/tensorpass/aiconnect
- Official SDK docs: https://tensorpass.app/docs
- Web Components and local tools: https://tensorpass.app/docs/modules/web-components
- Site key: https://tensorpass.app/docs/quickstart/site-key

AI Connect is the third-party open-source SDK; the dashboard and sample data are independent prototype code.
