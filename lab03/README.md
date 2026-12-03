# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | _Seatthakan Sangkla_ |
| **Nickname** | _Munic_ |
| **Student ID** | _692115043_ |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: why does `fetch` need `await` twice? What does your page show while it waits, and when it fails?_

fetch needs await twice because the first await resolves once the HTTP response headers arrive so I can check res.ok, while the second await on res.json() waits to read and parse the response body into usable data. While the page is waiting for the menu to load, it shows "Loading menu…" in the status area, and when the request fails, it displays "Sorry, the menu could not be loaded (HTTP 500). Please try again later." inside an error box.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

Yes, I used Gemini to explain error messages, review async/await and rendering logic, and help structure Git commands and documentation for Lab 3, while reviewing and testing the code myself so I can explain how it works.
