<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `wikiwright.py` 1.8.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`preflight`](#preflight) | wiki feature, wiki repository, placeholder, clone |
| [`check`](#check) | lint a wiki working copy |
| [`hook`](#hook) | install a pre-push hook in a wiki clone that runs check |
| [`live`](#live) | check the published pages |
| [`outputs`](#outputs) | every output a page shows appears in the verify output |
| [`commands`](#commands) | the commands the pages show against the tool's own help; --write saves that help as a page |
| [`snippets`](#snippets) | every code block a page shows is in the verification program |
| [`unbs`](#unbs) | replace &lt;BS> placeholders with backslashes |
| [`diffout`](#diffout) | compare two runs of a verification script, section by section |
| [`cachecheck`](#cachecheck) | the installed plugin cache against the source, by SHA-256 |
| [`releasecheck`](#releasecheck) | version fields, CHANGELOG entry and a test run before tagging |
| [`registry`](#registry) | a compact registry survey of an npm or NuGet package |
| [`scaffold`](#scaffold) | write the verification script, filled in and cut to the sections needed |

## preflight

Wiki feature, wiki repository, placeholder, clone

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py preflight [-h] [--enable] [--wait WAIT] [--clone CLONE]
                               [--kind {github,gitea,forgejo,gitlab,azure}] [--seed]
                               repo

positional arguments:
  repo                  OWNER/REPO (GitHub), a remote URL, or a clone

options:
  -h, --help            show this help message and exit
  --enable              switch the wiki feature on when it is off
  --wait WAIT           seconds to keep re-checking ls-remote (default 60 after --enable)
  --clone CLONE         clone the wiki repository here (a sibling <clone>.wiki)
  --kind {github,gitea,forgejo,gitlab,azure}
                        the host's kind, when neither its name nor its API tells
  --seed                Gitea and Forgejo: create the wiki with a first page through the API
                        (needs WIKIWRIGHT_TOKEN)
```

</details>

## check

Lint a wiki working copy

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py check [-h] [--max-lines MAX_LINES] [--max-examples MAX_EXAMPLES]
                           [--version VERSION] [--partial]
                           [--host {github,gitea,forgejo,gitlab,azure}]
                           dir

positional arguments:
  dir                   the wiki's working copy

options:
  -h, --help            show this help message and exit
  --max-lines MAX_LINES
                        warn past this many non-blank lines (default 250)
  --max-examples MAX_EXAMPLES
                        warn past this many images or players on one page (default 15)
  --version VERSION     the package version the footer must name
  --partial             a draft of some pages: no sidebar or footer required
  --host {github,gitea,forgejo,gitlab,azure}
                        the host's rules: navigation files, wikilinks, anchors, file names
                        (default github)
```

</details>

## hook

Install a pre-push hook in a wiki clone that runs check

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py hook [-h] [--full] [--remove] dir

positional arguments:
  dir         the wiki's working copy

options:
  -h, --help  show this help message and exit
  --full      run the full check (sidebar, footer), not --partial
  --remove    remove our hook
```

</details>

## live

Check the published pages

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py live [-h] [--kind {github,gitea,forgejo,gitlab,azure}] [--no-anchors]
                          [--no-images]
                          repo dir

positional arguments:
  repo                  OWNER/REPO (GitHub) or the repository's URL on another host
  dir                   the working copy (for the page list, sidebar and footer)

options:
  -h, --help            show this help message and exit
  --kind {github,gitea,forgejo,gitlab,azure}
                        the host's kind, when neither its name nor its API tells
  --no-anchors          skip the anchor check (every Page#anchor link's heading id on the rendered
                        page)
  --no-images           skip the image check (every image a page embeds is served; github.com
                        only)
```

</details>

## outputs

Every output a page shows appears in the verify output

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py outputs [-h] [--address ADDRESS] [--node NODE] dir verify [verify ...]

positional arguments:
  dir                the wiki working copy (or a folder of draft pages)
  verify             the verification script's saved output (one or more files)

options:
  -h, --help         show this help message and exit
  --address ADDRESS  the address pages show in place of the fixture's http://127.0.0.1:<port>
                     (default https://example.com; pass '' for none)
  --node NODE        the Node major every output ran on (default: read from each output's 'Node
                     vN' line); a block after <!-- outputs: node>=22 --> is checked only against
                     outputs in its range
```

</details>

## commands

The commands the pages show against the tool's own help; --write saves that help as a page

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py commands DIR [--write] [--page FILE] [--version X] [--name NAME] [--alias NAME] [--options] -- COMMAND...

Compare the commands on the pages with what COMMAND --help says, or save that help as a page.
Nothing but --help is run.

positional arguments:
  dir                the wiki working copy

options:
  -h, --help         show this help message and exit
  --write            save the help as a page (default name Command-List.md)
  --page PAGE        the page --write saves (one per tool)
  --version VERSION  the version the saved page names
  --name NAME        how the pages call the tool (default: the script's file name)
  --alias ALIAS      another name for it on the pages, such as TW; repeatable
  --options          list the options no page names instead of counting them

example: wikiwright.py commands ../tool.wiki --write --version 1.4.0 -- python scripts/tool.py
```

</details>

## snippets

Every code block a page shows is in the verification program

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py snippets [-h] dir programs [programs ...]

Every csharp, fsharp, js, ts, python, PowerShell and shell block on the pages must appear in the
program files as a run of lines, compared stripped, without blank lines or output-value comments.
Shell blocks that only run commands (dotnet add package X) are counted, not checked. Put <!--
snippets: skip (reason) --> on the line before a block no program can hold.

positional arguments:
  dir         the wiki working copy (or a folder of draft pages)
  programs    the verification program (one or more files)

options:
  -h, --help  show this help message and exit
```

</details>

## unbs

Replace &lt;BS> placeholders with backslashes

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py unbs [-h] files [files ...]

positional arguments:
  files       pages to rewrite in place

options:
  -h, --help  show this help message and exit
```

</details>

## diffout

Compare two runs of a verification script, section by section

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py diffout [-h] [--skip SKIP] [--mask MASK] [--context CONTEXT] [--save SAVE]
                             [--keep-paths] [--keep-node]
                             old new

positional arguments:
  old                the saved output (the repository's *-wiki-verify.out.txt)
  new                this run's output

options:
  -h, --help         show this help message and exit
  --skip SKIP        leave out sections whose label matches this regex
  --mask MASK        replace text matching this regex with <masked>
  --context CONTEXT  unchanged lines around each change (default 1)
  --save SAVE        write the normalised new output here (ports as <port>; the new output's
                     folder, the temp folder and the home folder as <scratch>, <temp>, <home>)
  --keep-paths       leave local paths as they are
  --keep-node        compare 'shell node: vN' lines too (by default they are counted per output
                     and masked)
```

</details>

## cachecheck

The installed plugin cache against the source, by SHA-256

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py cachecheck [-h] [--source SOURCE] [--cache CACHE]

options:
  -h, --help       show this help message and exit
  --source SOURCE  the plugin's source repository (default: the one holding this script)
  --cache CACHE    the installed copy (default: installPath of wikiwright@* in
                   ~/.claude/plugins/installed_plugins.json)
```

</details>

## releasecheck

Version fields, CHANGELOG entry and a test run before tagging

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py releasecheck [-h] [--root ROOT] release

positional arguments:
  release      the version about to be tagged, X.Y.Z

options:
  -h, --help   show this help message and exit
  --root ROOT  the plugin's repository (default: the one holding this script)
```

</details>

## registry

A compact registry survey of an npm or NuGet package

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py registry [-h] [--nuget | --npm] [--version VERSION] [--limit LIMIT]
                              [--no-nupkg] [--json]
                              name

positional arguments:
  name               the package name (npm) or id (NuGet)

options:
  -h, --help         show this help message and exit
  --nuget            read nuget.org
  --npm              read registry.npmjs.org
  --version VERSION  the version whose package to describe (default: latest)
  --limit LIMIT      show the newest N versions (default 40; 0 shows all)
  --no-nupkg         NuGet: skip downloading the .nupkg
  --json             print the full structured survey as JSON
```

</details>

## scaffold

Write the verification script, filled in and cut to the sections needed

<details><summary>Usage and options</summary>

```text
usage: wikiwright.py scaffold [-h] [--bin] [--requests] [--namespace NAMESPACE] [--type TYPE]
                              [--children TFMS] [--fsharp] [--tool ID:COMMAND] [--by-host]
                              [--files] [--golden OLD_VERSION] [-o OUTPUT] [--force]
                              {npm,nuget} package version

positional arguments:
  {npm,nuget}           the template (npm or nuget)
  package               the package name (npm) or id (NuGet)
  version               the published version the wiki describes

options:
  -h, --help            show this help message and exit
  --bin                 the package has a bin: keep cli(), term() and the help case
  --requests            npm: keep the local fixture server; nuget: keep the stand-in proxy and the
                        gate (implies --children)
  --namespace NAMESPACE
                        nuget: the namespace the examples use
  --type TYPE           nuget: a public type of the package (its assembly is the one reported)
  --children TFMS       nuget: run the pages' examples as whole programs in child apps on net10.0
                        and these frameworks (comma-separated: net48,net8.0; '' for net10.0 alone)
  --fsharp              nuget: keep Fsi() and, with --requests, the F# gate
  --tool ID:COMMAND     nuget: keep the dotnet tool section (install into scratch, list,
                        uninstall, Term())
  --by-host             keep the by-host-name section, switched on (implies --requests); copies
                        host-fixture.mjs
  --files               keep the files-on-disk section; copies file-tree.mjs
  --golden OLD_VERSION  keep the golden replay of capture-OLD_VERSION.cjs
  -o, --output OUTPUT   the script to write (default ./wiki-verify.mjs, or ./wiki-verify.cs for
                        nuget)
  --force               overwrite the script and the kits when they exist
```

</details>
