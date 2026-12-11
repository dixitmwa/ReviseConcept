# ReviseConcepts

ReviseConcepts is a self-paced learning and interview practice site for JavaScript, React, C#, Java, .NET, and ASP.NET Core Web API. It pairs multiple-choice practice with searchable revision lessons, from beginner fundamentals to advanced topics.

[Open the live site](https://syntax-studio-dixit-dec08.famousknack64.chatgpt.site)

## What you can do

- **Practice** in guided or random order. Filter by subject, topic, difficulty, and question type. Check an answer to see the reasoning, a step-by-step walkthrough, and why the other choices fail.
- **Revise** a concept with a definition, a code example, expected behavior, a common mistake, and a recap. Jump between a question and its lesson while preserving your submitted answer.
- **Listen** to questions and choices, answer explanations, and revision lessons. Choose a device voice or a built-in English voice and adjust playback from 0.5× to 2×.
- **Track progress** by subject and topic, bookmark questions, and revisit mistakes. The username selects a local browser profile. Progress and voice settings are stored in that browser and are specific to the site address.
- **Prepare for interviews** with the December 2026 question set and its linked lessons. The new questions include version assumptions and official documentation references.

## Run locally

From the repository root, run the following command with Python 3 installed.

```sh
python -m http.server 8000 --directory dist
```

Open [http://localhost:8000](http://localhost:8000). On Windows, use `py` in place of `python` if needed.

## Project structure

| Path | Purpose |
| --- | --- |
| `dist/index.html` | Site entry point |
| `dist/app.js` and `dist/style.css` | Practice, revision, and local progress interface |
| `dist/curriculum.json` | Question bank and lessons linked by stable topic IDs |
| `dist/reader.js` and `dist/voices/` | Read-aloud controls and built-in speech synthesis |

The site uses HTML, CSS, JavaScript modules, JSON, and WebAssembly for its built-in voices. To host it, serve the contents of `dist/` with any static web server. It runs without an application server, build step, or API key. Third-party license notices for the bundled speech software are in `dist/voices/`.
