# Quiz Time 🧠

A mobile-friendly quiz app that runs in your phone's browser and can be installed to your home screen (PWA). No build step and no dependencies.

## Features
- **🔌 MCP Advanced Assessment**: 50 scenario-based questions on the Model Context Protocol, ordered from fundamentals to production design
  - Covers architecture, lifecycle and capabilities, primitives, transports, error handling, security, authorization, client features (sampling, elicitation, roots), production operations and agentic integration
  - Single-answer, True/False and multi-select questions
  - A detailed explanation and key takeaway after every answer
  - No timer, and progress is saved so you can resume later
  - Results include per-topic scores, the topics to study next, and a readiness level
- 4 general categories: General Knowledge, Science, Technology, Sports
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
MCP questions live in `mcp-questions.js`. Each one looks like this:
```js
{
  topic: "Security", type: "multi",        // type: "mc" | "tf" | "multi"
  q: "Question text with `code`",
  options: ["...", "...", "..."],
  answer: [0, 2],                          // index, or an array for "multi"
  explain: "Why. **Bold** and `code` are supported.",
  takeaway: "One-line lesson."
}
```

General categories are in `questions.js`. Each question looks like this:
```js
{ q: 'Question text?', options: ['A', 'B', 'C', 'D'], answer: 2 } // answer = index of correct option
```
