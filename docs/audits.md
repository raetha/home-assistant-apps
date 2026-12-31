# Audits

Reviews of the apps and CI. Repeat whenever the owner asks for a full review; record each one below, newest first.

## Checklist for a full review

1. **Open pull requests**, Dependabot's especially (`gh api "repos/raetha/home-assistant-apps/pulls?state=open"`; sessions have the REST API, not GraphQL). Read each diff, check its CI passed (`gh api repos/raetha/home-assistant-apps/commits/<sha>/check-runs`), check a pinned Action's commit is the tag it claims (`git ls-remote https://github.com/<owner>/<action> refs/tags/<tag>`), and squash-merge good ones into `dev` (`gh api -X PUT repos/raetha/home-assistant-apps/pulls/<n>/merge -f merge_method=squash`), never into `main`.
2. **Security alerts:** `gh api "repos/raetha/home-assistant-apps/dependabot/alerts?state=open"`; code scanning and secret scanning alerts can't be read from a session (403), so ask the owner for their titles.
3. **The apps install:** each app's `version` is an image tag that exists (`https://ghcr.io/v2/raetha/ws2m-hub/tags/list` with an anonymous pull token), `image:` has no placeholder but `{arch}`, the lint workflow passes, and an install in the devcontainer starts.
4. **Options match the source project:** every option in `config.yaml` is read by ws2m's `hub/service.sh`, with the same name, and `DOCS.md` and `translations/en.yaml` describe the same set.
5. **Security of the design:** app permissions (`usb`, `services`, host access) are the minimum the hub needs; nothing secret in the docs.
6. **Workflows:** top-level `contents: read`, write permissions only on the jobs that need them, actions pinned to commits, no `${{ }}` inside `run:` scripts, dispatched input validated before use.
7. **Leftovers:** stale docs, options nobody reads.
8. **Record it** below.

## 2026-12-31: full review

With the full review of raetha/wyzesense2mqtt after 4.1.0 (its `docs/audits.md` has the hub's side).

1. **Pull requests and dependencies:** none open, no open issues. Every pin is the tag it claims and the latest release, except one held: `frenck/action-addon-linter` v3.0.0, a new major version of 2026-12-30, until its first patch release. Run here on both apps, it finds nothing. `home-assistant/actions` has newer commits, none of them to `find-addons`.
2. **Security:** no Dependabot alerts; CodeQL run here on the workflows finds nothing; code scanning and secret scanning alerts are the owner's to read. Permissions are still the minimum (`usb`, `mqtt:want`).
3. **Correctness:** both versions are image tags that exist, and every option is one `hub/service.sh` reads. Fixed: "Bring dev along" in `sync.yml` could overwrite something pushed to `dev` while the workflow ran.
4. **Tests and tooling:** the linter and `actionlint` pass. The comment in `lint.yml` claimed that the ruleset requires `CI passed`; it doesn't, for the reason in `docs/development.md`.
5. **Performance:** nothing of its own to measure.
6. **Quality bar** (Home Assistant's app linter): passes, also version 3. Neither app has an icon or logo; proposed to the owner.
7. **Upstream:** the linter's version 3 reads an app's configuration the way Supervisor does, and asks for no change.
8. **Translations:** English only, complete, and the same in both apps.
9. **Documentation:** `CONTRIBUTING.md` added; the rest checked against ws2m's `dev`.
10. **Leftovers:** twelve merged `sync/…` branches from before the workflow deleted them; the first test build after this review removed them.
11. **Design:** fine as it is.
12. **As users run it:** the images are tested in ws2m's CI with a stand-in Supervisor. Not tried: an install on a real Supervisor.
13. **`repo-workflow`:** `CONTRIBUTING.md` was missing; `CLAUDE.md` lacked the rules on draft pull requests and on checking CI after a push. Rulesets, merge settings and `dev`'s protection are as described.

## 2026-12-22: full review

With the full review of raetha/wyzesense2mqtt after 4.0.3 (its `docs/audits.md` has the hub's side).

1. **Pull requests and dependencies:** none open. All three actions are at their latest release or commit; pins checked against their tags.
2. **Security:** alerts are the owner's to read. `sync.yml` checked a dispatched version line by line, so a value with a second line would have passed; it's now checked whole. `mqtt_password` is a `password` option, so Home Assistant hides it. Permissions are the minimum: `usb`, and `mqtt:want`.
3. **Correctness:** the versions are image tags that exist, and every option in both apps is one `hub/service.sh` reads. The two "failed" Lint runs on 2026-12-22 have no jobs: GitHub doesn't run workflows for pull requests the workflow token opens. Not tried: an install on a real Supervisor.
4. **Tests and tooling:** the devcontainer's "Install App" list named folders that don't exist. Fixed.
5. **Performance:** nothing of its own to measure; the images are measured in ws2m.
6. **Quality bar** (Home Assistant's app linter): passes. `mqtt_port` is a `port`, which refuses impossible values.
7. **Upstream:** Supervisor's source, for option types and the watchdog: an app with **Watchdog** on is restarted when its container turns unhealthy, now in `DOCS.md`.
8. **Translations:** English only. Every option has a name and description, the same in both apps.
9. **Documentation:** the option tables, log messages and links checked; the devel app's link to the stable documentation didn't work inside Home Assistant.
10. **Leftovers:** merged `sync/…` branches stayed behind, since GitHub doesn't delete them when the workflow token merges; the sync workflow deletes them.
11. **Design:** fine as it is.
12. **As users run it:** options turned off and numeric passwords arrive intact (tested on the image in ws2m's CI). Remotes couldn't reach a hub that runs as the app, because it published no port: the owner chose to add the `hub_ws_enabled` option and an optional port, for ws2m 4.1.0.
13. **`repo-workflow`:** settings and rulesets are as described in `docs/development.md`; the guide no longer suggests draft pull requests.

## 2026-11-02: move to the shared repository workflow

Not a full review: what was found while moving to `dev`/`main`.

- **Neither app could install ws2m 4.x.** WS2M Hub's version `4.0.1` wasn't an image tag (4.0.1 was published as `v4.0.1`), and WS2M Hub (devel) had `image: "ghcr.io/raetha/ws2m-hub:{version}"`, which Supervisor can't format, with versions (`4.0.1-devel.<date>`) that were never image tags. Fixed: WS2M Hub is set to `v4.0.1` until the next release (ws2m now also tags releases `X.Y.Z`), and the devel app pulls `devel` until ws2m's first test build under the new workflow sets `<version>-dev.<build>`.
- The apps' `usb_dongle` option wasn't read by ws2m 4.x (`hub/service.sh` read `dongle`), so the hub started without a dongle. Fixed by renaming the apps' option to `dongle`, which every ws2m 4.x image reads. Supervisor drops the saved `usb_dongle` and uses the default `auto`, so a device path set there has to be set again.
- The two sync workflows pushed straight to `main`, which the new `main` ruleset refuses; replaced by one `sync.yml` that merges a pull request. Lint actions pinned to commits; Dependabot targets `dev`; `FUNDING.yml` added.
