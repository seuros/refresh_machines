# Changelog

## [0.7.5](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.7.4...refresh_machines/v0.7.5) (2026-12-31)


### Bug Fixes

* **deps:** raise the coalesce-machines floor to 0.8.2 ([02cf497](https://github.com/seuros/refresh_machines/commit/02cf497ff9d73047445198f207811963b3bf383e))
* **deps:** require magnus 0.10 and matryona-machines 0.8 ([44cc2d3](https://github.com/seuros/refresh_machines/commit/44cc2d38aa9b1437ac952e1df3ff6b8dcf30c8b6))

## [0.7.4](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.7.3...refresh_machines/v0.7.4) (2026-11-16)


### Bug Fixes

* accept every age the gem returns ([a09310d](https://github.com/seuros/refresh_machines/commit/a09310d1bed8a0c08e8f78c4e69ad94e459f8fd2))

## [0.7.3](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.7.2...refresh_machines/v0.7.3) (2026-11-16)


### Bug Fixes

* accept every instant the gem returns ([9420a3d](https://github.com/seuros/refresh_machines/commit/9420a3d73340ad8d7d4299325ac616c91c6fd21c))

## [0.7.2](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.7.1...refresh_machines/v0.7.2) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([d8531d6](https://github.com/seuros/refresh_machines/commit/d8531d6f7180c96632fe8f3fe19b914e840371d0))

## [0.7.1](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.7.0...refresh_machines/v0.7.1) (2026-11-16)


### Bug Fixes

* refresher core drops slot indexing for slot references ([f0ebbce](https://github.com/seuros/refresh_machines/commit/f0ebbce39e8414127b8a9ee3718397046ed63b60))

## [0.7.0](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.6.1...refresh_machines/v0.7.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* refresh revalidation reads through symbol_or_fields

### Features

* refresh revalidation reads through symbol_or_fields ([5ea9be7](https://github.com/seuros/refresh_machines/commit/5ea9be7d8a5b652e4a1ba32fddfdc9529f643b91))

## [0.6.1](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.6.0...refresh_machines/v0.6.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.3 and read revalidation with which ([92860cb](https://github.com/seuros/refresh_machines/commit/92860cb8bf82a4159e45c4a0301590c6e185120d))

## [0.6.0](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.5.0...refresh_machines/v0.6.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2: hooks name their field, instant for answered ages, symbols! tables, exact Policy fields

### Features

* adopt matryona-machines 0.2: hooks name their field, instant for answered ages, symbols! tables, exact Policy fields ([c0d3932](https://github.com/seuros/refresh_machines/commit/c0d393265f5f0b0306cc82a8ea31f125346cc776))

## [0.5.0](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.4.0...refresh_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* seal values, native Policy and Stale checks by exact class, clone-then-keep decide/sweep/poll/drain

### Features

* seal values, native Policy and Stale checks by exact class, clone-then-keep decide/sweep/poll/drain ([5a6b1f8](https://github.com/seuros/refresh_machines/commit/5a6b1f8ac6907696939d2ad443836d8336f03365))

## [0.4.0](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.3.0...refresh_machines/v0.4.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* leases, waiter ids and flight ids of a refresher share one sequence, so a handle rebuilt as the wrong kind names nothing. Requires coalesce-machines >= 0.6. Raw lease numbers change; capacity is checked before the sequence.

### Features

* scope ids through periscope-machines and draw leases from the coalescer's sequence; add resumed and issued ([9a9537b](https://github.com/seuros/refresh_machines/commit/9a9537beef8a10e1be244167f4713698dfaa3f1a))

## [0.3.0](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.2.0...refresh_machines/v0.3.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats only when provable, Duration time, Ruby mirrors the core. No compatibility aliases. Requires coalesce-machines >= 0.5. Ruby times are Integer nanoseconds; the Refused alias is gone.

### Features

* Duration instants and spans, Wait names its flight, forget answers Forgetting, Ruby mirrors Decision and Revalidation ([f275b16](https://github.com/seuros/refresh_machines/commit/f275b1663bed9b658d6477a5542886c230946b90))

## [0.2.0](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.1.2...refresh_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* Refresher::drain takes &mut [Notification] and sweep takes &mut [u64] instead of Option slices; RefreshMachines::Notification gains flight_id as its second field. Refused is kept as a deprecated alias of Refusal. Requires coalesce-machines >= 0.4.

### Features

* map leases to flights, carry flight_id in notifications, plain output buffers ([0564a61](https://github.com/seuros/refresh_machines/commit/0564a61d8588cbe390248eab537e67bce7b1a45e))

## [0.1.2](https://github.com/seuros/refresh_machines/compare/refresh_machines/v0.1.1...refresh_machines/v0.1.2) (2026-11-13)


### Features

* scope leases and waiter ids so separate refreshers never share one ([66940fb](https://github.com/seuros/refresh_machines/commit/66940fbca88d4e28e6045ef3ec21c8daf0c1325d))

## [0.1.1](https://github.com/seuros/refresh_machines/compare/refresh_machines-v0.1.0...refresh_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([38f59b3](https://github.com/seuros/refresh_machines/commit/38f59b36131d87ca31a0ad348a9052a62045541d))
