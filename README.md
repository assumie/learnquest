# LearnQuest · English Adventure

LearnQuest is a browser-based English learning game for children. Join Pip the fox, explore four worlds, and practice vocabulary, grammar, listening, and spelling through short challenges.

![LearnQuest homepage with Pip's floating island and the adventure map](screenshots/homepage.png)

## Learning worlds

| World | Skill |
| --- | --- |
| Wordwood Forest | Build vocabulary through word meanings, opposites, and everyday objects. |
| Grammar Castle | Practice verb forms, plurals, and adjectives. |
| Echo Ocean | Listen to spoken words and choose the matching answer. |
| Spelling Peaks | Choose correct spellings and fill in missing letters. |

![Four learning worlds with personal bests and the treasure collection](screenshots/learning-worlds.png)

## Features

- **20 challenges** across four worlds, with five multiple-choice questions per world and an explanation after each answer.
- **XP, levels, gems, and badges** reward correct answers and improvements to personal bests.
- **Local progress** saves XP and best scores in the current browser. Use **Reset progress** on the world map to start over.
- **Listening practice** uses browser speech synthesis. If speech synthesis is unavailable or reports an error, the game reveals the word in text.
- **Responsive layout and motion controls** support touch and keyboard input, with a pause button for the illustrated island and support for the browser’s reduced-motion preference.

### Interactive quiz

![Vocabulary quiz showing a correct answer, explanatory feedback, and the XP earned](screenshots/interactive-quiz.png)

### Mobile layout

<img src="screenshots/mobile-layout.png" alt="LearnQuest homepage, two-column world map, and treasure collection at a 390-pixel mobile viewport" width="390">

## Technology stack

- **HTML5, CSS, and vanilla JavaScript** in a single static HTML file.
- **Inline SVG and CSS animations** for the floating island.
- **Web Storage API** for progress and **Web Speech API** for listening exercises.

## Run locally

Use a modern browser. To serve the app over HTTP, install Python 3 and run:

```sh
git clone https://github.com/assumie/learnquest.git
cd learnquest
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://localhost:8000](http://localhost:8000), select **Start exploring**, and choose a world.

You can also open `index.html` directly. Serving it over HTTP gives saved progress a consistent browser origin. The app requires no package installation, build step, account, or API key. Spoken audio depends on browser and system voice support.
