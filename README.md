# platonoff.dev

This repository contains my [personal site and blog](https://platonoff.dev). I use Astro to build static HTML and write posts in Markdown or MDX.

## Run locally

Use the Node.js version in [`.node-version`](.node-version). From the repository root, run

```sh
npm ci
npm run dev
```

Open [localhost:4321](http://localhost:4321) or the URL Astro prints if that port is busy.

## Edit the site

- [Homepage](src/pages/index.astro) contains the introduction and selected projects.
- [About](src/pages/about.astro) covers my background and interests.
- [Site settings](src/consts.ts) define the title, description and contact address.

## Write a post

Create `src/content/blog/` if it doesn't exist. Add a Markdown or MDX file there. For example, `src/content/blog/bytecode.md` becomes `/blog/bytecode/`.

```md
---
title: "Reading a bytecode trace"
description: "How my interpreter and virtual machine evaluate the same expression."
pubDate: 2026-12-13
---

What happens when the VM evaluates `1 + 2 * 3`?
```

The [post schema](src/content.config.ts) also accepts `updatedDate` and `heroImage`. Put images in `public/` and use a path such as `/images/trace.png` for `public/images/trace.png`.

The first post makes the Blog link appear in the header. Every post appears on the homepage, in the blog index and in the [RSS feed](https://platonoff.dev/rss.xml). A future date won't hide a draft.

## Check the production build

```sh
npm run build
npm run preview
```

Astro writes the site to `dist/`. If there are no posts yet, the build may warn that the blog collection is empty.

The original theme was based on [Bear Blog](https://github.com/HermanMartinus/bearblog/).
