# curacaofiles-graphics

Open-source tools that turn the public **Casino Secrets** register data from [curacaofiles.com](https://curacaofiles.com/) into an interactive relationship graph and a world map.

**Open the site: [curacaofiles-graphics.github.io/curacaofiles_graphics](https://curacaofiles-graphics.github.io/curacaofiles_graphics/)**

![Graph view of companies, people and their links](https://github.com/curacaofiles-graphics/curacaofiles_graphics/raw/master/docs/images/graph.jpg)

![Map view of people by country, linked to the licensing jurisdiction of their companies](https://github.com/curacaofiles-graphics/curacaofiles_graphics/raw/master/docs/images/map.jpg)

The source site shows one company page at a time. Here the same records form one network: a person who appears in several companies is a single node linked to all of them, companies are linked to their local representative and master licensor, and companies that list the same casino domain are linked to each other.

## What you can do

- Search companies, people, licence numbers and domains.
- Filter people by passport or residence country, and see who they connect to.
- Switch to the map to see where the people behind the companies live and hold passports.
- Open any record's source page, mirror and documents on the source site.
- Read what news videos and articles say about a record, with a link to the exact moment.
- Use it in 28 languages.

## Repositories

| Repository | What it is |
| --- | --- |
| [curacaofiles_graphics](https://github.com/curacaofiles-graphics/curacaofiles_graphics) | The scraper (Python), the graph and map viewer (React + Sigma.js) and the published data |

## Read before use

Being in the Casino Secrets database does not mean that a person, company, domain or other entity did anything illegal or improper. Records may be incomplete, outdated or contain errors from the source systems. Verify identities with company numbers, addresses, domains or licence details before drawing conclusions.

All credit for the investigation and the data goes to [Casino Secrets](https://www.lilithwittmann.de/series/casinosecrets/) and its partners. This project only reorganises what they published.

## In the press

Articles and videos about the Casino Secrets investigation are listed in the [repository README](https://github.com/curacaofiles-graphics/curacaofiles_graphics#in-the-press) and in the site's About box.

## Contribute

- **Know a news video or article about these companies?** [Send us the link](https://github.com/curacaofiles-graphics/curacaofiles_graphics/issues/new?template=media-mention.yml) and we will add it.
- **Found a mistake in how we show the data?** [Report a data problem](https://github.com/curacaofiles-graphics/curacaofiles_graphics/issues/new?template=data-problem.yml).
- **Something broken on the site?** [Report a bug](https://github.com/curacaofiles-graphics/curacaofiles_graphics/issues/new?template=bug.yml).
- Code and translations are welcome as pull requests; see the [contributing guide](https://github.com/curacaofiles-graphics/.github/blob/main/CONTRIBUTING.md).

Code is released under the MIT license. The data belongs to its publishers.
