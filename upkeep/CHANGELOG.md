Workers need this release: it raises the protocol to 10, so the server refuses older workers until they update.

## Jobs

- New `wiki-survey` job. An agent reads one repository whole (its README, `AGENTS.md`, docs, manifests, CI, code with its docstrings, commits, merged pull requests and open issues). It writes the repository's page and topic pages under it, plus a page for each library, platform, spec, tool or device it uses, linked to the source's official docs. Anything it can't find becomes a `> [!TODO]` gap. It runs only on request, never on a schedule, as a survey is a long agent session. Repositories opt in by being tracked for it.
- A survey takes instructions as a head start, such as what changed or where to begin, through `upkeep run wiki-survey --repo owner/name --instructions "..."` or the `run` operation. It still reads the whole repository around them.
- A survey whose agent stops early (such as a dropped connection to OpenCode) or leaves the notes' checks failing is sent back to the same session with the failure to finish, while its time lasts, rather than losing the pages it wrote.
- The `wiki` job checks out the tracked repositories its entries name, up to four, beside the notes. Its agent checks each entry against the code and fills the gaps near it. An entry's instructions give it a head start.
- The `wiki` job files findings about a repository's own code into that repository's page, and fills a `[!TODO]` gap when an entry answers it.
- A change can run a script first, in a clean checkout of each repository, pushing what it changed once the checks pass; an agent takes over only where it fails. A scripted change keeps its prompt's whole first line as the commit subject.
- Every agent job keeps its session on its run, and a run left for you resumes when you answer it in the Inbox.
- Agents offer a change job for work they find beside their task.
- Shepherd fixes rebase GitHub stacks and stop rather than merge a stack into one.

## Dashboard

- The Wiki is a knowledge base of each repository and everything it's built on:
  - Home has a card for each repository with its lede, what it uses and its gap count, then the sources by kind and the latest filings.
  - A repository's page shows its links (GitHub, its page in Upkeep, its docs), its topic pages, and what it uses as cards by kind, each going to that source's page.
  - A source's page lists the repositories that use it.
  - Topic pages sit under their repository or source in the side view, and the open page's headings sit under it.
  - Gaps lists every `> [!TODO]` still open, page by page. Gaps draw as boxes in a page.
  - Search lists the pages it names as you type, then the pages whose text mentions it; `/` goes to it.
  - A tracked repository's page in Upkeep has a Wiki button to its wiki page.
- The wiki's Markdown reads `[[links]]`, frontmatter links and tags. A link without a label reads as its page's title, in pages and in summary lines.
- A change run's page shows its session and where to resume it.
- The command menu keeps page order, without recent picks.
- The runs table keeps its rows while their data is the same, and the scrollbar keeps its room, so pages don't shift as tables load.
- A failure isn't shown as needing you while a heal works on it.

## Server

- Wiki entries keep their instructions (a new `instructions` column), and a new `wiki-survey` command queues a survey of one repository with its instructions.
- Each wiki page's frontmatter links and tags are indexed with it.

## CLI

- `upkeep run` takes `--instructions` for `wiki-survey` with `--repo`.
- The `wiki_add` operation takes `instructions`, and `run` takes `instructions` for `wiki-survey`. `wiki_search`, `wiki_page` and `wiki_add` describe repository pages and topic pages.
- `upkeep open` opens a session another machine has on that machine, through Herdr's list, and says why when it can't.
- Needs you threads point at the machine a waiting session runs on.

## Internals

- `upkeep-git` builds on Bun's own runtime and release, so it runs beyond Arch.
- The app image's build copies the skills the worker bundles.
- Dependency updates: marked-gfm-heading-id 4.1.5, OpenTUI, the fontsource packages, `@timmo001/effect-triage` 0.29.0, and `@timmo001/docs-kit` and the Groundwork packages 0.60.0. Plannotator v0.29.24 and v0.29.26 marked reviewed.

**Full Changelog**: https://github.com/timmo001/upkeep/compare/0.74.0...0.75.0
