# Bestie

[README.md](README.md) is the player-facing description, and it's also the description to paste into
CurseForge. Keep development notes out of it. Building, installing, and the in-game test plan are in
[TESTING.md](TESTING.md); product decisions are in [SPEC.md](SPEC.md), the source of truth for
requirements and what's still undecided. Read it first.

The GitHub account and commit setup are in `CLAUDE.local.md` at the repo root (in a worktree, look in
the main checkout's root). It isn't committed.

## Purpose

Bestie broadcasts achievement notifications to specific players, not just guild/party/raid chat.
The motivating scenario: two players play together but often end up on alts in different guilds
(e.g. a guild with a member cap). Standard achievement broadcasts (guild chat, social) don't
reach each other in that case. Bestie lets them keep celebrating each other's achievements
regardless of which character or guild either of them is on, while explicitly not duplicating
Blizzard's own announcement on the rare occasion they *are* in the same guild.

The delivery mechanism (see SPEC.md) is a **Battle.net (BattleTag) whisper** carrying a plain,
human-readable message that mirrors Blizzard's own guild achievement phrasing and includes a
clickable achievement link. It is not the addon-message API (`C_ChatInfo.SendAddonMessage`), which
only works within a shared channel/party/guild and can't cross guild boundaries.

## Working in this repo

There's no lint/test tooling. To load an addon in-game, push a test build with
`scripts/build-addon.ps1`, which installs it into `_retail_/Interface/AddOns/` as `<Addon>-Test`
(folder, `.toc`, and title), then `/reload` in-game. Never link or copy it under the plain addon name:
that's the CurseForge install's folder. Enable one at a time in the game's AddOns list.

- **`Bestie/`** is the v1 addon. Build/install locally with
  `.\scripts\build-addon.ps1 -AddonPath Bestie` (see [scripts/README.md](scripts/README.md)).
  Testing end-to-end needs two Battle.net-friended accounts; the steps are in [TESTING.md](TESTING.md).
  - `.toc` `## Interface` is `120100` (current Retail as of writing). Bump it each WoW patch or
    the addon shows an "out of date" warning.
  - `SavedVariables: BestieDB` is account-wide. `besties[battleTagLower].status` is one of
    `PendingOutgoing` / `PendingIncoming` / `Active` / `Removed`. `Removed` is a soft tombstone, not
    a deleted entry (see SPEC.md's handshake-abuse-boundary requirement). Blocking is tracked
    separately in `blocked[battleTagLower]` so it survives independent of any entry.
  - `Protocol.lua`'s internal handshake/guild-sync traffic is marked with a control-character prefix
    and filtered out of chat via `ChatFrame_AddMessageEventFilter`. Un-marked whispers, i.e.
    achievement notifications, pass through untouched.
  - No vendored libraries; no third-party deps.
- **`spike/BestieSpike/`** is the throwaway addon that proved out SPEC.md's technical unknowns
  before `Bestie/` was built. See [spike/README.md](spike/README.md). Kept for ad hoc testing; it can
  be deleted whenever it's not wanted.
- **`media/icon.png`** is the CurseForge project icon (1254×1254). It doesn't ship; `.pkgmeta`
  ignores `media`.

## Releasing

`.github/workflows/release.yml` is the shared WIKR workflow (the `curseforge-packaging` runbook in
`wow-addons-skill`; don't edit it here). It packages every pushed tag with the BigWigs packager,
following the root [.pkgmeta](.pkgmeta), and uploads to CurseForge. It needs the
`CURSEFORGE_API_TOKEN` repository **Actions** secret and the project ID,
`## X-Curse-Project-ID: 1730974` in `Bestie.toc`.

- **Bestie is in beta.** Until the owner says otherwise, every version and tag must contain `beta`,
  for example `1.0.1-beta1`. The packager picks the CurseForge release type only from the tag name:
  `beta` uploads as **Beta**, and `1.0.1` uploads as a full **Release** to everyone. A pushed tag
  can't be cleanly taken back, so check the name before pushing.
- Bump `## Version` in a PR, then push an annotated tag named for that version:
  `git tag -m "Bestie <ver>" <ver> origin/main`, then `git push origin refs/tags/<ver>`. A lightweight
  tag, or one made by `gh release create`, may not start the workflow.
- The owner reviews the release notes before any tag is pushed. Check the run with
  `gh run list --workflow release.yml` and the file on CurseForge afterwards.
- 1.0.0 was uploaded by hand to create the project and has no git tag, so the first tagged
  release's changelog lists every commit since the repo began. Replace it on CurseForge with the
  release notes.
