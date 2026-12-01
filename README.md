# Publish to Plinth

Publish a build folder, or one HTML or Markdown file, from GitHub Actions to
[Plinth](https://github.com/mr0b0t0/plinth) as the next version of an artifact. Each run adds a
version at the same link, so a report, a coverage page or a docs preview stays one URL that always
shows the latest build. You choose who can open it: only you, named email addresses, anyone with a
password, or anyone with the link.

```yaml
- uses: mr0b0t0/plinth-publish@v1
  with:
    path: dist
    token: ${{ secrets.PLINTH_TOKEN }}
    id: k3x9mq2v7d8p4t6w1n5r
```

`k3x9mq2v7d8p4t6w1n5r` stands for your artifact's id. Leave `id` out to create a new private
artifact on the first run.

Make the token on Plinth's Connections page: **New token**, then **Limit to one artifact**. It can
only read that artifact and publish new versions of it. Store it as the `PLINTH_TOKEN` repository
secret. The default instance is `https://plinth.aconite.io`; set `url` to publish to your own.

## A full workflow

```yaml
name: Publish report
on:
  push:
    branches: [main]
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - id: plinth
        uses: mr0b0t0/plinth-publish@v1
        with:
          path: dist
          token: ${{ secrets.PLINTH_TOKEN }}
          id: k3x9mq2v7d8p4t6w1n5r
      - run: echo "Published ${{ steps.plinth.outputs.version-url }}"
```

## What this repository is

This repository exists so the Action can be listed on the GitHub Marketplace, which only lists
actions at the root of a repository. It calls
[`mr0b0t0/plinth/publish`](https://github.com/mr0b0t0/plinth/tree/main/publish), pinned to a
release commit, with the same inputs and outputs. You can use either one.

Every input and output, GitLab CI, cron, pull requests from forks and what viewers see:
[docs/ci.md](https://github.com/mr0b0t0/plinth/blob/main/docs/ci.md).

Issues and pull requests go to [mr0b0t0/plinth](https://github.com/mr0b0t0/plinth). MIT licensed.
