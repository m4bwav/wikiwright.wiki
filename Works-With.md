# Works with

## everkeep

**Handoff.** [everkeep](https://github.com/m4bwav/everkeep)'s repo check reports `wiki: gap` when a repo has no wiki or one older than the latest release, and hands the repo to wikiwright. wikiwright surveys the repo and its registry, writes the pages, checks every example and pushes the wiki repository.

**Example.** everkeep sweeps ten repos and finds three without a wiki. You run wikiwright on each one, and the next sweep shows them as ok.

**Use both when** you look after many repos: everkeep finds the gaps and wikiwright fills them.

## package-modernize

**Handoff.** A [package-modernize](https://github.com/m4bwav/package-modernize) run ends with a wiki step. Once the new version is on npm or NuGet, wikiwright writes pages against that published version, not against the source tree.

**Use both when** you re-release an old package and its documentation needs to catch up.

## askwright

**Handoff.** wikiwright wrote [askwright](https://github.com/m4bwav/askwright)'s wiki, figures included. If a wiki run needs your call, say which pages to drop from an old wiki, the question fits on an askwright page while the run carries on with the pages that need no decision.

**Use both when** an update to an existing wiki may remove or rename pages people link to.
