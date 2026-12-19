---
layout: single-file-deck.html
title: Regexplainer
date: 2022-12-10T20:55+02
venue:
  name: NeovimConf 2022
  url: https://www.neovimconf.live/
coverImage: /decks/nvim-regexplainer/cover.png
description: >-
  How and why I built the neovim plugin `nvim-regexplainer`, and what I learned
  from the process: lua, nvim APIs, and more.
icons:
  - rel: icon
    href: /assets/images/favicon.ico?v=2
  - rel: shortcut icon
    href: neovim-mark.svg
stylesheets:
  - href: https://fonts.googleapis.com/css2?family=Overpass&family=Hepta+Slab&family=Fira+Code&family=Noto+Mono&display=swap
  - href: /assets/catppuccin-mocha.css
eleventyComputed:
  copyright: "© {{ (datePublished or page.date) | formatDate(year='numeric') }} Benny Powers."
tags:
  - deck
---

# Regexp<span>lainer</span> {data-slide-tag-name=slidem-slide}

<small> (`h`, `j`, `k`, `l`) </small>

## 👋 {data-slide-tag-name=slidem-slide data-slide-reveal="li"}

- I Have Two Problems
- ```js
  const [, pkg] =
    spec.match(/@patternfly\/pfe-([-\w]+)\/?(.*)/)
  ```

<aside slot="notes">

I'm a developer with two problems:
1. I like to do things with RegExp
2. I don't know how to read RegExp

</aside>

## Atom Expat <svg title="Atom Editor icon"><use href="#atom-icon"></use></svg> {data-slide-tag-name=slidem-slide data-slide-reveal="li,p"}

- 🧰 Hackability 🔌 Plugins 🐿️ TreeSitter
- `atom-regex-railroad` ![screenshot of atom-regex-railroad plugin, showing the 
  plugin graphically illustrating the contents of a regular expression which 
  appears in the main buffer of the editor](atom-regex-railroad.png)

<aside slot="notes">

Atom was my daily driver for years
- I loved it's hackability
- I loved it's web-technologies base
- I loved it's plugin ecosystem
- One of my favourite plugins was atom-regex-railroad
- A graphical representation of your regexp when cursor

</aside>

{data-slide-tag-name=slidem-slide data-slide-reveal="img:not(:first-of-type)"}

![Headline: GitHub's new CEO promises to save Atom post-Microsoft acquisition][oh-no]
![][atom-sunset]
![][atom-servers]

[oh-no]: github-microsoft.png
[atom-sunset]: atom-sunset.png
[atom-servers]: atom-servers.png

## Do _YOU_ know any hackable editors? {data-slide-tag-name=slidem-slide}

{data-slide-tag-name=slidem-slide}

![screenshot of nvim plugin template git repo, cursor hovers on "use this template"][template]

<aside slot="notes">

**NeoVim**: a learning experience.
Used to atom's `vim-mode-plus`
But the userland is *different* from HTML/CSS/JSS

</aside>

[template]: plugin-template.png

## Doing NeoVim {data-slide-tag-name=slidem-slide}

- 🌘 Moon-Oriented Programming 🖥️
- 🐒 Climbing Trees 🌴

<aside slot="notes">

**LUA!**:
No parentheses ever!
Extremely limited syntax!
Super-Imperative!

**Treesitter!**:
Wow, People still LISP, Cool!
lots' of "salami" debugging for queries.
`TSPlayground`
Online Playground.
Occasional Parser bugs (negative lookbehind).
Missing APIs (user queries).

</aside>

[template]: plugin-template.png

## Code Spelunking {data-slide-tag-name=slidem-slide data-slide-reveal="blockquote"}

- Components
  > ⚙️  *What* are we saying?
- Renderers
  > ✍️  *How* are we saying it?
- Buffers
  > 🪟 *Where* are we saying it?

## Components {data-slide-tag-name=slidem-slide data-slide-reveal="pre:not(:first-of-type),img,p:not(:first-of-type)"}

```lua
local cursor_node = ts_utils.get_node_at_cursor()
```
```lua
local cursor_node = ts_utils.get_node_at_cursor()
local regexp_node = do_awful_hacks(cursor_node)
```

![ts-playground][ts-playground]

Everything we need

[ts-playground]: ts-playground.png

<section slot="notes">

- do hacks to cross between host language and regex trees
- there's lots of room for improvement here

</section>

{data-slide-tag-name=slidem-slide data-slide-reveal="pre"}

1. Combine sequential `pattern_character`s
1. Track capture groups and nesting levels
1. Translate control chars / quantifiers
1. Try to handle negative lookbehinds

```json
{
  "regexp_string": "hello d([0-9]|o)lly",
  "components": [{
      "text": "hello d",
      "type": "pattern_character"
    }, {
      "capture_group": 1,
      "depth": 1,
      "text": "([0-9]|o)",
      "type": "anonymous_capturing_group",
      "children": [{
        "text": "[0-9]|o",
        "type": "alternation",
        "children": [{
          "text": "[0-9]",
          "type": "term",
          "children": [{
            "text": "0-9",
            "type": "class_range"
          }],
        }, {
          "text": "o",
          "type": "pattern_character"
        }],
      }],
    }, {
      "text": "lly",
      "type": "pattern_character"
  }]
}
```

## Renderers {data-slide-tag-name=slidem-slide data-slide-reveal="pre:not(:first-of-type)"}

```lua
local M: Renderer = {}










return M
```
```lua
local M: Renderer = {}

function M.set_lines(buffer: Renderer,
                     lines: {string}): {string}
end






return M
```
```lua
local M: Renderer = {}

function M.set_lines(buffer: Renderer,
                     lines: {string}): {string}
end

function M.get_lines(components: {Component},
                     options: Options,
                     state: RendererState): {string}
end

return M
```

## Buffers {data-slide-tag-name=slidem-slide data-slide-reveal="li"}

- ![demo of popup buffer](popup.png)
- ![demo of split buffer](split.png)
- ![demo of debug buffer](debug.png)
- ![demo of scratch buffer](yank.png)

## Constructing a Narrative {data-slide-tag-name=slidem-slide}

{data-slide-tag-name=slidem-slide}

```lua
function M.render(buffer: Buffer,
                  renderer: Renderer,
                  components: {Component},
                  options: Options,
                  state: RendererState)
  local lines = renderer
    .get_lines(components, options, state)
  buffer:init(lines, options, state)
  renderer.set_lines(buffer, lines)
  buffer:after(lines, options, state)
end
```

## Demo Time! {data-slide-tag-name=slidem-slide}

## Contributions Welcome {data-slide-tag-name=slidem-slide data-slide-reveal="li"}

- 💻 Graphic output
- 👀 Negative Lookbehind
- 🔨 Refactoring
- 🥼 Tests

## Thanks {data-slide-tag-name=slidem-slide data-slide-name="credits"}

<section>
<header><h3>Benny Powers</h3></header>
<dl>
  <dt><abbr title="day job">💼</abbr></dt>
  <dd>Principal UX Engineer @ <svg title="Red Hat"><use href="#redhat-icon"></use></svg></dd>

  <dt><abbr title="mastodon">🐘</abbr></dt>
  <dd><a rel="me" href="https://social.bennypowers.dev/@bp">@bp@bennypowers.dev</a></dd>

  <dt><abbr title="github">🐙</abbr></dt>
  <dd><a rel="me" href="https://github.com/bennypowers">github.com/bennypowers</a> </dd>
</dl>
</section>

<link data-helmet rel="stylesheet" href="nvim-regexplainer.css">
<svg data-helmet id="icons" width="0" height="0" aria-hidden="true">
  <defs>
    <g id="atom-icon"><title>Atom</title>
  <defs>
    <linearGradient id="atom-41-a" x1="50%" x2="50%" y1="3.961%" y2="100%">
      <stop offset="0%" stop-color="#FDFDFD"></stop>
      <stop offset="100%" stop-color="#CBCBCB"></stop>
    </linearGradient>
    <linearGradient id="atom-41-b" x1="50%" x2="50%" y1="3.961%" y2="100%">
      <stop offset="0%" stop-color="#B2E198"></stop>
      <stop offset="100%" stop-color="#04A171"></stop>
    </linearGradient>
  </defs>
  <g fill="none">
    <circle cx="128" cy="128" r="127.858" fill="url(#atom-41-a)"></circle>
    <circle cx="127.858" cy="128.142" r="116.907" fill="url(#atom-41-b)"></circle>
    <path fill="#F2F8F6" d="M100.453 110.097a221.783 221.783 0 0 0-3.988 6.382 164.44 164.44 0 0 1-3.684-11.377c3.73-.535 7.695-.957 11.874-1.249a224.886 224.886 0 0 0-4.202 6.244zm103.138 7.475c-4.132-3.967-10.04-7.602-17.558-10.804-14.926-6.356-34.918-10.474-56.295-11.595a234.82 234.82 0 0 0-7.529-.277C138.53 75.415 154.292 65.05 163.472 64.7c1.944-.074 3.576.31 4.854 1.141 4.296 2.792 5.488 11.453 3.189 23.166a4.267 4.267 0 0 0 8.373 1.644c3.953-20.137-1.576-28.497-6.911-31.965-2.785-1.81-6.093-2.655-9.83-2.513-14.12.536-33.904 15.592-51.956 38.803-7.148.247-14.038.864-20.483 1.827a106.106 106.106 0 0 1-1.625-9.522c-1.619-13.344.367-22.816 5.312-25.337.794-.405 1.662-.639 2.654-.713 4.418-.332 10.652 2.637 17.542 8.359a4.267 4.267 0 0 0 5.452-6.565c-8.85-7.35-16.8-10.817-23.633-10.303-2.112.158-4.095.703-5.892 1.62-4.593 2.342-7.732 6.828-9.33 13.331-1.368 5.57-1.562 12.513-.576 20.636.39 3.213.96 6.556 1.695 9.998-5.04 1.062-9.71 2.356-13.897 3.869-18.316 6.616-22.544 15.337-22.866 21.488-.308 5.876 2.7 14.62 18.775 22.91a4.267 4.267 0 0 0 3.911-7.583c-9.247-4.77-14.41-10.193-14.165-14.88.346-6.605 11.417-13.596 30.274-17.535 1.747 6.309 3.99 12.861 6.68 19.505-6.777 12.723-11.722 25.262-14.286 36.416-1.833 7.97-2.369 14.89-1.592 20.567.906 6.63 3.558 11.418 7.881 14.228 2.205 1.433 5.176 2.553 9.079 2.553 5.658 0 13.275-2.357 23.343-9.538a4.267 4.267 0 1 0-4.955-6.948c-9.925 7.08-18.454 9.613-22.816 6.778-4.652-3.023-5.633-12.642-2.624-25.728 1.995-8.678 5.555-18.296 10.383-28.21a220.995 220.995 0 0 0 3.283 6.731c9.717 19.087 21.612 35.694 33.494 46.762 5.984 5.573 11.708 9.497 17.011 11.663 3.218 1.314 6.24 1.971 9.045 1.971 2.596 0 5.008-.563 7.216-1.69 4.43-2.259 7.511-6.52 9.157-12.665 1.41-5.263 1.726-11.827.942-19.512-1.543-15.11-7.253-33.539-16.077-51.891a4.267 4.267 0 0 0-7.69 3.697c8.407 17.485 13.833 34.908 15.278 49.06 1.27 12.447-.78 21.31-5.486 23.71-4.942 2.52-13.756-1.438-23.58-10.588-11.17-10.404-22.43-26.168-31.706-44.388a210.555 210.555 0 0 1-5.851-12.483 210.936 210.936 0 0 1 7.143-11.836 213.301 213.301 0 0 1 7.877-11.333c.7-.01 1.405-.017 2.115-.019 3.664-.012 7.592.09 11.688.305 20.404 1.07 39.368 4.95 53.399 10.925 12.34 5.256 19.534 11.704 19.244 17.25-.246 4.708-5.967 9.575-15.696 13.352a4.267 4.267 0 0 0 3.088 7.955c16.905-6.563 20.821-14.967 21.13-20.861.27-5.151-2.04-10.111-6.865-14.743v.001z"></path>
    <path fill="#F1F8F3" d="M119.194 129.133c0 5.153 4.174 9.33 9.323 9.33s9.323-4.177 9.323-9.33c0-5.154-4.174-9.331-9.323-9.331s-9.323 4.177-9.323 9.33"></path>
  </g></g>
    <g id="redhat-icon"><title>Red Hat</title>
  <path fill="#e00" d="M128 84c12.5 0 30.6-2.6 30.6-17.5a19.53 19.53 0 0 0-.3-3.4l-7.4-32.4c-1.7-7.1-3.2-10.4-15.7-16.6C125.5 9.1 104.4 1 98.1 1c-5.9 0-7.6 7.5-14.5 7.5-6.7 0-11.6-5.6-17.9-5.6-6 0-9.9 4.1-12.9 12.5 0 0-8.4 23.7-9.5 27.2a6.15 6.15 0 0 0-.2 1.9C43 53.7 79.3 83.9 128 84m32.5-11.4c1.7 8.2 1.7 9.1 1.7 10.1 0 14-15.7 21.8-36.4 21.8-46.8 0-87.7-27.4-87.7-45.5a18.35 18.35 0 0 1 1.5-7.3C22.8 52.5 1 55.5 1 74.7 1 106.2 75.6 145 134.6 145c45.3 0 56.7-20.5 56.7-36.7 0-12.7-11-27.1-30.8-35.7"/>
  <path d="M160.5 72.6c1.7 8.2 1.7 9.1 1.7 10.1 0 14-15.7 21.8-36.4 21.8-46.8 0-87.7-27.4-87.7-45.5a18.35 18.35 0 0 1 1.5-7.3l3.7-9.1a6.15 6.15 0 0 0-.2 1.9c0 9.2 36.3 39.4 84.9 39.4 12.5 0 30.6-2.6 30.6-17.5a19.53 19.53 0 0 0-.3-3.4Z"/></g>
  </defs>
</svg>
