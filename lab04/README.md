# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Seatthakan Sangkla_ |
| **Nickname** | _Munic_ |
| **Student ID** | _692115043_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B 
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only the items in that category |
| `GET /api/menu/:id` | 200, one item; unknown id: 404 `{ error }` |
| `POST /api/orders` | 201, the new order; unknown item or bad qty: 400 `{ error }` |
| `GET /api/orders` | 200, an array of all orders |
| `DELETE /api/orders/:id` | 204, no body; unknown id: 404 `{ error }` |
| any other `/api` address | 404 `{ error: "No route ..." }` |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_

400 means the address is right but the data I sent is wrong, for example qty is 0. 404 means the address is wrong or the item is not found. My orders are gone after a restart because they are only stored in memory, not in a database. I also learned to write return before sending an error, so the server answers only once.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

I used Claude to explain concepts (params, query, req.body, status codes) and to help check my code for Tasks 2-8. I tested my code with npm test and in the browser, and I can explain every line.
