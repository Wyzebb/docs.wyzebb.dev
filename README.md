# Website

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

## Installation

```bash
yarn
```

## Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Versions

- `docs/pvdc/` has the docs for the newest version of PVDC (3.x.x).
- `versioned_docs/version-2.x.x/` has the docs for 2.x.x.
- `src/partials/pvdc-2-to-3.mdx` is the 2.x.x to 3.x.x guide, which is shown in both.

To start docs for a new major version, run `yarn docusaurus docs:version 3.x.x` to save a copy of the current ones, then change the version labels in `docusaurus.config.ts`. Avoid page names like `3.x.x.md`, as Docusaurus removes the `3.` from the address.

## Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.
