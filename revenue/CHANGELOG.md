# Changelog

## Unreleased

## 2.17.0 — 2026-11-28

Peers raised to the latest published: `@classytic/mongokit >=3.47.0`, `@classytic/primitives >=0.39.0`, `@classytic/repo-core >=0.39.0`, `@classytic/tax-core >=0.7.0`, `mongoose >=9.13.1`.

- `RefundExceedsCapturedError` (`REFUND_EXCEEDS_CAPTURED`): a refund over the captured amount throws a typed error instead of a bare `ValidationError`. Consumers: match on the code, not the message.
