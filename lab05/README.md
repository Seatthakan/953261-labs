# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | _Seatthakan Sangkla_ |
| **Nickname** | _Munic_ |
| **Student ID** | _692115043_ |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` (and `?category=drink`) | `menu.ejs` | `title`, `items` |
| `/menu/:id` | `item.ejs` | `title`, `item` |
| `/about` | `about.ejs` | `title`, `shop` |
| any other address (404) | `404.ejs` | `title` |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between `<% %>`, `<%= %>` and `<%- %>`? Why do we use partials?_

`<%= %>` shows a value on the page, for example `<%= shop.name %>`. `<% %>` runs code like a loop or an if and shows nothing. `<%- %>` is only for `include`, because it puts the HTML in as HTML. I use partials so the header and footer are written once and used on every page, so if I add a link like About I only change one file.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

I used Claude to explain EJS (render, partials, loop and if) and to help check my code and fix errors for Tasks 1-6. I ran npm test and the pages in the browser, and I can explain my code.
