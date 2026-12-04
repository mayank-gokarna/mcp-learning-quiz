# Quiz Time 🧠

A mobile-friendly quiz app that runs in your phone's browser and can be installed to your home screen (PWA). No build step and no dependencies.

## Features
- 4 categories: General Knowledge, Science, Technology, Sports
- 10 random questions per round, with shuffled options
- 15-second timer per question
- Best score saved per category on your device
- Answer review at the end
- Dark mode, vibration feedback, and it works offline after the first load

## Run it on your phone
1. In this repo on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. After a minute your app is live at `https://mayank-gokarna.github.io/mcp-learning-quiz/`.
4. Open that link on your phone.
   - **Android (Chrome):** menu ⋮ → **Add to Home screen** / **Install app**
   - **iPhone (Safari):** Share button → **Add to Home Screen**

## Run locally
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.

## Add your own questions
Edit `questions.js`. Each question looks like this:
```js
{ q: 'Question text?', options: ['A', 'B', 'C', 'D'], answer: 2 } // answer = index of correct option
```
