# Changelog

## [0.1.6](https://github.com/Project-Colony/Artemis/compare/v0.1.5...v0.1.6) (2027-01-01)


### Fixes

* **deps:** bump smallvec from 1.16.6 to 1.16.8 ([#59](https://github.com/Project-Colony/Artemis/issues/59)) ([4128734](https://github.com/Project-Colony/Artemis/commit/41287340de1ec3fe8094f5a51659701f5664718d))
* **deps:** bump the cargo-minor group with 10 updates ([#55](https://github.com/Project-Colony/Artemis/issues/55)) ([5a4befb](https://github.com/Project-Colony/Artemis/commit/5a4befb2096c1ecef45c8aada359ebb4684ee4af))
* **deps:** bump zbus_macros from 5.19.2 to 5.19.3 ([#57](https://github.com/Project-Colony/Artemis/issues/57)) ([4ce11d9](https://github.com/Project-Colony/Artemis/commit/4ce11d96b92b618d59b26e94544aab43d0211e43))

## [0.1.5](https://github.com/Project-Colony/Artemis/compare/v0.1.4...v0.1.5) (2026-12-31)


### Fixes

* **deps:** update the dependencies ([#52](https://github.com/Project-Colony/Artemis/issues/52)) ([25a5270](https://github.com/Project-Colony/Artemis/commit/25a52701d1d14686be28a875675dfa629b69ee0c))

## [0.1.4](https://github.com/Project-Colony/Artemis/compare/v0.1.3...v0.1.4) (2026-12-25)


### Fixes

* **deps:** bump the cargo-minor group across 1 directory with 72 updates ([#51](https://github.com/Project-Colony/Artemis/issues/51)) ([f22b904](https://github.com/Project-Colony/Artemis/commit/f22b9041bf2b438b8757eea52189ee1ab3bb2333))
* **deps:** update rustls to 0.23.49 and keep the ring provider ([#47](https://github.com/Project-Colony/Artemis/issues/47)) ([b16420c](https://github.com/Project-Colony/Artemis/commit/b16420cfb97d75535714183d7b0efd518b10bc95))

## [0.1.3](https://github.com/Project-Colony/Artemis/compare/v0.1.2...v0.1.3) (2026-12-04)


### Fixes

* **deps:** bump allocator-api2 from 0.2.21 to 0.2.22 ([#40](https://github.com/Project-Colony/Artemis/issues/40)) ([9d2451e](https://github.com/Project-Colony/Artemis/commit/9d2451ef7c543d51b835969023fdc5cc4cc44f89))
* **deps:** bump the cargo-minor group with 8 updates ([#42](https://github.com/Project-Colony/Artemis/issues/42)) ([7785522](https://github.com/Project-Colony/Artemis/commit/7785522ec06c791d7fa46d7dc70acdaa3c3ad96f))

## [0.1.2](https://github.com/Project-Colony/Artemis/compare/v0.1.1...v0.1.2) (2026-11-09)


### Fixes

* **deps:** update dependencies and fix the open security advisories ([#32](https://github.com/Project-Colony/Artemis/issues/32)) ([86c8a9a](https://github.com/Project-Colony/Artemis/commit/86c8a9aca2baba79fe49abee9c8b57fbfd5ed6a9))

## [0.1.1](https://github.com/Project-Colony/Artemis/compare/v0.1.0...v0.1.1) (2026-10-14)


### Fixes

* **client:** cut reply previews on character boundaries ([#14](https://github.com/Project-Colony/Artemis/issues/14)) ([031597b](https://github.com/Project-Colony/Artemis/commit/031597b230053d8a8fc83459d1e9461def6efc99))
* make sign-in, encrypted direct messages, reconnection and server features work end to end ([#22](https://github.com/Project-Colony/Artemis/issues/22)) ([3b7b72d](https://github.com/Project-Colony/Artemis/commit/3b7b72dd33a88a2644e732e8b1beb5e5750c78cc))
* **relay:** bound unauthenticated sockets, frame sizes and event rates ([#20](https://github.com/Project-Colony/Artemis/issues/20)) ([e3f1721](https://github.com/Project-Colony/Artemis/commit/e3f1721a3ca4103e668e033ef5036d3441c9fd51))
* **relay:** check server membership on every channel request ([#17](https://github.com/Project-Colony/Artemis/issues/17)) ([2f073be](https://github.com/Project-Colony/Artemis/commit/2f073be8e4fb934791416eb9def5cd6d0c631804))
* **relay:** give each socket its own bounded send queue ([#19](https://github.com/Project-Colony/Artemis/issues/19)) ([5b33f7d](https://github.com/Project-Colony/Artemis/commit/5b33f7dcfa66b473edbce3bf767911474e23feda))
* **relay:** load .env and refuse missing or unsafe configuration ([#16](https://github.com/Project-Colony/Artemis/issues/16)) ([a38115b](https://github.com/Project-Colony/Artemis/commit/a38115b047fe5e36dad424846730deaab315662a))
* **relay:** record applied migrations so the relay restarts on an existing database ([#15](https://github.com/Project-Colony/Artemis/issues/15)) ([1d24541](https://github.com/Project-Colony/Artemis/commit/1d245414e95b339df1f02d2858526980c4fa9949))
* **relay:** send server events only to that server's members ([#18](https://github.com/Project-Colony/Artemis/issues/18)) ([ecd8ff2](https://github.com/Project-Colony/Artemis/commit/ecd8ff2a7bc2d6b609b70050ed5cd322084cba90))
* **relay:** validate input sizes and broadcast only what was stored ([#21](https://github.com/Project-Colony/Artemis/issues/21)) ([ed7d74e](https://github.com/Project-Colony/Artemis/commit/ed7d74e50e2b7329296db81c2e7285d93a15c3f2))
