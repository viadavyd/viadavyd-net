# viadavyd.net

Personal website built with Hugo and its own `readme` theme.

## Running

```sh
hugo server -D        # local, http://localhost:1313
hugo --minify         # build into public/
```

Requires Hugo ≥ 0.158 (extended is not needed).

## What to edit where

| What                               | File                                    |
|------------------------------------|-----------------------------------------|
| Name, role, avatar, contacts, links | `data/profile.yaml`                    |
| Projects on the home page          | `data/projects.yaml` (`featured: true`) |
| Skills                             | `data/skills.yaml`                      |
| Short text under the name          | `content/_index.md`                     |
| Long "about me" version            | `content/about.md`                      |
| New post                           | `hugo new blog/my-post.md`              |
| Top menu, tree sections            | `hugo.toml`                             |
| Look                               | `themes/readme/assets/css/main.css`     |

## How it works

- `/` — **README.md** (short version): built by `layouts/index.html` from data, not from this README.
- `/about/` — **ABOUT.md** (long version). Tabs above the text switch between the two, like Default/Long on leerob.com.
- `/blog/` — posts, `/tags/` — tags.
- Left: the site tree; the `##` headings of the open page unfold under it.
- Right: avatar, contacts, links, tags (moves below on narrow screens).
- Theme: follows the system by default; the header button toggles it and remembers the choice.

## Deployment

The simplest options are Cloudflare Pages or Netlify (build: `hugo --minify`, output: `public`),
or GitHub Pages with the official Hugo workflow. Then add a CNAME to the host in the domain's DNS.
