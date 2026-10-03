# Forecasting

Forecasting belongs downstream of governed facts and anomalies. A forecast estimates a future outcome; it must not be presented as an observed fact, a reconciled requirement, or an approved decision.

## Intended contract

A forecasting stage should name its scope, as-of time, horizon, inputs, model or deterministic method, version, uncertainty, validation window, evidence, and failure/abstention behavior. It must respect temporal ordering and avoid training on information that would not have been available at prediction time.

Examples may include delivery-risk or demand forecasts, but the target must be defined precisely. Retail demand, generic time-series, or public anomaly datasets can test methods; they do not validate procurement semantics by themselves.

## Current boundary

The platform stage model defines PREDICT and supports a typed `NoForecasting` neutral mode. The current procurement package does not claim an operational forecasting capability. Forecasting remains future, benchmark-gated work.

## Evaluation questions

- What decision would the forecast inform, and at what horizon?
- Which baseline must it outperform?
- How are uncertainty, calibration, drift, late-arriving data, and missing observations handled?
- Are splits time-safe and reproducible?
- Does the interface distinguish forecast, anomaly, and current state?

## Canonical sources

- [Universal logical-stage semantics](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/universal-stage-semantics.md)
- [Domain-package stage planning](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/domain-package-and-stage-planning.md)
- [Roadmap](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/ROADMAP.md)
- [Public forecasting and anomaly proxies](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/public-datasets.md#5-forecasting-and-anomaly-detection-proxies)
