# Ecosystem Notes

- Access date: 2026-08-16 (Asia/Shanghai)
- Official repository: https://github.com/deepseek-ai/deepseek-harness
- Ecosystem discovery channel: https://github.com/topics/dsh-plugin
- Community support channel: https://github.com/deepseek-ai/deepseek-harness/discussions

## Official governance and distribution

- The official README directs bug reports and feedback to GitHub Discussions, asks plugin authors to add the `dsh-plugin` topic, and links a Discord community.
- `CONTRIBUTING.md` says the project is early-stage and cannot currently accept external pull requests. It explicitly asks the community to contribute through plugins, guides, discussions, and peer support instead.
- GitHub reports Issues disabled on the official repository. The pull-request REST endpoint returned 404 in this research run, consistent with the stated contribution boundary.
- The repository has no GitHub release or tag at the researched date. The public npm package `@deepseek-ai/dsh` reports `0.1.0-rc.6`, while source manifests at commit `47f943859b` report `0.1.0-rc.5`. Users should treat Git commit and npm package version as separate source states.
- The official source contains 241 package manifests, 233 non-private packages, three in-tree profile bundles, and 39 packages with a browser-client declaration. This is a broad component surface, not a single npm package.

## Changing activity snapshot

GitHub API snapshot on 2026-08-16:

- 126,111 stars, 12,548 forks, and 513 watchers/subscribers;
- 2,406 GitHub Discussions across Announcements, General, Ideas, Polls, Q&A, and `Show Your Plugins!`;
- 22 contributors returned by the contributors endpoint and 12,293 commits in the imported history;
- repository created publicly on 2026-08-13, with the researched commit pushed the same day.

The npm downloads API reported 195,945 downloads for `@deepseek-ai/dsh` from 2026-08-10 through 2026-08-16. These numbers measure attention and package retrieval, not unique active users, compatibility, production deployments, or code quality.

## Verified community samples

The following projects were inspected beyond repository descriptions. Their package manifests declare the DSH bundle contract (`dsh.bundle.patch`) or ship a DSH subpackage:

| Project | Layer extended | Verified contract/evidence | Main risk |
|---|---|---|---|
| [`dsh-TUI`](https://github.com/ccch1mneyyy/dsh-TUI) | Alternative terminal front door/profile | root `package.json` declares `dsh.bundle.patch`; scripts verify upstream contract and patch surface | depends on many `0.1.0-rc.6` internal packages |
| [`dsh-web-ui`](https://github.com/zhu1090093659/dsh-web-ui) | Web panels, skins, Git graph, stats, remote UI | monorepo contains multiple packages with `cordis.patch.yml` and browser injections | broad client coupling and fast-moving UI contracts |
| [`dsh-at-file`](https://github.com/omdsh-dev/dsh-at-file) | Composer `@path` references | root package declares bundle and Web client injection | many optional/wildcard peer contracts complicate compatibility claims |
| [`modlens`](https://github.com/liustack/modlens) | Vision/OCR bridge for text-only models | root package declares bundle and immediate Web client module | external vision CLI becomes another trust/failure boundary |
| [`dsh-market`](https://github.com/dsh-market/dsh-market) | In-app plugin marketplace | package declares bundle, Web client injection, registry validation, compatibility and Web tests | marketplace trust and registry governance are community-owned |
| [`DSH Desktop`](https://github.com/anywhere-labs/deepseek-harness-desktop) | Electron desktop shell and packaged runtime | `dsh-plugin-desktop` declares bundle and pins the official rc.6 package family | large packaged dependency closure and update/supply-chain surface |

Additional npm search results showed community packages for Web auto-open, WeChat article drafting, agent coordination, architecture maps, dead-code analysis, and bridges from other coding-agent project formats.

## Ecosystem mechanism

An installable DSH bundle is an npm/Git package whose manifest points to a `cordis.patch.yml`. `dsh plugin --profile <name> add <package-or-git-spec>` installs it into the profile and adds the patch layer when the declaration is present. A bundle can add or replace Host services, Agent-facing tools and prompt sections, or Web client modules. This is materially broader than a tool-only plugin API.

The cost follows from the same mechanism:

- a source-hosted plugin may execute an npm `prepare` script during installation, and pnpm requires explicit `allowBuilds` approval;
- extensions can run trusted process code outside the Agent sandbox;
- a Web bundle may couple to multiple internal client packages;
- preview-version breakage can cross the Host/Client/remote-contract boundary;
- `dsh-plugin` is a discovery topic, not a curated security or compatibility certification. The topic currently includes unrelated or weakly related repositories.

## Ecosystem assessment

The ecosystem is already real in breadth: alternative surfaces, visual capability, desktop packaging, marketplace/discovery, workflow tools, skins, and interoperability bridges exist as concrete bundles. It is not yet mature in governance. The core project currently routes external work away from pull requests, publishes no stable tag, warns of breaking changes, and delegates discovery/curation to community topics and third-party markets.

The engineering consequence is that a production profile owner must act as a distribution maintainer: pin versions, review bundle patches and lifecycle scripts, maintain an allowlist, test the complete composed tree, and own rollback. Plugin count alone is not a safe selection criterion.
