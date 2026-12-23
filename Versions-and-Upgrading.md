Every release has a tag `vX.Y.Z` and a GitHub Release whose notes are its changelog entry. The full record, with the reason for each change, is the [skill's changelog](https://github.com/m4bwav/wikiwright/blob/master/skills/wikiwright/CHANGELOG.md). Dates are the GitHub Release dates in UTC.

## Releases

| Version | Released | What it added |
|---|---|---|
| 1.8.0 | 2026-12-23 | the guide the agent loads at every use went from 28 KB to 13 KB; the details are on reference pages it opens when a step needs them |
| 1.7.3 | 2026-12-22 | `commands` reads tools whose command group has a name of its own (`COMMAND ...`); `check` no longer takes a sound file that a sentence only names for a broken player |
| 1.7.2 | 2026-12-22 | `commands` without `--version` accepts a saved list under the version it names; `releasecheck` reads the root `plugin.json` too |
| 1.7.1 | 2026-12-22 | `commands` also reads a command list that a tool prints in its own description, and warns about paths of your computer on the saved page |
| 1.7.0 | 2026-12-22 | `commands` compares the pages with the tool's own `--help`, and `--write` saves that help as a page |
| 1.6.0 | 2026-12-22 | `check` errors on table rows that lose their last cells. The pre-push hook runs `check`, so a push that went through before can be refused: put a backslash before the pipe |
| 1.5.0 | 2026-12-21 | `check` and `live` look at embedded pictures (`--no-images` skips that); a reference for plugins and tools that no registry carries |
| 1.4.0 | 2026-12-20 | on gallery pages, `check` errors on an item without a description or a recipe |
| 1.3.0 | 2026-12-19 | `check` errors on audio file links, media tags and MP4 links that are not user attachments, and warns on long pages (`--max-lines`, `--max-examples`); the audio rule (MP4 with a video that highlights each part as it plays) and the page-length rule of thumb |
| 1.0.0-1.2.0 | 2026-11-09 to 2026-12-06 | see the [changelog](https://github.com/m4bwav/wikiwright/blob/master/skills/wikiwright/CHANGELOG.md): the pre-push `hook`, linked images checked as files, the prerequisites page set |
| 0.9.4 | 2026-10-27 | `=== label` section markers work without the closing `===` (issue #10) |
| 0.9.3 | 2026-10-27 | explicit `=== label ===` transcript sections keep payload Markdown headings intact; tag-archive verification, persistent scratch and process-ownership lessons; research refreshed |
| 0.9.2 | 2026-10-05 | root plugin manifest for Copilot CLI and catalog intake |
| 0.9.1 | 2026-10-03 | directory metadata, pinned launchers and documentation fixes |
| 0.9.0 | 2026-10-01 | `scaffold nuget` and the NuGet template in sections; references split by package kind, so a run reads only the files its package's traits need; the command-line tool page set, tested; guidance for packages that run an external program or whose output depends on time; `check` no longer calls a sentence-case heading of proper nouns Title Case |
| 0.8.0 | 2026-09-30 | `scaffold npm`; the npm template replays both golden capture formats and compiles TypeScript snippets; the F# gate runs for real; `registry` prints last week's downloads per version |
| 0.7.2 | 2026-09-30 | `check` fails a first heading that repeats the page title GitHub prints |
| 0.7.1 | 2026-09-30 | the npm template holds each page example as text and runs it, so `snippets` can check npm wikis; update mode prints the version of every tool a page names |
| 0.7.0 | 2026-09-29 | `registry` and `snippets`; `live` checks every anchor link; a NuGet route for packages that make requests (a stand-in proxy, its gate, child apps per framework) |
| 0.6.0 | 2026-09-29 | the file-tree kit for packages that write files; Forgejo's anchor rules, from the first real wiki on another host; `diffout` counts `shell node:` lines |
| 0.5.0 | 2026-09-29 | `cachecheck`, `releasecheck`, the eval suite driver and the host-fixture kit; `preflight`, `check` and `live` learn Gitea, Forgejo, GitLab and Azure DevOps |
| 0.4.0 | 2026-09-29 | `diffout`; the npm template reruns itself on the oldest Node in `engines`; serving fixtures under real host names |
| 0.3.0 | 2026-09-28 | `outputs` reads the forms NuGet wikis use (values in comments, an output block right after its code); adopting a wiki whose verification output was never saved |
| 0.2.0 | 2026-09-28 | `outputs`; `check --partial`; `preflight` reports that switching the feature on does not create the wiki repository; golden captures feed Versions and upgrading |
| 0.1.0 | 2026-09-28 | the skill's eight steps and the helper's `preflight`, `check`, `live` and `unbs` |

The current version is 1.8.0, tag `v1.8.0` at `5e02fd3`. The installation transcripts below remain the
0.9.0 recordings from 2026-10-03.

## From 0.9.3 to 0.9.4

Nothing to change. Recordings whose case headers are `=== label` with no closing `===` now split by case;
before, diffout ignored them and split on any `##` headings in the output. On editwright's 57-case
recordings the count went from 8 sections to 58 (57 cases and the preamble).

## From 0.9.2 to 0.9.3

Legacy `## label` transcripts keep their behavior. If a command prints Markdown, switch the verifier's
case headers to `=== label ===` throughout the recording. diffout then leaves payload headings inside
their case. No new runtime dependencies or CLI options are required.

## What can break after an upgrade

- **`check` is stricter.** 0.7.2 made a first heading that repeats the page title an error, so a wiki that passed before can fail. Delete the heading and start the page with its first paragraph. Five earlier wikis were fixed the same way when it shipped.
- **`snippets` and older npm scripts.** A verification script saved before 0.7.1 runs its cases as its own code, so `snippets` finds few of the page's blocks in it. The skill moves each case into `snippet()` the next time it updates that wiki.
- **Python.** Every release so far needs Python 3.9 or later.

## Updating each install

Claude Code, from the marketplace:

<!-- outputs: skip (run by hand on 2026-10-03 in a scratch CLAUDE_CONFIG_DIR) -->
```console
$ claude plugin marketplace update wikiwright
Updating marketplace: wikiwright...Refreshing marketplace cache (timeout: 120s)…
✔ Successfully updated marketplace: wikiwright
$ claude plugin update wikiwright@wikiwright
Checking for updates for plugin "wikiwright@wikiwright"…
✔ wikiwright is already at the latest version (0.9.0).
```

`claude plugin update` compares version numbers. If you install from a local clone whose files changed without a version bump, it keeps the old copy: uninstall and install again, and confirm with `python skills/wikiwright/scripts/wikiwright.py cachecheck`. A Claude Code session also keeps the `SKILL.md` it read when it started, so start a new session after updating.

`gh skill`: `gh skill update wikiwright` compares the tree SHA that `gh skill install` wrote into the frontmatter with the repository (not tested for this wiki).

A copied folder: `git pull` in your clone and copy `skills/wikiwright` again. A link needs only the pull.
