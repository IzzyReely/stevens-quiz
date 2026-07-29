# My Bible Quiz

A simple, mobile-first multiple-choice Bible quiz. Pure static site  -  HTML, CSS, and vanilla JavaScript only. No frameworks, no backend, no build step.

## Features

- Start screen, one-question-at-a-time flow, and results screen
- 50 questions covering Christ's baptism through his ascension (Christadelphian perspective)
- Progress bar and live score
- Large, touch-friendly answer buttons
- Visual feedback for correct / incorrect answers
- Friendly score messages and restart option
- Fully client-side scoring  -  works offline once loaded

## Edit the quiz

Open `index.html` and find the **QUIZ DATA** section near the top of the `<script>` block:

- Change `QUIZ_TITLE` and `QUIZ_DESCRIPTION`
- Edit the `questions` array

Each question looks like this:

```js
{
  question: "Your question text?",
  options: [
    "Option A",
    "Option B",
    "Option C",
    "Option D"
  ],
  answer: 1 // 0 = A, 1 = B, 2 = C, 3 = D
}
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
# Python
python3 -m http.server 8080

# Node (if you have npx)
npx serve .
```

Then visit `http://localhost:8080`.

## Deploy

### Cloudflare Pages

1. Push this folder to a GitHub repo (or upload the folder).
2. In Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages**.
3. Connect the repo (or drag-and-drop upload).
4. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` (or `.`)
5. Deploy. Your site is live.

### GitHub Pages

1. Push to a GitHub repository.
2. **Settings** → **Pages** → Source: **Deploy from a branch**.
3. Branch: `main` (or `master`), folder: `/ (root)`.
4. Save. Site will be at `https://<user>.github.io/<repo>/`.

## Project structure

```
stevens-quiz/
├── index.html   # Everything: HTML, CSS, JS, and questions
└── README.md
```

One file is enough to deploy.
