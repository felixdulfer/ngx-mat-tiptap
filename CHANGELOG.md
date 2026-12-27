## [0.9.2](https://github.com/felixdulfer/ngx-mat-tiptap/compare/v0.9.1...v0.9.2) (2026-12-27)


### Bug Fixes

* **deps:** override vulnerable transitive deps (cross-spawn, basic-ftp, glob, minimatch) ([#44](https://github.com/felixdulfer/ngx-mat-tiptap/issues/44)) ([cf0b864](https://github.com/felixdulfer/ngx-mat-tiptap/commit/cf0b86470cb302111ff8837afec70b7efc66d893)), closes [#43](https://github.com/felixdulfer/ngx-mat-tiptap/issues/43)
* **deps:** pin cross-spawn override to ^7.0.6 to fix Release workflow ([#52](https://github.com/felixdulfer/ngx-mat-tiptap/issues/52)) ([0175967](https://github.com/felixdulfer/ngx-mat-tiptap/commit/0175967a1c66f1082c6b1300dde7ec13df32a661))
* **editor:** remove dead disabledInput input ([#48](https://github.com/felixdulfer/ngx-mat-tiptap/issues/48)) ([a50903c](https://github.com/felixdulfer/ngx-mat-tiptap/commit/a50903c7b8808361ad054b332fbc8a731d8a9110))
* **lib:** deep-compare writeValue, reuse isTiptapContentEmpty, escape cssClass, wire onContainerClick ([#47](https://github.com/felixdulfer/ngx-mat-tiptap/issues/47)) ([1383248](https://github.com/felixdulfer/ngx-mat-tiptap/commit/1383248782f7a6ffd3e770c10402604758816b91))
* **utils:** keep blank line between blocks in generateTextFromTiptap ([2ab1d84](https://github.com/felixdulfer/ngx-mat-tiptap/commit/2ab1d845b462a8337df7f9d89d24e95271e47c40))

## [0.9.1](https://github.com/felixdulfer/ngx-mat-tiptap/compare/v0.9.0...v0.9.1) (2026-11-27)


### Bug Fixes

* **ci:** run release workflow on Node 26 (semantic-release 26 needs >=26.13) ([4c13cf8](https://github.com/felixdulfer/ngx-mat-tiptap/commit/4c13cf80fc372bb36935930ea68c899b567e2234)), closes [#39](https://github.com/felixdulfer/ngx-mat-tiptap/issues/39)
* sync pnpm-lock.yaml with merged [@semantic-release](https://github.com/semantic-release) major bumps ([#40](https://github.com/felixdulfer/ngx-mat-tiptap/issues/40), [#41](https://github.com/felixdulfer/ngx-mat-tiptap/issues/41)) ([d26b107](https://github.com/felixdulfer/ngx-mat-tiptap/commit/d26b107678cbe0bfe68f524ad8946fb5992c2ce0))

# [0.9.0](https://github.com/felixdulfer/ngx-mat-tiptap/compare/v0.8.1...v0.9.0) (2026-11-23)


### Features

* add project-scoped security-audit skill for dependency audits ([282fc1d](https://github.com/felixdulfer/ngx-mat-tiptap/commit/282fc1da53979ec6c31a51a85b06deba818911a6))

## [0.8.1](https://github.com/felixdulfer/ngx-mat-tiptap/compare/v0.8.0...v0.8.1) (2026-11-18)


### Bug Fixes

* **ci:** grant checks/pull-requests write to test workflow ([#34](https://github.com/felixdulfer/ngx-mat-tiptap/issues/34)) ([4175666](https://github.com/felixdulfer/ngx-mat-tiptap/commit/417566663a034c9680d7c16a330e8f594c956da8))

# [0.8.0](https://github.com/felixdulfer/ngx-mat-tiptap/compare/v0.7.6...v0.8.0) (2026-11-18)


### Features

* **demo:** redesign preview page with Material Design 3 ([#33](https://github.com/felixdulfer/ngx-mat-tiptap/issues/33)) ([51bcb1d](https://github.com/felixdulfer/ngx-mat-tiptap/commit/51bcb1ddbb5be6d8a013649bd3caa753fed7fee4))

## [0.7.6](https://github.com/felixdulfer/ngx-mat-tiptap/compare/v0.7.5...v0.7.6) (2026-07-18)


### Bug Fixes

* **ci:** pass base-href via dedicated script to fix demo deploy ([#20](https://github.com/felixdulfer/ngx-mat-tiptap/issues/20)) ([f2c6358](https://github.com/felixdulfer/ngx-mat-tiptap/commit/f2c63580d061afa84925bf7a9b0b12aa5a3be7e9))
