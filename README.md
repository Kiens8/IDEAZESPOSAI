# ideazes.com documentation

This repository is the source of **[docs.ideazes.com](https://docs.ideazes.com)** — the public documentation for the ideazes.com POS and the apps that sit beside it.

The site is a [Mintlify](https://mintlify.com) site. Every page is an `.mdx` file in this repository, the navigation lives in `docs.json`, and the deployed site is rebuilt from the default branch whenever a change is pushed.

## What is in here

One folder per app surface, and the pages inside it are grouped by topic:

| Folder | What it documents |
|---|---|
| `pos-app/` | The point-of-sale app the staff use. |
| `site-app/` | The website and the customer portal. |
| `order-app/` | The ordering app. |
| `billing/` | Plans, invoices and the money side of an account. |
| `access-control/` | Roles, permissions and what each of them can reach. |

## Writing a page

A page starts with a front-matter block, which is what the site uses for its title, its description and its position in the navigation:

```mdx
---
title: The page title
description: One sentence, shown wherever the page is listed
---

# The page title

The body of the page.
```

The navigation itself is declared in `docs.json`, not in the pages. When you add a page, add it to `docs.json` too, or the site will not show it.

## Previewing your change

Install the Mintlify CLI once, then run the preview from the root of this repository:

```bash
npm i -g mint
mint dev
```

The preview is served on `http://localhost:3000` and reloads as you edit.

## Publishing

Push to the default branch. The site is rebuilt and published automatically — there is no separate deploy step and nothing to run by hand.

## What belongs here

This repository is public, so it documents the product and nothing else.

A page may name a **route**, because a person integrating with us needs to know what to call. A page may not name the internal files, the internal tenants, the internal credentials or the internal hosts that stand behind it — and it may not ask a reader to go and read something on a server. If a person cannot finish the task from this page alone, the page is not finished.

When something is only relevant to us, it belongs in our own design documentation and not here.
