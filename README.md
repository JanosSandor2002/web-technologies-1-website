🇬🇧 English | [🇭🇺 Magyar](README.hu.md)

# My Website

A static personal website built with vanilla HTML/CSS/JavaScript and jQuery, consisting of an About page and three small interactive modules: a daily prediction (Predict), a word-guessing puzzle game (Guess), and an image gallery (Gallery), plus a feedback form (Feedback).

## Tech Stack

- HTML5, CSS3 (custom CSS variables, dark/light theme support)
- Vanilla JavaScript
- jQuery 3.7.1 (loaded from CDN)
- JSON-based static data storage (`data/data.json`)

There is no build tool, package manager, or server-side code in this project — it's a purely client-side static site.

## Project Structure

```
data/
  data.json           Predictions, words to guess, and gallery image list

images/                Icons, hero images, backgrounds

scripts/
  about.js             Comfort zone hover logic on the About page
  feedback.js          Feedback form validation
  gallery.js           Gallery image navigation (previous/next)
  global.js            Dark/light theme handling, saved via localStorage
  guess.js             Word-guessing game logic
  predict.js           Daily prediction display

sites/
  feedback.html        Feedback page
  gallery.html         Gallery page
  guess.html           Word-guessing game page
  predict.html         Prediction page

styles/
  styles.css           Global styles, components, media queries

index.html             Homepage (About)
.gitignore
```

## Getting Started

Since the project consists of static files, in theory you could just open `index.html` directly in a browser. However, the `$.getJSON` calls (on the Predict, Guess, and Gallery pages) make a `fetch`/AJAX request to `data/data.json`, which most browsers block under the `file://` protocol due to CORS restrictions. Because of this, it's recommended to run the project from a local web server.

A few simple options:

**VS Code with the Live Server extension:**

```
Right-click index.html -> Open with Live Server
```

**Python's built-in server**, from the project root:

```bash
python3 -m http.server 8080
```

**Node.js `http-server` package:**

```bash
npx http-server -p 8080
```

The site will then be available at `http://localhost:8080`.

## Navigation

`index.html` sits in the project root, and all other pages live under `sites/`. The main navigation menu (`nav`) is identical across all pages and links between them using relative paths, so it's important that the folder structure isn't changed.

## Pages & Features

**About (`index.html`)** — introduces the project, and includes a "Comfort Zone" section where hovering over any of five small icons swaps the text on the right for a longer, calming message tied to that icon (`about.js`). Moving the mouse away restores the original content.

**Predict (`sites/predict.html`)** — clicking the "Ask" button displays a text pulled from the `predictions` array in `data/data.json`. The selection is based on the last digit of today's date, so a different prediction shows up each day (`predict.js`).

**Guess (`sites/guess.html`)** — a letter-guessing game with an 18-character, 3x6 board. On load, the program randomly picks a word from the `guesses` array in `data/data.json`. The player enters characters one at a time, starting with 10 lives, and each incorrect guess reduces the life count (`guess.js`).

**Gallery (`sites/gallery.html`)** — lists external image links from the `pics` array in `data/data.json`, with "Left" and "Right" buttons to cycle through them (`gallery.js`).

**Feedback (`sites/feedback.html`)** — a feedback form with fields for name, message, subject (with datalist suggestions), satisfaction level (radio buttons), favorite color, newsletter opt-in, and preferred contact date. On submit, client-side validation runs (`feedback.js`): name is required, the message must be at least 10 characters, the subject must be a valid one from the list, and a satisfaction level and date must be selected. Invalid fields are highlighted with a red border, valid fields with a green border, and a summary message appears at the bottom of the form.

**Theme toggle (`global.js`)** — clicking the `hero` image in the header switches between dark and light themes. The choice is saved in `localStorage`, so it persists across page navigation and reloads. In light theme, the black-and-white icons automatically have their color filters inverted.

## Data Source (`data/data.json`)

The file contains three arrays:

- `predictions` — an array of prediction texts (index chosen based on the last digit of today's date)
- `guesses` — the list of words to guess for the Guess game
- `pics` — a list of external image URLs for the gallery

Note that the length of words in the `guesses` array must match the number of cells in the `guess.html` board (currently 18 cells are defined) — otherwise longer words won't fit, and shorter ones will leave empty cells.

## Known Limitations & Suggested Improvements

- The gallery images are external, third-party links — their availability and licensing aren't guaranteed, so it would be worth moving them to self-hosted storage.
- The Feedback form doesn't send data anywhere; it only performs client-side validation and shows feedback — without backend integration, submitted data isn't saved.
- The Guess game currently doesn't handle cases where the randomly selected word is longer than the number of board cells.
- Opening the site via the `file://` protocol doesn't work correctly due to JSON loading restrictions; a local server is required for testing.

## License

Personal/educational project — not currently licensed for reuse.
