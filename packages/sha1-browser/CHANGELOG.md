# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [6.0.1](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v6.0.0...v6.0.1) (2026-12-15)


### Bug Fixes

* let Node and Deno import the packages again ([#924](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/924)) ([1e44e50](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/1e44e50488bffaeeda2013fac6964d146b01c5d7)), closes [#923](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/923)





# [6.0.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v5.2.0...v6.0.0) (2026-12-08)


### Bug Fixes

* pin @aws-sdk/types & tslib to minor ([#809](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/809)) ([496bfd4](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/496bfd42bebe07027391103ee8367f9c0aa25993))


* chore(deps)!: upgrade @smithy/util-utf8 to ^4.5.2 ([6b39416](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/6b39416fb0f60a67733a1ff98e1b65581c0cb995)), closes [#884](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/884)


### Reverts

* upgrade @smithy/util-utf8 to ^4.5.2 ([#898](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/898)) ([c31d27c](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/c31d27cac6a6e6be1d6bcd55c03e3a6f6dfc80cc))


### BREAKING CHANGES

* @smithy/util-utf8 v4 raises its Node.js engine floor to
>=18.0.0. Because these packages take it as a (transitive) dependency,
consumers running Node.js 16 or earlier are no longer supported and must
upgrade their runtime. This requires a major version bump (5.x -> 6.0.0).





# [5.2.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v5.1.0...v5.2.0) (2023-10-16)

### Features

- support ESM artifacts in all packages ([#752](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/752)) ([e930ffb](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/e930ffba5cfef66dd242049e7d514ced232c1e3b))

# [5.1.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v5.0.0...v5.1.0) (2023-09-22)

### Bug Fixes

- Update tsc to 2.x ([#735](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/735)) ([782e0de](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/782e0de9f5fef41f694130580a69d940894b6b8c))

### Features

- Use @smithy/util-utf8 ([#730](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/730)) ([00fb851](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/00fb851ca3559d5a1f370f9256814de1210826b8)), closes [#699](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/699)

# [5.0.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v4.0.1...v5.0.0) (2023-07-13)

- feat!: drop support for IE 11 (#629) ([6c49fb6](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/6c49fb6c1b1f18bbff02dbd77a37a21bdb40c959)), closes [#629](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/629)

### BREAKING CHANGES

- Remove support for IE11

Co-authored-by: texastony <5892063+texastony@users.noreply.github.com>

# [4.0.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v3.0.0...v4.0.0) (2023-02-20)

**Note:** Version bump only for package @aws-crypto/sha1-browser

# [3.0.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v2.0.2...v3.0.0) (2023-01-12)

- feat!: replace Hash implementations with Checksum interface (#492) ([da43dc0](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/da43dc0fdf669d9ebb5bfb1b1f7c79e46c4aaae1)), closes [#492](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/492)

### BREAKING CHANGES

- All classes that implemented `Hash` now implement `Checksum`.

## [2.0.2](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v2.0.1...v2.0.2) (2022-09-07)

### Bug Fixes

- **#337:** update @aws-sdk/types ([#373](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/373)) ([b26a811](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/b26a811a392f5209c7ec7e57251500d4d78f97ff)), closes [#337](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/337)

# [2.0.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v1.2.2...v2.0.0) (2021-10-25)

**Note:** Version bump only for package @aws-crypto/sha1-browser

# [1.2.0](https://github.com/aws/aws-sdk-js-crypto-helpers/compare/v1.1.1...v1.2.0) (2021-09-17)

### Bug Fixes

- Adding ie11-detection dependency to sha1-browser ([#213](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/213)) ([138750d](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/138750d96385b8cc479b6f54c500ee1b5380648c))

### Features

- Add SHA1 ([#208](https://github.com/aws/aws-sdk-js-crypto-helpers/issues/208)) ([45c50ff](https://github.com/aws/aws-sdk-js-crypto-helpers/commit/45c50ffa3acc9e3bf4039ab59a0102e4d40455ec))
