# tommyp.org

There are many websites, this one is mine.

Built with [Astro](https://astro.build), hosted on [Netlify](https://www.netlify.com).

## Setup

Needs Node and pnpm at the versions in `.tool-versions`.

```bash
pnpm install
pnpm dev
```

`make dev` runs `netlify dev` instead, which serves the Netlify function locally too.

The Spotify "Now playing" footer needs these in `.env`:

```
CLIENT_ID=
CLIENT_SECRET=
REFRESH_TOKEN=
```

## Writing

```bash
./scripts/new.sh "Post title"
```

Creates a post with empty frontmatter in `src/content/blog/`, dated tomorrow.

## Scripts

| Command        | Does                                     |
| -------------- | ---------------------------------------- |
| `pnpm dev`     | Dev server                               |
| `pnpm build`   | Type check (`astro check`), tests, build |
| `pnpm preview` | Serve the built site                     |
| `pnpm test`    | Vitest in watch mode                     |

## Layout

- `src/content/blog/`: posts, as Markdown
- `src/pages/`: routes, the RSS feed and generated Open Graph images
- `src/pages/api/spotify.json.ts`: the only on-demand route, rendered by a Netlify function
- `src/lib/`: post helpers and the Spotify client
- `src/components/`, `src/layouts/`: Astro components, with a little vanilla JS for the mobile nav and Now playing
