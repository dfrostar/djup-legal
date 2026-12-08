<!-- privacy-version: 2026-12-07 -->
<!-- DRAFT pending attorney review. Values in DOUBLE_BRACES are filled in before release (docs/LEGAL-ENTITY-AND-RELEASE-GATE.md in the app repo). The Djup app bundles this file verbatim. -->

# Djup — Privacy Policy

> Effective {{EFFECTIVE_DATE}} · Applies to the Djup app for iOS and Android · Provided by Djup App LLC, Texas, USA · Contact: [{{LEGAL_EMAIL}}](mailto:{{LEGAL_EMAIL}})

Djup is a stock-analysis app: it shows market data and asks an AI model for a structured analysis of a company. This page states exactly what leaves your device, what does not, and why. It describes the app as it is built, not an aspiration. Djup App LLC, a Texas limited liability company, is responsible for the app and for the small amount of processing described here.

>> **Short version.** There are no accounts and no sign-up. Djup does not collect your name, email, phone number, contacts, location or advertising identifier, and it contains no analytics or crash-reporting SDK. To analyse a stock, the ticker and the market figures shown on screen are sent to Djup's server and on to an AI provider. Your portfolio and watchlist stay on your device. The forecast each analysis records (ticker, stance, confidence, horizon) is also saved to a private ledger under a random anonymous token, so its accuracy can be scored over time. Nothing in that ledger identifies you or your portfolio.

## 1. What you send, and to whom

| When | What is sent | Recipient | Why |
| --- | --- | --- | --- |
| You analyse a stock or ask the AI analyst | Ticker; the quote and financial figures being analysed (price, change, day range, volume, financial ratios, analyst counts, price targets, earnings figures, SEC-derived insider and institutional activity); your portfolio's holdings and weights if you ask for a portfolio analysis | Djup's analysis server (`stock-synthesis-api.onrender.com`, hosted by Render), then an AI model provider (NVIDIA NIM or DeepSeek). For the company you ask about, Djup's server also requests recent news and the company profile from Finnhub (`finnhub.io`) using Djup's own Finnhub account. | Generating the analysis you asked for |
| You search or open a stock with live data enabled | Your search text or ticker. Your Finnhub API key travels with the request. | Finnhub (`finnhub.io`), directly from your device | Live quotes, search results and company data |
| You open a US-listed company | Ticker; app identifier and a contact address in the request's User-Agent, as the SEC requires | SEC EDGAR (`data.sec.gov`) | Public filings: insider transactions, institutional holdings, material events |

Requests to Djup's server are not tied to an identity: the app sends no account, name, email, device identifier or advertising identifier. The server does see the IP address your connection comes from, as every web server does. It keeps a short-lived in-memory counter keyed by that address (about one minute) to enforce rate limits, and standard hosting logs at Render.

Djup's server stores a minimal, anonymised forecast ledger. When you generate an analysis, the forecast it records — the ticker, your stance (buy/sell/hold), the confidence figure and the time horizon — is saved under a random device token so its accuracy can be scored later. The server stores only a cryptographic hash of that token, and never your identity, portfolio, position sizes or dollar amounts. Sample (demo) analyses never leave the device, and the ledger can be erased from the app at any time. AI providers receive the analysis prompt and return a response; their handling of that request is governed by their own terms (NVIDIA AI Foundation / NIM terms, DeepSeek's terms and privacy policy).

## 2. What stays on your device

- **Portfolio and watchlist** — app storage on your device. There is no account and no cloud sync of your portfolio. Your analyses' forecasts are additionally mirrored to the anonymised ledger described in section 1, so they can be scored for accuracy.
- **Your Finnhub API key** (only if you choose to add one) — the device keychain: iOS Keychain, or Android EncryptedSharedPreferences. It is sent only to Finnhub. It is never sent to Djup's servers.
- **Preferences** — theme, language, chosen AI model, and the server address if you change it. These are stored as ordinary app settings.
- **Terms acceptance** — the version of the Terms you accepted and the time you accepted them, stored the same way so the app can ask you again when the Terms change.

## 3. Sample-data (demo) mode

Djup works without an account and without a market-data key: in sample-data mode it shows clearly labelled illustrative figures and generates its sample analysis on the device. In that mode no market-data request is made and no analysis request is sent to Djup's server.

## 4. What Djup does not do

- No advertising, no ad SDKs, no tracking across apps or websites.
- No analytics or crash-reporting SDK (no Firebase, no Sentry, no equivalent).
- No access to contacts, photos, location, microphone, camera or health data.
- No selling or sharing of personal information — there is no personal information to sell.

## 5. Your rights (GDPR, CCPA/CPRA)

Because Djup has no account and the server stores no profile, there is no personal record to export or correct on our side. The forecast ledger is keyed to a random token that is not linked to your identity; you can delete your ledger from the app's Settings at any time, which removes every forecast this install ever recorded. Deleting the app also removes the data it kept on your device. If you believe a request log at the hosting provider contains your personal data and you want it addressed, write to [{{LEGAL_EMAIL}}](mailto:{{LEGAL_EMAIL}}); we will respond within 30 days. We do not sell or share personal information as those terms are defined by the CCPA/CPRA.

## 6. Children

Djup is a financial-analysis tool for adults and is not directed to children under 13. We do not knowingly collect information from children.

## 7. Security

All traffic between the app and its server, Finnhub and SEC EDGAR uses HTTPS. API keys are kept in the platform keychain rather than in plain application storage. No system is perfectly secure; do not treat the app as a place for confidential information.

## 8. Not investment advice

Djup is an educational tool. Its analyses are generated by AI, can be wrong, and are not financial, investment, legal or tax advice. Djup is not a registered investment adviser or broker-dealer. See the [terms](terms.html).

## 9. Changes

If the app's data handling changes, this page changes with it and the effective date above is updated. Material changes will also be noted in the app's release notes, and the app will ask you to accept the updated Terms, which include this policy, the next time it opens.

## 10. Contact

Djup App LLC, {{LEGAL_ADDRESS}} · [{{LEGAL_EMAIL}}](mailto:{{LEGAL_EMAIL}})
