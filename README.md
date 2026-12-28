# Lab AI

15 small browser games that teach students how AI works, where it fails, and how to use it honestly. Play in English or Indonesian. [Baca dalam bahasa Indonesia](README.id.md)

![Lab AI home screen](docs/lab-ai.jpg)

## Try it

**[Play it in your browser](https://thehushednest.github.io/lab-ai/)**. It works on phones too, and there is nothing to install.

The **ID** button at the top switches to Indonesian. To keep a copy, download `index.html` and open it. It only goes online to load a font.

## The games

| Topic | Games |
|---|---|
| AI basics | AI or not?, sort AI / machine learning / deep learning, train an AI to recognise animals |
| AI ethics | Judge fair and unfair uses of AI, decide when to say you used AI |
| Fact checking | Hunt for hoaxes, real or deepfake?, how fast a forward spreads |
| Prompting | Prompt Quest, repair a broken prompt, guess the prompt |
| Privacy | What strangers learn from your posts, spot leaked personal data |
| The future | Choices in 2035, a career radar |

The people, schools and messages in the games are made up. The AI is simulated: nothing you do is sent to a real AI model.

## Change it

Each language is one file (`index.html` in English, `id/index.html` in Indonesian) with plain HTML, CSS and JavaScript. The game list is in `ITEMS`, and each game is in `GAME["name"]`. Each file is large (about 8 MB) because the pictures are inside it. If you change how a game works, change it in both files.

Found a bug or have an idea for a game? Open an issue.
