# Contributing

Thanks for helping. This guide applies to every repository of the curacaofiles-graphics organisation.

## Ways to help

- **Media mentions.** If a news video or article talks about companies, people or domains in the register, [open a media mention issue](https://github.com/curacaofiles-graphics/curacaofiles_graphics/issues/new?template=media-mention.yml) with the link. That is enough; we will write the summary and timestamps. If you prefer to add it yourself, follow [docs/adding-media-mentions.md](https://github.com/curacaofiles-graphics/curacaofiles_graphics/blob/master/docs/adding-media-mentions.md).
- **Data problems.** If two different people were merged, a country is wrong, or a link is missing, [report a data problem](https://github.com/curacaofiles-graphics/curacaofiles_graphics/issues/new?template=data-problem.yml). Errors in the register itself (a wrong name or date on the source page) must be corrected by the source; we only show what it publishes.
- **Bugs and ideas** for the site: [open a bug report](https://github.com/curacaofiles-graphics/curacaofiles_graphics/issues/new?template=bug.yml) or a pull request.
- **Translations.** Interface strings live in `web/src/locales/`, one file per language. Fixes to existing languages and new languages are welcome; the README explains how to add one.

## Pull requests

1. Fork the repository and create a branch.
2. Set up the project as described in its README (Python 3.11+ for the scraper, Node 22.12+ and pnpm for the viewer).
3. Keep changes focused. Run the tests before you open the pull request:
   - `cd scraper && python -m pytest`
   - `cd web && pnpm test && pnpm exec tsc --noEmit`
4. Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org/) style, for example `fix(web): keep the legend above the map`.
5. Describe what changed and why in the pull request.

## Rules for content

- Show only what the source publishes. Do not add personal data from other places.
- Media mentions are paraphrased claims of the source, never findings of this project. Do not copy long passages of a transcript into summaries.
- Do not name people the source only mentions by initials or describes without a name.
- Be careful and neutral: inclusion in the register does not imply wrongdoing.

## Crawling

The data is committed to the repository, so you do not need to crawl the source to work on the viewer. If you do crawl, keep the defaults (one request at a time, with a pause between requests) and reuse the cache.

## Conduct

Everyone taking part is expected to follow the [code of conduct](CODE_OF_CONDUCT.md).
