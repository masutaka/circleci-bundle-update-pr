# Changelog

## [v5.2.11](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.10...v5.2.11) - 2027-01-01

### Maintenance :technologist:
- bundle update at 2026-12-01 19:11:26 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/299
- chore: Run dependency updates only on the 16th to reduce PR handling and review costs by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/307
- chore(deps): Bump ruby/setup-ruby from 1.345.0 to 1.349.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/306
- chore: Re-review dependency PRs automatically when their version changes by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/308
- chore: Migrate from Dependabot to Renovate to manage dependency updates in one way across repositories by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/310
- chore: Verify Ruby by hash to avoid releasing the gem with tampered binaries by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/312
- chore: Stagger Renovate schedules across repositories to avoid getting all PRs on the same day by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/313
### Documentation :memo:
- docs: Remove DeepWiki badge that neither renders nor auto-refreshes the wiki by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/305

## [v5.2.10](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.9...v5.2.10) - 2026-12-04

### Maintenance :technologist:
- bundle update at 2026-11-01 19:11:30 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/292
- chore: Introduce actions.lock to pin transitive dependencies to commits by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/294
- chore: Run dependency updates on the 1st and 16th to avoid piling up monthly updates by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/295
- chore(deps): Bump Songmu/tagpr from 1.21.4 to 1.22.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/296
- chore(deps): Bump ruby/setup-ruby from 1.335.0 to 1.336.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/297
- chore(deps): Bump ruby/setup-ruby from 1.336.0 to 1.338.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/298
- chore(deps): Bump actions/create-github-app-token from 3.3.0 to 3.4.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/300
- chore(deps): Bump addressable from 2.9.2 to 2.10.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/303
- chore(deps): Bump rubygems/release-gem from 1.4.1 to 1.5.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/301
- chore(deps): Bump ruby/setup-ruby from 1.338.0 to 1.345.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/302

## [v5.2.9](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.8...v5.2.9) - 2026-11-03

### Maintenance :technologist:
- bundle update at 2026-10-01 19:11:28 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/279
- chore: Remove ghalint and zizmor configs now provided by masutaka/actions by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/283
- docs: Switch to fine-grained PAT, refresh examples, and add Japanese README by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/284
- chore: Grant permissions on the job so that later jobs do not inherit pull-requests: write by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/286
- feat: Review dependency update PRs automatically with Claude to make them easier to check by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/285
- refactor: Follow the secret rename in the reusable workflow by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/287
- feat: Write the dependency update PR review in English by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/288
- chore(deps): Bump ruby/setup-ruby from 1.326.0 to 1.335.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/289
- chore(deps): Bump actions/create-github-app-token from 3.2.0 to 3.3.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/291
- chore(deps): Bump Songmu/tagpr from 1.21.0 to 1.21.4 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/290

## [v5.2.8](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.7...v5.2.8) - 2026-10-03

### Maintenance :technologist:
- Fix two rough edges in the tagpr release flow by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/275
- bundle update at 2026-09-01 19:11:22 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/272
- chore: Remove actionlint config superseded by masutaka/actions by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/277
- chore: Replace deprecated app-id input of create-github-app-token with client-id by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/278
- chore(deps): Bump ruby/setup-ruby from 1.321.0 to 1.326.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/281
- chore(deps): Bump Songmu/tagpr from 1.20.2 to 1.21.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/280

## [v5.2.7](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.6...v5.2.7) - 2026-09-01

### Maintenance :technologist:
- bundle update at 2026-08-01 19:11:16 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/263
- Automate RubyGems release with tagpr + trusted publishing by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/265
- Stop skipped Release runs from cancelling the pending one by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/267
- chore: Label bundle update PRs for release note categorization by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/268
- chore: Consolidate CI into masutaka/actions reusable workflows by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/269
- chore(deps): Bump Songmu/tagpr from 1.20.1 to 1.20.2 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/274
- chore(deps): Bump rubygems/release-gem from 1.4.0 to 1.4.1 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/273

## [v5.2.6](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.5...v5.2.6) - 2026-08-02

- bundle update at 2026-07-01 19:11:28 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/261
- Release for v5.2.6 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/264

## [v5.2.5](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.4...v5.2.5) - 2026-07-04

- bundle update at 2026-06-01 19:11:32 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/258
- Bump faraday from 2.14.2 to 2.14.3 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/260
- Release for v5.2.5 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/262

## [v5.2.4](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.3...v5.2.4) - 2026-06-01

- bundle update at 2026-05-01 19:11:16 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/255
- Bump faraday from 2.14.1 to 2.14.2 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/257
- Release for v5.2.4 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/259

## [v5.2.3](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.2...v5.2.3) - 2026-05-03

- Release for v5.2.2 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/251
- bundle update at 2026-04-01 19:11:12 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/250
- Bump addressable from 2.8.9 to 2.9.0 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/254
- Release for v5.2.3 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/256

## [v5.2.2](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.1...v5.2.2) - 2026-04-04

- bundle update at 2026-03-01 19:11:31 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/245
- Bump json from 2.18.1 to 2.19.2 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/247
- Bump mcp from 0.7.1 to 0.9.2 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/248
- Good-bye CodeRabbit! by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/249

## [v5.2.1](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.2.0...v5.2.1) - 2026-03-01

- bundle update at 2026-02-01 19:11:29 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/239
- Disable dependabot version updates by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/242
- Add `--all` flag to `bundle update` command by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/243
- Bump faraday from 2.14.0 to 2.14.1 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/244
- Release for v5.2.1 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/246

## [v5.2.0](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.11...v5.2.0) - 2026-02-03

- bundle update at 2026-01-01 19:11:04 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/234
- Support Ruby 4.0 and set to the default by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/236
- Release for v5.2.0 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/240

## [v5.1.11](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.10...v5.1.11) - 2026-01-02

- bundle update at 2025-12-01 19:11:19 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/230
- Release for v5.1.11 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/235

## [v5.1.10](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.9...v5.1.10) - 2025-12-07

- bundle update at 2025-11-01 19:11:29 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/224
- Introduce CodeRabbit by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/228
- Update README.md by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/229
- Release for v5.1.10 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/232

## [v5.1.9](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.8...v5.1.9) - 2025-11-01

- bundle update at 2025-10-01 19:11:17 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/222
- Introduce dependabot version updates by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/225
- Release for v5.1.9 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/227

## [v5.1.8](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.7...v5.1.8) - 2025-10-01

- bundle update at 2025-09-01 19:11:31 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/220
- Release for v5.1.8 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/223

## [v5.1.7](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.6...v5.1.7) - 2025-09-01

- bundle update at 2025-08-01 19:11:07 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/217
- Add DeepWiki badge by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/219
- Release for v5.1.7 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/221

## [v5.1.6](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.5...v5.1.6) - 2025-08-02

- bundle update at 2025-07-01 19:11:05 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/214
- Release for v5.1.6 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/218

## [v5.1.5](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.4...v5.1.5) - 2025-07-03

- bundle update at 2025-06-01 19:11:04 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/212
- Remove FOSSA badges by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/215
- Release for v5.1.5 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/216

## [v5.1.4](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.3...v5.1.4) - 2025-06-02

- bundle update at 2025-05-01 19:11:05 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/210
- Release for v5.1.4 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/213

## [v5.1.3](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.2...v5.1.3) - 2025-05-05

- bundle update at 2025-04-01 19:11:20 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/207
- Fix rubocop warnings by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/209
- Release for v5.1.3 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/211

## [v5.1.2](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.1...v5.1.2) - 2025-04-01

- bundle update at 2025-03-01 19:11:15 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/203
- Bump json from 2.10.1 to 2.10.2 by @dependabot[bot] in https://github.com/masutaka/circleci-bundle-update-pr/pull/206
- Release for v5.1.2 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/208

## [v5.1.1](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.1.0...v5.1.1) - 2025-03-05

- bundle update at 2025-02-01 19:11:06 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/201
- Release for v5.1.1 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/204

## [v5.1.0](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.0.10...v5.1.0) - 2025-02-02

- bundle update at 2025-01-01 19:10:45 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/196
- Support Ruby 3.4 and set to the default by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/195
- Forgot to run `$ bundle` by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/199
- Update README.md by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/200
- Release for v5.1.0 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/202

## [v5.0.10](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.0.9...v5.0.10) - 2025-01-01

- bundle update at 2024-12-01 19:11:02 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/193
- Release for v5.0.10 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/197

## [v5.0.9](https://github.com/masutaka/circleci-bundle-update-pr/compare/v5.0.8...v5.0.9) - 2024-12-06

- bundle update at 2024-11-01 19:10:45 JST by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/191
- Release for v5.0.9 by @masutaka in https://github.com/masutaka/circleci-bundle-update-pr/pull/194
