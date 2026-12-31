# Telegraph Season II Part 2 — Bejo miners + evaluation material evidence

Entrant: Muhammad Abdul Faiz (GitHub Abdul99090), contributor wallet
0x06994C22E239f4d97661de1A72ee1C0bB18350AD. Missions: Stablecoin,
Consumer Platform, Model Economy.

## Evaluation Pool Material (submitted)
103 submissions on anjoman.ai (season 2 part 2, track EVAL) covering all
106 eligible rows: 100 original preference pairs (25 each
SENTIMENT_ANALYSIS_GENERAL, TEXT_CLASSIFICATION_GENERAL,
ENTITY_EXTRACTION_GENERAL, LANGUAGE_TRANSLATION_GENERAL) + 6 truth sources
(FX_NOW_EUR, FX_NOW_CAD, FX_NOW_SEK, CURRENCY_EXCHANGE_CONVERT,
WEATHER_CHECK_TEMPERATURE, SSL_VERIFICATION_CERT). The 4 FX rows share one
row_hash, so they are one submission labelled with all 4 intents.
Evidence: https://github.com/telegraphprotocol/bounties/issues/190

## Miners (YAMLs in this repo)
- bejo-fx-ecb-rates.yaml — FX_NOW_EUR/CAD/SEK + CURRENCY_EXCHANGE_CONVERT via Frankfurter/ECB
- bejo-weather-openmeteo.yaml — WEATHER_CHECK_TEMPERATURE via Open-Meteo
- bejo-ssl-cert-check.yaml — SSL_VERIFICATION_CERT via Domainee

Each YAML carries full intent_mapping (deterministic input/output paths),
differentiating from llm-mapped incumbents.

## Reproducible upstream checks (run 31 Dec 2026)
- `curl 'https://api.frankfurter.dev/v1/latest?base=USD&symbols=EUR,CAD,SEK'`
  -> rates EUR 0.94366, CAD 1.4441, SEK 10.5997 (ECB reference, 2026-12-30)
- `curl 'https://api.open-meteo.com/v1/forecast?latitude=51.5072&longitude=-0.1275&current=temperature_2m'`
  -> current.temperature_2m 5.2 C (London)
- `curl 'https://api.domainee.dev/v1/tools/ssl-check?host=github.com'`
  -> data.authorized true, expired false, daysUntilExpiry 86

Limitations: ECB rates are daily reference rates, not intraday spot;
Domainee free tier 500 requests/day/IP; Open-Meteo current temperature is
model-based. No API keys required by any upstream.
